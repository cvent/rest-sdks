# Compliance

## Overview

Compliance features support regulated industries. Communication compliance records the written communication
across your account in the communication log for archival or analysis. The communication log holds emails, SMS messages,
session chats, exhibitor chats, text discussions, 1:1 attendee messages, group messages, and push notifications.
Use these APIs to list the communication log messages and to manage the communication compliance configuration.


### Available Operations

* [GetConfiguration](#getconfiguration) - Get Communication Config
* [UpdateConfiguration](#updateconfiguration) - Update Communication Config
* [GetCommunicationLogMessages](#getcommunicationlogmessages) - List Communication Messages
* [FilterCommunicationLogMessages](#filtercommunicationlogmessages) - List Communication Messages

## GetConfiguration

Gets the communication compliance configuration of your account, such as the communication types that the communication log records.


More about OAuth2 authorization code support for administrators
<#oauth2-auth-code-planner-admin>

### Example Usage

<!-- UsageSnippet language="csharp" operationID="getConfiguration" method="get" path="/logs/communications/configuration" -->
```csharp
using Cvent.SDK;
using Cvent.SDK.Models.Components;

var sdk = new CventSDK(security: new Security() {
    OAuth2ClientCredentials = new SchemeOAuth2ClientCredentials() {
        ClientID = "<YOUR_CLIENT_ID_HERE>",
        ClientSecret = "<YOUR_CLIENT_SECRET_HERE>",
        TokenURL = "<YOUR_TOKEN_URL_HERE>",
        Scopes = "<YOUR_SCOPES_HERE>",
    },
});

var res = await sdk.Compliance.GetConfigurationAsync();

// handle response
```

### Response

**[GetConfigurationResponse](../../Models/Requests/GetConfigurationResponse.md)**

### Errors

| Error Type                              | Status Code                             | Content Type                            |
| --------------------------------------- | --------------------------------------- | --------------------------------------- |
| Cvent.SDK.Models.Errors.ErrorResponse12 | 400, 401, 403, 429                      | application/json                        |
| Cvent.SDK.Models.Errors.APIException    | 4XX, 5XX                                | \*/\*                                   |

## UpdateConfiguration

Updates the communication compliance configuration of your account using the details provided in the body of the request.
The configuration sets the communication types that the communication log records. When your account has no configuration,
this operation creates the configuration.


More about OAuth2 authorization code support for administrators
<#oauth2-auth-code-planner-admin>

### Example Usage

<!-- UsageSnippet language="csharp" operationID="updateConfiguration" method="put" path="/logs/communications/configuration" -->
```csharp
using Cvent.SDK;
using Cvent.SDK.Models.Components;
using System.Collections.Generic;

var sdk = new CventSDK(security: new Security() {
    OAuth2ClientCredentials = new SchemeOAuth2ClientCredentials() {
        ClientID = "<YOUR_CLIENT_ID_HERE>",
        ClientSecret = "<YOUR_CLIENT_SECRET_HERE>",
        TokenURL = "<YOUR_TOKEN_URL_HERE>",
        Scopes = "<YOUR_SCOPES_HERE>",
    },
});

CommunicationConfiguration req = new CommunicationConfiguration() {
    EnabledMessageTypes = new List<CommunicationLogMessageType>() {},
};

var res = await sdk.Compliance.UpdateConfigurationAsync(req);

// handle response
```

### Parameters

| Parameter                                                                           | Type                                                                                | Required                                                                            | Description                                                                         |
| ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| `request`                                                                           | [CommunicationConfiguration](../../Models/Components/CommunicationConfiguration.md) | :heavy_check_mark:                                                                  | The request object to use for the request.                                          |

### Response

**[UpdateConfigurationResponse](../../Models/Requests/UpdateConfigurationResponse.md)**

### Errors

| Error Type                              | Status Code                             | Content Type                            |
| --------------------------------------- | --------------------------------------- | --------------------------------------- |
| Cvent.SDK.Models.Errors.ErrorResponse12 | 400, 401, 403, 429                      | application/json                        |
| Cvent.SDK.Models.Errors.APIException    | 4XX, 5XX                                | \*/\*                                   |

## GetCommunicationLogMessages

Lists the communication log messages in your account between the dates that you specify. The `filter` query
parameter is optional. Without a filter, the response includes the communication log messages of all types.

The communication log holds these message types:
  * `email`
  * `chat`: session chats, exhibitor chats, text discussions, 1:1 attendee messages, and group messages
  * `session_qa`


More about OAuth2 authorization code support for administrators
<#oauth2-auth-code-planner-admin>

### Example Usage

<!-- UsageSnippet language="csharp" operationID="getCommunicationLogMessages" method="get" path="/logs/communications/messages" -->
```csharp
using Cvent.SDK;
using Cvent.SDK.Models.Components;
using Cvent.SDK.Models.Requests;
using System;

var sdk = new CventSDK(security: new Security() {
    OAuth2ClientCredentials = new SchemeOAuth2ClientCredentials() {
        ClientID = "<YOUR_CLIENT_ID_HERE>",
        ClientSecret = "<YOUR_CLIENT_SECRET_HERE>",
        TokenURL = "<YOUR_TOKEN_URL_HERE>",
        Scopes = "<YOUR_SCOPES_HERE>",
    },
});

GetCommunicationLogMessagesRequest req = new GetCommunicationLogMessagesRequest() {
    After = System.DateTime.Parse("2017-01-02T02:00:00Z").ToUniversalTime(),
    Before = System.DateTime.Parse("2017-01-02T02:00:00Z").ToUniversalTime(),
    Token = "0e28af57-511f-47ab-ae46-46cd1ca51a1a",
    Filter = "type eq 'email'",
};

GetCommunicationLogMessagesResponse? res = await sdk.Compliance.GetCommunicationLogMessagesAsync(req);

while(res != null)
{
    // handle items

    res = await res.Next!();
}
```

### Parameters

| Parameter                                                                                         | Type                                                                                              | Required                                                                                          | Description                                                                                       |
| ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| `request`                                                                                         | [GetCommunicationLogMessagesRequest](../../Models/Requests/GetCommunicationLogMessagesRequest.md) | :heavy_check_mark:                                                                                | The request object to use for the request.                                                        |

### Response

**[GetCommunicationLogMessagesResponse](../../Models/Requests/GetCommunicationLogMessagesResponse.md)**

### Errors

| Error Type                              | Status Code                             | Content Type                            |
| --------------------------------------- | --------------------------------------- | --------------------------------------- |
| Cvent.SDK.Models.Errors.ErrorResponse12 | 400, 401, 403, 429                      | application/json                        |
| Cvent.SDK.Models.Errors.APIException    | 4XX, 5XX                                | \*/\*                                   |

## FilterCommunicationLogMessages

Lists the communication log messages in your account between the dates that you specify. The filter in the
body of the request is optional. Without a filter, the response includes the communication log messages of all types.

The communication log holds these message types:
  * `email`
  * `chat`: session chats, exhibitor chats, text discussions, 1:1 attendee messages, and group messages
  * `session_qa`


More about OAuth2 authorization code support for administrators
<#oauth2-auth-code-planner-admin>

### Example Usage

<!-- UsageSnippet language="csharp" operationID="filterCommunicationLogMessages" method="post" path="/logs/communications/messages/filter" -->
```csharp
using Cvent.SDK;
using Cvent.SDK.Models.Components;
using Cvent.SDK.Models.Requests;
using System;

var sdk = new CventSDK(security: new Security() {
    OAuth2ClientCredentials = new SchemeOAuth2ClientCredentials() {
        ClientID = "<YOUR_CLIENT_ID_HERE>",
        ClientSecret = "<YOUR_CLIENT_SECRET_HERE>",
        TokenURL = "<YOUR_TOKEN_URL_HERE>",
        Scopes = "<YOUR_SCOPES_HERE>",
    },
});

FilterCommunicationLogMessagesRequest req = new FilterCommunicationLogMessagesRequest() {
    After = System.DateTime.Parse("2017-01-02T02:00:00Z").ToUniversalTime(),
    Before = System.DateTime.Parse("2017-01-02T02:00:00Z").ToUniversalTime(),
    Token = "0e28af57-511f-47ab-ae46-46cd1ca51a1a",
    Filter = new Filter() {
        FilterValue = "type eq 'email'",
    },
};

FilterCommunicationLogMessagesResponse? res = await sdk.Compliance.FilterCommunicationLogMessagesAsync(req);

while(res != null)
{
    // handle items

    res = await res.Next!();
}
```

### Parameters

| Parameter                                                                                               | Type                                                                                                    | Required                                                                                                | Description                                                                                             |
| ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| `request`                                                                                               | [FilterCommunicationLogMessagesRequest](../../Models/Requests/FilterCommunicationLogMessagesRequest.md) | :heavy_check_mark:                                                                                      | The request object to use for the request.                                                              |

### Response

**[FilterCommunicationLogMessagesResponse](../../Models/Requests/FilterCommunicationLogMessagesResponse.md)**

### Errors

| Error Type                              | Status Code                             | Content Type                            |
| --------------------------------------- | --------------------------------------- | --------------------------------------- |
| Cvent.SDK.Models.Errors.ErrorResponse12 | 400, 401, 403, 429                      | application/json                        |
| Cvent.SDK.Models.Errors.APIException    | 4XX, 5XX                                | \*/\*                                   |