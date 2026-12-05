# OneSignalApi.Model.JourneyEarlyExitRulesOnSegment

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**IncludedSegmentIds** | **List&lt;string&gt;** | The user exits the Journey when they belong to any included segment and no excluded segments. | [optional] 
**ExcludedSegmentIds** | **List&lt;string&gt;** | If the user belongs to any excluded segment, this rule does not trigger an exit. The response omits this field when the list is empty. | [optional] 

[[Back to API list]](https://github.com/OneSignal/onesignal-dotnet-api#full-api-reference) [[Back to README]](https://github.com/OneSignal/onesignal-dotnet-api)

