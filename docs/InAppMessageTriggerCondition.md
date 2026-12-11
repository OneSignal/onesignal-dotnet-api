# OneSignalApi.Model.InAppMessageTriggerCondition

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** | UUID of the condition. Returned in responses. Optional in requests. | [optional] 
**Kind** | **string** | &#x60;custom&#x60; compares a trigger your app sets through the SDK. &#x60;session_time&#x60; is seconds since the current session started. &#x60;min_time_since&#x60; is seconds since the last in-app message was shown. | 
**Property** | **string** | The trigger key your app sets through the SDK. Required for &#x60;custom&#x60;. Omit for the time kinds. | [optional] 
**Operator** | **string** | How the trigger value is compared with &#x60;value&#x60;. | 
**Value** | **Object** | A string for &#x60;custom&#x60;. An integer from &#x60;1&#x60; to &#x60;2147483647&#x60; for &#x60;session_time&#x60; and &#x60;min_time_since&#x60;. Not required for &#x60;custom&#x60; with &#x60;exists&#x60; or &#x60;not_exists&#x60;. | [optional] 

[[Back to API list]](https://github.com/OneSignal/onesignal-dotnet-api#full-api-reference) [[Back to README]](https://github.com/OneSignal/onesignal-dotnet-api)

