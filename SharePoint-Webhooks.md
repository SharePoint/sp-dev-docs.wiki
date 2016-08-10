>This content is **Microsoft confidential** and should not be shared with anyone outside the organization that has the NDA in place with Microsoft.

# Overview
SharePoint [webhooks](http://en.wikipedia.org/wiki/Webhook) allow developers to build service integration which subscribe to receive notifications on specific events that occur in SharePoint. When one of those events are triggered, SharePoint will send a HTTP POST payload to the subscriber. 

The first iteration will deliver webhooks for SharePoint list items. The SharePoint list item webhooks covers the events corresponding to list item changes for a given SharePoint list or a document library. SharePoint webhooks provide a simple notification pipeline so your application can be aware of changes to a SharePoint list without polling the service. 

## Common tasks
| Task                                                | HTTP method                                                  |
|-----------------------------------------------------|--------------------------------------------------------------|
| [Create a new subscription](create-subscription.md) | `POST    /_api/web/lists('list-guid')/subscriptions`         |
| [Get subscription(s)](get-subscription.md)          | `GET     /_api/web/lists('list-guid')/subscriptions`         |
| [Delete subscription](delete-subscription.md)       | `DELETE  /_api/web/lists('list-guid')/subscriptions('id')`   |
| [Update a subscription](update-subscription.md)     | `PATCH   /_api/web/lists('list-guid')/subscriptions('id')`   |

## Creating webhooks
To create a new SharePoint list item webhook, you add a new subscription to the specific list. 

The following information is required for creating a new subscription:
- Resource
  - The list API URL you are creating the subscription for.
- Server Notification URL
  - This is your service endpoint URL. SharePoint will send a HTTP POST to this endpoint when events occur for the list you are subscribing.
- Expiration Date Time
  - Expiration date time for your subscription. The expiration date time should not be more than 6 months. By default, subscriptions are set to expire 6 months from when they are created. 

You can also include the following additional information if needed:
- Client State  
  - Opaque string passed back to the client on all notifications. You can choose to use this for various reasons, such as, but not limited to:
     - validate notifications
     - tag different subscriptions

See [creating a new subscription](create-subscription.md) for details on how to create SharePoint webhooks.

## Event types
### List Item Events
Notifications will be sent to your application for the following asynchronous list item events in SharePoint:

1.	ItemAdded
2.	ItemUpdated
3.	ItemDeleted
4.	ItemCheckedOut
5.	ItemCheckedIn
6.	ItemUncheckedOut
7.	ItemAttachmentAdded
8.	ItemAtttachmentDeleted
9.	ItemFileMoved
10.	ItemVersonDeleted
11.	ItemFileConverted

Synchronous events are not supported in webhooks.

## Receiving notifications
The notification payload will inform the service that an event occurred in a given list for a given subscription. Multiple notifications to your service may be batched together into a single request, if multiple changes occurred in the list within the same time period.

The notification payload body will also contain your client state if you used it when creating the subscription. 

### Example notification
Below is an example payload notification:

The body of the HTTP request to your service notification URL will contain a [Webhook Notification](webhook-notification.md) similar to the following:

```json
{
   "value":[
      {
         "subscriptionId":"91779246-afe9-4525-b122-6c199ae89211",
         "clientState":"00000000-0000-0000-0000-000000000000",
         "expirationDateTime":"2016-04-30T17:27:00.0000000Z",
         "resource":"b9f6f714-9df8-470b-b22e-653855e1c181",
         "tenantId":"00000000-0000-0000-0000-000000000000",
         "siteUrl":"/",
         "webId":"dbc5a806-e4d4-46e5-951c-6344d70b62fa"
      }
   ]
}
```

You'll notice that the notification doesn't include any information about the changes that triggered it. Your application is expected to use the [GetChanges API](list-get-changes.md) on the list to query the collection of changes from the change log and store the change token value for the next subsequent call when you are notified.

### Error handling
If an error occurs while sending the notification to your service, SharePoint will follow exponential back-off logic. Any response with an HTTP status code outside of the 200-299 range, or that times out, will be attempted again over the next several minutes. If the request is not successful after 15 minutes, the notification is dropped.

Future notifications will still be attempted to your service, although the service reserves the right to remove the subscription if a sufficient number of failures are detected.

### Expiration
Subscriptions are set to expire 6 months by default or at the specified date time from when they are created. 

You need to set an expiration date time when creating the subscription. The expiration date time should not be more than 6 months. Your application is expected to handle the expiration date time according to your application's needs by updating the subscription periodically. 