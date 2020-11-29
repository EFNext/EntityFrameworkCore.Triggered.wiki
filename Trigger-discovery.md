
Sometimes you just want to register all triggers automatically, this can be accomplished with a little helper method:

```csharp
void RegisterAssemblyTriggers(Type genericTriggerType)
{
    var triggerCandidates = typeof(ServiceCollectionExtensions)
        .Assembly
        .GetTypes()
        .Where(x => x.IsClass);

    foreach (var triggerCandidate in triggerCandidates)
    {
        foreach (var @interface in triggerCandidate.GetInterfaces())
        {
            if (@interface.IsConstructedGenericType && @interface.GetGenericTypeDefinition() == genericTriggerType)
            {
                services.TryAddScoped(triggerCandidate);

                services.AddScoped(@interface, serviceProvider => serviceProvider.GetRequiredService(triggerCandidate));
            }
        }
    }
}

RegisterAssemblyTriggers(typeof(IBeforeSaveTrigger<>));
RegisterAssemblyTriggers(typeof(IAfterSaveTrigger<>));
RegisterAssemblyTriggers(typeof(IAfterSaveFailedTrigger<>));
```