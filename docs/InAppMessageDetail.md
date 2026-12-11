# OneSignalApi.Model.InAppMessageDetail
Full in-app message returned by View in-app message.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** | UUID of the in-app message. | [optional] 
**AppId** | **string** | UUID of the app that owns the in-app message. | [optional] 
**Name** | **string** | Name shown in the dashboard. | [optional] 
**Status** | **string** | &#x60;scheduled&#x60; (enabled, before &#x60;start_time&#x60;), &#x60;active&#x60;, &#x60;complete&#x60; (past &#x60;end_time&#x60;), or &#x60;disabled&#x60; (paused or saved as a draft). | [optional] 
**Enabled** | **bool** | &#x60;false&#x60; while the in-app message is paused or saved as a draft. | [optional] 
**IsActive** | **bool** | &#x60;true&#x60; when the in-app message is enabled and inside its schedule. | [optional] 
**StartTime** | **string** | When the in-app message becomes eligible to display. | [optional] 
**EndTime** | **string** | When the in-app message stops displaying. &#x60;null&#x60; means no end. | [optional] 
**CreatedAt** | **string** | When the in-app message was created. | [optional] 
**CreatedSource** | **string** | &#x60;api&#x60; for in-app messages created through this API, otherwise &#x60;dashboard&#x60;. | [optional] 
**LabelIds** | **List&lt;string&gt;** | Dashboard labels on the in-app message. Can be &#x60;null&#x60;. Read-only. | [optional] 
**DisplayDuration** | **int** | Seconds the in-app message stays on screen. &#x60;0&#x60; keeps it until dismissed. | [optional] 
**RedisplayDelay** | **int?** | Seconds between showings to the same user. &#x60;null&#x60; with a &#x60;null&#x60; &#x60;redisplay_limit&#x60; means the in-app message shows once. | [optional] 
**RedisplayLimit** | **int?** | Maximum re-showings per user. &#x60;2147483647&#x60; means unlimited. | [optional] 
**IncludedSegmentIds** | **List&lt;string&gt;** | UUIDs of the Segments the in-app message is shown to. | [optional] 
**ExcludedSegmentIds** | **List&lt;string&gt;** | UUIDs of the Segments the in-app message is never shown to. | [optional] 
**Triggers** | [**List&lt;InAppMessageTriggerSet&gt;**](InAppMessageTriggerSet.md) | Trigger sets. The in-app message shows when any set fires. An empty array means the in-app message shows on app open. | [optional] 
**Html** | **string** | The in-app message&#39;s HTML. For an in-app message with language variants, the HTML of its default language. For an in-app message built with the Block Editor, the rendered HTML of its default language. | [optional] 

[[Back to API list]](https://github.com/OneSignal/onesignal-dotnet-api#full-api-reference) [[Back to README]](https://github.com/OneSignal/onesignal-dotnet-api)

