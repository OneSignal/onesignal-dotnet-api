# OneSignalApi.Model.ExportSubscriptionsRequestBody

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ExtraFields** | **List&lt;string&gt;** | Additional columns to include in the CSV, added after the default columns. If omitted, the export contains only the default columns. Supported values: external_user_id, onesignal_id, location, country, rooted, ip, web_auth, web_p256, unsubscribed_at, notification_types, timezone_id, external_id, phone_number, test_subscription_name, as_id. | [optional] 
**LastActiveSince** | **string** | Export all devices with a last_active timestamp greater than this time.  Unixtime in seconds. | [optional] 
**SegmentName** | **string** | The name of a segment to filter the export. Only subscriptions that belong to this segment are included in the CSV. Cannot be sent with segment_id. | [optional] 
**SegmentId** | **string** | The ID of a segment to filter the export, as a UUID. Only subscriptions that belong to this segment are included in the CSV. Cannot be sent with segment_name. Omit both fields to export all subscriptions in the app. | [optional] 
**IncludeUnsubscribed** | **bool?** | Set to true to include unsubscribed subscriptions in the export. Defaults to false when segment_id or segment_name is provided, so segment-filtered exports only return subscribed subscriptions. Defaults to true when no segment is provided. Cannot be sent with a subscription_status filter in subscription_filters. | [optional] 
**SubscriptionFilters** | [**List&lt;ExportSubscriptionsFilter&gt;**](ExportSubscriptionsFilter.md) | Filters that choose which Subscriptions of the segment&#39;s users are exported. A Subscription is exported only when it matches every filter. Requires segment_id or segment_name, and user-based segmentation enabled for the app. | [optional] 

[[Back to API list]](https://github.com/OneSignal/onesignal-dotnet-api#full-api-reference) [[Back to README]](https://github.com/OneSignal/onesignal-dotnet-api)

