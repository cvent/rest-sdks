# Cvent.SDK

Developer-friendly & type-safe Csharp SDK specifically catered to leverage *Cvent.SDK* API.

<!-- Start Summary [summary] -->
## Summary

Cvent REST APIs: Official Cvent SDK providing typed access to Cvent REST APIs for event management, contacts, attendees, and more using OAuth2 authentication.
For documentation, see the README and USAGE. To get credentials, visit https://developers.cvent.com/docs/rest-api/overview.


For more information about the API: [Cvent Developer Documentation](https://developers.cvent.com/docs)
<!-- End Summary [summary] -->

<!-- Start Table of Contents [toc] -->
## Table of Contents
<!-- $toc-max-depth=2 -->
* [Cvent.SDK](#cventsdk)
  * [SDK Installation](#sdk-installation)
  * [SDK Example Usage](#sdk-example-usage)
  * [Authentication](#authentication)
  * [Available Resources and Operations](#available-resources-and-operations)
  * [Pagination](#pagination)
  * [Retries](#retries)
  * [Error Handling](#error-handling)
  * [Server Selection](#server-selection)
  * [Custom HTTP Client](#custom-http-client)
  * [License](#license)

<!-- End Table of Contents [toc] -->

<!-- Start SDK Installation [installation] -->
## SDK Installation

### NuGet

To add the [NuGet](https://www.nuget.org/) package to a .NET project:
```bash
dotnet add package Cvent.SDK
```

### Locally

To add a reference to a local instance of the SDK in a .NET project:
```bash
dotnet add reference src/Cvent/SDK/Cvent.SDK.csproj
```
<!-- End SDK Installation [installation] -->

<!-- Start SDK Example Usage [usage] -->
## SDK Example Usage

### Example

```csharp
using Cvent.SDK;
using Cvent.SDK.Models.Components;
using Cvent.SDK.Models.Requests;

var sdk = new CventSDK(security: new Security() {
    OAuth2ClientCredentials = new SchemeOAuth2ClientCredentials() {
        ClientID = "<YOUR_CLIENT_ID_HERE>",
        ClientSecret = "<YOUR_CLIENT_SECRET_HERE>",
        TokenURL = "<YOUR_TOKEN_URL_HERE>",
        Scopes = "<YOUR_SCOPES_HERE>",
    },
});

GetAccountUserGroupsRequest req = new GetAccountUserGroupsRequest() {
    Token = "1a2b3c4d5e6f7g8h9i10j11k",
    Filter = "name eq 'My User Group'",
};

GetAccountUserGroupsResponse? res = await sdk.Users.GetAccountUserGroupsAsync(req);

while (res != null)
{
    // handle items

    res = await res.Next!();
}
```
<!-- End SDK Example Usage [usage] -->

<!-- Start Authentication [security] -->
## Authentication

### Per-Client Security Schemes

This SDK supports the following security schemes globally:

| Name                      | Type   | Scheme       |
| ------------------------- | ------ | ------------ |
| `OAuth2ClientCredentials` | oauth2 | OAuth2 token |
| `OAuth2AuthorizationCode` | oauth2 | OAuth2 token |

You can set the security parameters through the `security` optional parameter when initializing the SDK client instance. The selected scheme will be used by default to authenticate with the API for all operations that support it. For example:
```csharp
using Cvent.SDK;
using Cvent.SDK.Models.Components;
using Cvent.SDK.Models.Requests;

var sdk = new CventSDK(security: new Security() {
    OAuth2ClientCredentials = new SchemeOAuth2ClientCredentials() {
        ClientID = "<YOUR_CLIENT_ID_HERE>",
        ClientSecret = "<YOUR_CLIENT_SECRET_HERE>",
        TokenURL = "<YOUR_TOKEN_URL_HERE>",
        Scopes = "<YOUR_SCOPES_HERE>",
    },
});

GetAccountUserGroupsRequest req = new GetAccountUserGroupsRequest() {
    Token = "1a2b3c4d5e6f7g8h9i10j11k",
    Filter = "name eq 'My User Group'",
};

GetAccountUserGroupsResponse? res = await sdk.Users.GetAccountUserGroupsAsync(req);

while (res != null)
{
    // handle items

    res = await res.Next!();
}
```

### Per-Operation Security Schemes

Some operations in this SDK require the security scheme to be specified at the request level. For example:
```csharp
using Cvent.SDK;
using Cvent.SDK.Models.Components;
using Cvent.SDK.Models.Requests;

var sdk = new CventSDK();

Oauth2TokenApplicationXWwwFormUrlencodedPostRequest req = new Oauth2TokenApplicationXWwwFormUrlencodedPostRequest() {
    GrantType = GrantType.ClientCredentials,
    ClientId = "djc98u3jiedmi283eu928",
    Scope = "event/events:read event/attendees:read",
    RedirectUri = "https://example.com/redirect",
    RefreshToken = "dn43ud8uj32nk2je",
    Code = "AUTHORIZATION_CODE",
};

var res = await sdk.Authentication.Oauth2TokenAsync(
    security: new Oauth2TokenSecurity() {
        Username = "",
        Password = "",
    },
    request: req
);

// handle response
```
<!-- End Authentication [security] -->

<!-- Start Available Resources and Operations [operations] -->
## Available Resources and Operations

<details open>
<summary>Available methods</summary>

### [Appointments](docs/sdks/appointments/README.md)

* [ListAppointmentAttendees](docs/sdks/appointments/README.md#listappointmentattendees) - List Appt Attendees
* [GetAppointmentAttendeeById](docs/sdks/appointments/README.md#getappointmentattendeebyid) - Get Appt Attendee
* [ListAvailability](docs/sdks/appointments/README.md#listavailability) - List Availability
* [GetAvailabilityById](docs/sdks/appointments/README.md#getavailabilitybyid) - Get Availability
* [ListAppointmentEvents](docs/sdks/appointments/README.md#listappointmentevents) - List Appt Events
* [GetAppointmentEventById](docs/sdks/appointments/README.md#getappointmenteventbyid) - Get Appt Event
* [ListAvailableTimes](docs/sdks/appointments/README.md#listavailabletimes) - List Available Times
* [ListAppointmentTypes](docs/sdks/appointments/README.md#listappointmenttypes) - List Appointment Types
* [CreateAppointment](docs/sdks/appointments/README.md#createappointment) - Create Appointment
* [UpdateAppointment](docs/sdks/appointments/README.md#updateappointment) - Update Appointments
* [CancelAppointment](docs/sdks/appointments/README.md#cancelappointment) - Cancel Appointment
* [ListLocations](docs/sdks/appointments/README.md#listlocations) - List Locations
* [ListMeetingInterests](docs/sdks/appointments/README.md#listmeetinginterests) - List Interests
* [GetMeetingInterestById](docs/sdks/appointments/README.md#getmeetinginterestbyid) - Get Interest
* [ListAppointments](docs/sdks/appointments/README.md#listappointments) - List Appointments
* [GetAppointmentById](docs/sdks/appointments/README.md#getappointmentbyid) - Get Appointment

### [AttendeeActivities](docs/sdks/attendeeactivities/README.md)

* [ListAttendeeActivities](docs/sdks/attendeeactivities/README.md#listattendeeactivities) - List Activities
* [CreateAttendeeActivity](docs/sdks/attendeeactivities/README.md#createattendeeactivity) - Add External Activity
* [ListExternalAttendeeActivitiesMetadata](docs/sdks/attendeeactivities/README.md#listexternalattendeeactivitiesmetadata) - List Ext. Activities Metadata
* [CreateExternalAttendeeActivityMetadata](docs/sdks/attendeeactivities/README.md#createexternalattendeeactivitymetadata) - Add Ext. Activities Metadata
* [DeleteExternalAttendeeActivityMetadata](docs/sdks/attendeeactivities/README.md#deleteexternalattendeeactivitymetadata) - Delete Ext Activities Metadata
* [UpdateExternalAttendeeActivityMetadata](docs/sdks/attendeeactivities/README.md#updateexternalattendeeactivitymetadata) - Update Ext Activities Metadata

### [AttendeeInsights](docs/sdks/attendeeinsights/README.md)

* [ListAttendeeInsights](docs/sdks/attendeeinsights/README.md#listattendeeinsights) - List Engagement Scores
* [GetAttendeeInsightsById](docs/sdks/attendeeinsights/README.md#getattendeeinsightsbyid) - Get Engagement Score
* [GetScores](docs/sdks/attendeeinsights/README.md#getscores) - Get Scores
* [GetStats](docs/sdks/attendeeinsights/README.md#getstats) - Get Stats

### [AttendeeMessages](docs/sdks/attendeemessages/README.md)

* [GetAttendeeMessagesMembers](docs/sdks/attendeemessages/README.md#getattendeemessagesmembers) - Get Messaging Members

### [Attendees](docs/sdks/attendees/README.md)

* [ListDurations](docs/sdks/attendees/README.md#listdurations) - List Attendance Duration
* [CreateAttendee](docs/sdks/attendees/README.md#createattendee) - Add Attendees
* [ListAttendees](docs/sdks/attendees/README.md#listattendees) - List Attendees
* [ListAttendeesPostFilter](docs/sdks/attendees/README.md#listattendeespostfilter) - List Attendees
* [GetAttendeeById](docs/sdks/attendees/README.md#getattendeebyid) - Get Attendee
* [UpdateAttendee](docs/sdks/attendees/README.md#updateattendee) - Update Attendee
* [UpdateAttendeeSubscriptionStatus](docs/sdks/attendees/README.md#updateattendeesubscriptionstatus) - Update Email Subscription
* [UpdateInternalInfoAnswers](docs/sdks/attendees/README.md#updateinternalinfoanswers) - Update Internal Information
* [ListOptionalItems](docs/sdks/attendees/README.md#listoptionalitems) - List Attendee Optional Items
* [PostBadge](docs/sdks/attendees/README.md#postbadge) - Create Badge
* [GetBadge](docs/sdks/attendees/README.md#getbadge) - List Badges
* [GetBadgesPostFilters](docs/sdks/attendees/README.md#getbadgespostfilters) - List Badges
* [UpdateBadge](docs/sdks/attendees/README.md#updatebadge) - Update Badge

### [AudienceSegments](docs/sdks/audiencesegments/README.md)

* [ListAttendeeAudienceSegments](docs/sdks/audiencesegments/README.md#listattendeeaudiencesegments) - List Associated Segments
* [DisassociateAttendeeFromAudienceSegments](docs/sdks/audiencesegments/README.md#disassociateattendeefromaudiencesegments) - Delete Attendee Associations
* [ListAssociatedAudienceSegments](docs/sdks/audiencesegments/README.md#listassociatedaudiencesegments) - List Associated Segments
* [CreateAudienceSegment](docs/sdks/audiencesegments/README.md#createaudiencesegment) - Create Audience Segment
* [ListAudienceSegments](docs/sdks/audiencesegments/README.md#listaudiencesegments) - List Audience Segments
* [ListAudienceSegmentsPostFilter](docs/sdks/audiencesegments/README.md#listaudiencesegmentspostfilter) - List Audience Segments
* [GetAudienceSegmentById](docs/sdks/audiencesegments/README.md#getaudiencesegmentbyid) - Get Audience Segment
* [UpdateAudienceSegment](docs/sdks/audiencesegments/README.md#updateaudiencesegment) - Update Audience Segment
* [DeleteAudienceSegment](docs/sdks/audiencesegments/README.md#deleteaudiencesegment) - Delete Audience Segment
* [ListSegmentAssociatedAttendees](docs/sdks/audiencesegments/README.md#listsegmentassociatedattendees) - List Associated Attendees
* [AssociateAttendeeToSegment](docs/sdks/audiencesegments/README.md#associateattendeetosegment) - Associate Attendee to Segment
* [DisassociateAttendeeFromAudienceSegment](docs/sdks/audiencesegments/README.md#disassociateattendeefromaudiencesegment) - Disassociate Attendee

### [Authentication](docs/sdks/authentication/README.md)

* [Oauth2Authorize](docs/sdks/authentication/README.md#oauth2authorize) - Get Authorization Code
* [Oauth2Token](docs/sdks/authentication/README.md#oauth2token) - Get Token
* [ValidateToken](docs/sdks/authentication/README.md#validatetoken) - Validate Token

### [BadgePrintJob](docs/sdks/badgeprintjob/README.md)

* [CreateBadgePrintJob](docs/sdks/badgeprintjob/README.md#createbadgeprintjob) - Create Badge Print Job
* [GetEventBadgePrintJobs](docs/sdks/badgeprintjob/README.md#geteventbadgeprintjobs) - List Badge Print Jobs
* [GetBadgePrintJob](docs/sdks/badgeprintjob/README.md#getbadgeprintjob) - Get Badge Print Job

### [BadgePrinterPools](docs/sdks/badgeprinterpools/README.md)

* [GetBadgePrinterPools](docs/sdks/badgeprinterpools/README.md#getbadgeprinterpools) - List Badge Printer Pools
* [GetBadgePrinterPool](docs/sdks/badgeprinterpools/README.md#getbadgeprinterpool) - Get Badge Printer Pool

### [BudgetCards](docs/sdks/budgetcards/README.md)

* [GetCards](docs/sdks/budgetcards/README.md#getcards) - List Cards
* [GetCardTransactions](docs/sdks/budgetcards/README.md#getcardtransactions) - List Card Transactions
* [CreateCardTransaction](docs/sdks/budgetcards/README.md#createcardtransaction) - Create Card Transaction
* [DeleteCardTransaction](docs/sdks/budgetcards/README.md#deletecardtransaction) - Delete Card Transaction
* [UpdateCardTransaction](docs/sdks/budgetcards/README.md#updatecardtransaction) - Update Card Transaction

### [BudgetPayments](docs/sdks/budgetpayments/README.md)

* [CreatePayment](docs/sdks/budgetpayments/README.md#createpayment) - Create Budget Payment
* [UpdatePayment](docs/sdks/budgetpayments/README.md#updatepayment) - Update Budget Payment
* [DeletePayment](docs/sdks/budgetpayments/README.md#deletepayment) - Delete Budget Payment
* [GetPayments](docs/sdks/budgetpayments/README.md#getpayments) - List Budget Payments
* [AttachInvoiceToPayment](docs/sdks/budgetpayments/README.md#attachinvoicetopayment) - Assign Invoice To Payment

### [Budgets](docs/sdks/budgets/README.md)

* [GetAccountBudgetItems](docs/sdks/budgets/README.md#getaccountbudgetitems) - List Budget Items
* [GetAccountVendors](docs/sdks/budgets/README.md#getaccountvendors) - List Account Vendors
* [GetCurrencyConversionRate](docs/sdks/budgets/README.md#getcurrencyconversionrate) - List Currency Conversion Rates
* [CreateCurrencyConversionRate](docs/sdks/budgets/README.md#createcurrencyconversionrate) - Create Conversion Rate
* [UpdateCurrencyConversionRate](docs/sdks/budgets/README.md#updatecurrencyconversionrate) - Update Conversion Rate
* [DeleteCurrencyConversionRate](docs/sdks/budgets/README.md#deletecurrencyconversionrate) - Delete Conversion Rate
* [GetBudgetItems](docs/sdks/budgets/README.md#getbudgetitems) - List Event Budget Items
* [CreateBudgetItem](docs/sdks/budgets/README.md#createbudgetitem) - Create Budget Item
* [GetBudgetAllocations](docs/sdks/budgets/README.md#getbudgetallocations) - List Budget Allocations
* [UpdateBudgetItem](docs/sdks/budgets/README.md#updatebudgetitem) - Update Budget Item
* [UpdateBudgetAllocations](docs/sdks/budgets/README.md#updatebudgetallocations) - Update Budget Allocations
* [DeleteBudgetAllocations](docs/sdks/budgets/README.md#deletebudgetallocations) - Delete Budget Allocations
* [AnswerBudgetCustomField](docs/sdks/budgets/README.md#answerbudgetcustomfield) - Update Custom Field Answers
* [GetEventBudgetTotals](docs/sdks/budgets/README.md#geteventbudgettotals) - List Budget Totals

### [Bulk](docs/sdks/bulk/README.md)

* [CreateBulkJob](docs/sdks/bulk/README.md#createbulkjob) - Create Bulk Job
* [GetBulkJobById](docs/sdks/bulk/README.md#getbulkjobbyid) - Get Bulk Job
* [CancelBulkJob](docs/sdks/bulk/README.md#cancelbulkjob) - Cancel Bulk Job
* [UploadBulkJobData](docs/sdks/bulk/README.md#uploadbulkjobdata) - Upload Bulk Job Data
* [ListBulkJobResult](docs/sdks/bulk/README.md#listbulkjobresult) - List Bulk Job Result
* [RunBulkJob](docs/sdks/bulk/README.md#runbulkjob) - Run Bulk Job

### [Campaigns](docs/sdks/campaigns/README.md)

* [GetCampaigns](docs/sdks/campaigns/README.md#getcampaigns) - List eMarketing Campaigns
* [GetEmailTemplates](docs/sdks/campaigns/README.md#getemailtemplates) - List Email Templates
* [SendEMarketingEmails](docs/sdks/campaigns/README.md#sendemarketingemails) - Send Email To Recipients
* [GetEmarketingEmailStatus](docs/sdks/campaigns/README.md#getemarketingemailstatus) - List Emarketing Email Status

### [CardTokens](docs/sdks/cardtokens/README.md)

* [CreateCardTokens](docs/sdks/cardtokens/README.md#createcardtokens) - Create a Credit Card Token

### [Compliance](docs/sdks/compliance/README.md)

* [GetConfiguration](docs/sdks/compliance/README.md#getconfiguration) - Get Communication Config
* [UpdateConfiguration](docs/sdks/compliance/README.md#updateconfiguration) - Update Communication Config
* [GetCommunicationLogMessages](docs/sdks/compliance/README.md#getcommunicationlogmessages) - List Communication Messages
* [FilterCommunicationLogMessages](docs/sdks/compliance/README.md#filtercommunicationlogmessages) - List Communication Messages

### [Contacts](docs/sdks/contacts/README.md)

* [CreateContactGroup](docs/sdks/contacts/README.md#createcontactgroup) - Create Contact Group
* [ListContactGroups](docs/sdks/contacts/README.md#listcontactgroups) - List Contact Groups
* [GetContactGroupById](docs/sdks/contacts/README.md#getcontactgroupbyid) - Get Contact Group
* [UpdateContactGroup](docs/sdks/contacts/README.md#updatecontactgroup) - Update Contact Group
* [DeleteContactGroup](docs/sdks/contacts/README.md#deletecontactgroup) - Delete Contact Group
* [GetContactIdsByContactGroup](docs/sdks/contacts/README.md#getcontactidsbycontactgroup) - Get Ids in Contact Group
* [AddContactToContactGroup](docs/sdks/contacts/README.md#addcontacttocontactgroup) - Add Contact To Group
* [RemoveContactFromContactGroup](docs/sdks/contacts/README.md#removecontactfromcontactgroup) - Remove Contact From Group
* [ListContactTypes](docs/sdks/contacts/README.md#listcontacttypes) - List Contact Types
* [ListContacts](docs/sdks/contacts/README.md#listcontacts) - List Contacts
* [UpdateContacts](docs/sdks/contacts/README.md#updatecontacts) - Update Contacts
* [PatchContacts](docs/sdks/contacts/README.md#patchcontacts) - Patch Contacts
* [CreateContacts](docs/sdks/contacts/README.md#createcontacts) - Create Contacts
* [ListContactsPostFilters](docs/sdks/contacts/README.md#listcontactspostfilters) - List Contacts
* [GetContactObfuscationStatusById](docs/sdks/contacts/README.md#getcontactobfuscationstatusbyid) - Get Obfuscation Status
* [GetChangeHistoryForASpecificContact](docs/sdks/contacts/README.md#getchangehistoryforaspecificcontact) - Get Contact Change History
* [GetContactById](docs/sdks/contacts/README.md#getcontactbyid) - Get Contact
* [UpdateContactById](docs/sdks/contacts/README.md#updatecontactbyid) - Update Contact
* [PatchContactById](docs/sdks/contacts/README.md#patchcontactbyid) - Patch Contact
* [DeleteContactById](docs/sdks/contacts/README.md#deletecontactbyid) - Delete Contact
* [UpdateContactCustomFieldAnswers](docs/sdks/contacts/README.md#updatecontactcustomfieldanswers) - Update Custom Field Answers
* [MergeContacts](docs/sdks/contacts/README.md#mergecontacts) - Merge Contacts
* [ObfuscateContactById](docs/sdks/contacts/README.md#obfuscatecontactbyid) - Obfuscate a Contact
* [DeleteContactProfileImage](docs/sdks/contacts/README.md#deletecontactprofileimage) - Delete Contact Profile Picture
* [AssignContactProfileImage](docs/sdks/contacts/README.md#assigncontactprofileimage) - Assign Contact Profile Picture
* [GetContactRelationshipsById](docs/sdks/contacts/README.md#getcontactrelationshipsbyid) - Get Related Contact Ids
* [CreateContactRelationship](docs/sdks/contacts/README.md#createcontactrelationship) - Add Contact Relationship
* [DeleteContactRelationship](docs/sdks/contacts/README.md#deletecontactrelationship) - Delete Contact Relationship

### [CustomFields](docs/sdks/customfields/README.md)

* [ListCustomFields](docs/sdks/customfields/README.md#listcustomfields) - List Custom Fields
* [CreateCustomField](docs/sdks/customfields/README.md#createcustomfield) - Create Custom Field
* [UpdateCustomField](docs/sdks/customfields/README.md#updatecustomfield) - Update Custom Field
* [GetCustomField](docs/sdks/customfields/README.md#getcustomfield) - Get Custom Field
* [UpdateCustomFieldAdvancedLogic](docs/sdks/customfields/README.md#updatecustomfieldadvancedlogic) - Update Advanced Logic
* [CreateCustomFieldTranslation](docs/sdks/customfields/README.md#createcustomfieldtranslation) - Create Custom Fld. Translation
* [UpdateCustomFieldTranslation](docs/sdks/customfields/README.md#updatecustomfieldtranslation) - Update Custom Fld. Translation

### [Discounts](docs/sdks/discounts/README.md)

* [ListEventDiscounts](docs/sdks/discounts/README.md#listeventdiscounts) - List Event Discounts
* [CreateEventDiscount](docs/sdks/discounts/README.md#createeventdiscount) - Create Event Discount
* [ListDiscountedAgendaItems](docs/sdks/discounts/README.md#listdiscountedagendaitems) - List Discounted Agenda Items
* [UpdateEventDiscount](docs/sdks/discounts/README.md#updateeventdiscount) - Update Event Discount
* [LinkAgendaItemToDiscount](docs/sdks/discounts/README.md#linkagendaitemtodiscount) - Link Agenda Item to Discount
* [UnlinkAgendaItemFromDiscount](docs/sdks/discounts/README.md#unlinkagendaitemfromdiscount) - Unlink Agenda Item Discount

### [Emails](docs/sdks/emails/README.md)

* [GetBounceDetails](docs/sdks/emails/README.md#getbouncedetails) - List Email Bounces
* [GetEmailsHistory](docs/sdks/emails/README.md#getemailshistory) - Get Emails History Data
* [~~GetEmailStatus~~](docs/sdks/emails/README.md#getemailstatus) - List Email Status :warning: **Deprecated**

### [EventCredits](docs/sdks/eventcredits/README.md)

* [GetAttendeeCredits](docs/sdks/eventcredits/README.md#getattendeecredits) - List Attendee Event Credits

### [EventFeatures](docs/sdks/eventfeatures/README.md)

* [GetEventFeatures](docs/sdks/eventfeatures/README.md#geteventfeatures) - List Event Features
* [UpdateEventFeatures](docs/sdks/eventfeatures/README.md#updateeventfeatures) - Update Event Feature
* [LaunchEventFeatures](docs/sdks/eventfeatures/README.md#launcheventfeatures) - Launch Event Feature
* [ListEventWeblinks](docs/sdks/eventfeatures/README.md#listeventweblinks) - List Event Weblinks

### [EventRole](docs/sdks/eventrole/README.md)

* [ListEventRoleAssignment](docs/sdks/eventrole/README.md#listeventroleassignment) - List Event Role Assignments
* [CreateEventRoleAssignment](docs/sdks/eventrole/README.md#createeventroleassignment) - Assign Event Role
* [DeleteEventRoleAssignment](docs/sdks/eventrole/README.md#deleteeventroleassignment) - Unassign Event Role

### [EventTravel](docs/sdks/eventtravel/README.md)

* [GetAirActualDetail](docs/sdks/eventtravel/README.md#getairactualdetail) - Get Air Actual
* [GetAirRequests](docs/sdks/eventtravel/README.md#getairrequests) - Get Air Requests
* [GetAlternateTravelAnswers](docs/sdks/eventtravel/README.md#getalternatetravelanswers) - Get Alternate Travel Answers
* [GetHotelRequests](docs/sdks/eventtravel/README.md#gethotelrequests) - Get Hotel Requests
* [GetHousingReservationRequests](docs/sdks/eventtravel/README.md#gethousingreservationrequests) - Get Housing Requests

### [Events](docs/sdks/events/README.md)

* [ListAdmissionItems](docs/sdks/events/README.md#listadmissionitems) - List Admission Items
* [ListAdmissionItemsPostFilters](docs/sdks/events/README.md#listadmissionitemspostfilters) - List Admission Items
* [GetEventQuestions](docs/sdks/events/README.md#geteventquestions) - List Event Questions
* [GetChoicesForQuestion](docs/sdks/events/README.md#getchoicesforquestion) - Get Question Choices
* [GetEvents](docs/sdks/events/README.md#getevents) - List Events
* [CreateEventAsync](docs/sdks/events/README.md#createeventasync) - Create Event Async
* [GetEventAsyncStatus](docs/sdks/events/README.md#geteventasyncstatus) - Get Event Async Status
* [GetEventCopyStatus](docs/sdks/events/README.md#geteventcopystatus) - Get Event Copy Status
* [SendEventEmails](docs/sdks/events/README.md#sendeventemails) - Send Email To Attendees
* [GetEventEmailStatus](docs/sdks/events/README.md#geteventemailstatus) - List Event Email Status
* [GetEventsPostFilters](docs/sdks/events/README.md#geteventspostfilters) - List Events
* [GetEventById](docs/sdks/events/README.md#geteventbyid) - Get Event
* [UpdateEvent](docs/sdks/events/README.md#updateevent) - Update Event
* [EventCheckIn](docs/sdks/events/README.md#eventcheckin) - Event Check-In
* [DeleteEventCheckIn](docs/sdks/events/README.md#deleteeventcheckin) - Remove Check-In
* [CopyEvent](docs/sdks/events/README.md#copyevent) - Copy Event
* [AnswerEventCustomField](docs/sdks/events/README.md#answereventcustomfield) - Event Custom Field Answers
* [ListDonationItems](docs/sdks/events/README.md#listdonationitems) - List Donation Items
* [ListDonationItemsPostFilter](docs/sdks/events/README.md#listdonationitemspostfilter) - List Donation Items
* [ListEventEmails](docs/sdks/events/README.md#listeventemails) - List Event Emails
* [ListFeeItems](docs/sdks/events/README.md#listfeeitems) - List Fee Items
* [GetInvitationList](docs/sdks/events/README.md#getinvitationlist) - List Invitation Lists
* [ListMembershipItems](docs/sdks/events/README.md#listmembershipitems) - List Membership Items
* [ListMembershipItemsPostFilter](docs/sdks/events/README.md#listmembershipitemspostfilter) - List Membership Items
* [GetOrders](docs/sdks/events/README.md#getorders) - List Orders
* [GetOrderItems](docs/sdks/events/README.md#getorderitems) - List Order Items
* [AssociateDiscountCodeToOrderItem](docs/sdks/events/README.md#associatediscountcodetoorderitem) - Assign Discount to Order Item
* [GetEventPlanningDocuments](docs/sdks/events/README.md#geteventplanningdocuments) - List Event Planning Documents
* [ListQuantityItems](docs/sdks/events/README.md#listquantityitems) - List Quantity Items
* [ListQuantityItemsPostFilter](docs/sdks/events/README.md#listquantityitemspostfilter) - List Quantity Items
* [ListRegistrationPaths](docs/sdks/events/README.md#listregistrationpaths) - List Registration Paths
* [ListRegistrationTypes](docs/sdks/events/README.md#listregistrationtypes) - List Registration Types
* [UpdateRegistrationType](docs/sdks/events/README.md#updateregistrationtype) - Update Event Registration Type
* [ListTaxes](docs/sdks/events/README.md#listtaxes) - List Taxes
* [GetTransactions](docs/sdks/events/README.md#gettransactions) - List Transactions
* [PostTransactions](docs/sdks/events/README.md#posttransactions) - Create Transaction
* [GetTransactionItems](docs/sdks/events/README.md#gettransactionitems) - List Transaction Items
* [ListEventUserGroups](docs/sdks/events/README.md#listeventusergroups) - List Event User Groups
* [AssociateEventUserGroup](docs/sdks/events/README.md#associateeventusergroup) - Associate User Group to Event
* [DisassociateEventUserGroup](docs/sdks/events/README.md#disassociateeventusergroup) - Disassociate Group from Event
* [ListEventVouchers](docs/sdks/events/README.md#listeventvouchers) - List Event Vouchers
* [ListEventVouchersPostFilter](docs/sdks/events/README.md#listeventvoucherspostfilter) - List Event Vouchers (Filter)
* [ListEventVoucherAttendees](docs/sdks/events/README.md#listeventvoucherattendees) - List Voucher Attendees
* [UpdateQuantityItemRegistrationForAttendee](docs/sdks/events/README.md#updatequantityitemregistrationforattendee) - Update Quantity Item
* [ListSessionsAttendance](docs/sdks/events/README.md#listsessionsattendance) - Session Attendance
* [ListSessionsEnrollment](docs/sdks/events/README.md#listsessionsenrollment) - List Session Registrants
* [ListSessionsEnrollmentPostFilter](docs/sdks/events/README.md#listsessionsenrollmentpostfilter) - List Session Registrants
* [DeleteSessionAttendance](docs/sdks/events/README.md#deletesessionattendance) - Del Session Check-in
* [SessionCheckIn](docs/sdks/events/README.md#sessioncheckin) - Session Check-In
* [UpdateSessionCheckIn](docs/sdks/events/README.md#updatesessioncheckin) - Update Session Check-In
* [CreateSessionEnrollment](docs/sdks/events/README.md#createsessionenrollment) - Create Session Registration
* [DeleteSessionEnrollment](docs/sdks/events/README.md#deletesessionenrollment) - Delete Session Registration

### [EventsPlusHub](docs/sdks/eventsplushub/README.md)

* [ListHubs](docs/sdks/eventsplushub/README.md#listhubs) - List Events+ Hubs
* [GetHubMembers](docs/sdks/eventsplushub/README.md#gethubmembers) - Get Events+ Hub Members

### [Exhibitor](docs/sdks/exhibitor/README.md)

* [GetExhibitorCategories](docs/sdks/exhibitor/README.md#getexhibitorcategories) - List Exhibitor Categories
* [CreateExhibitorCategory](docs/sdks/exhibitor/README.md#createexhibitorcategory) - Create Exhibitor Category
* [UpdateExhibitorCategory](docs/sdks/exhibitor/README.md#updateexhibitorcategory) - Update Exhibitor Category
* [DeleteExhibitorCategory](docs/sdks/exhibitor/README.md#deleteexhibitorcategory) - Delete Exhibitor Category
* [UpdateExhibitorCategoryBanner](docs/sdks/exhibitor/README.md#updateexhibitorcategorybanner) - Assign Banner to Category
* [DeleteExhibitorCategoryImage](docs/sdks/exhibitor/README.md#deleteexhibitorcategoryimage) - Delete Banner from Category
* [ListExhibitors](docs/sdks/exhibitor/README.md#listexhibitors) - List Category's Exhibitors
* [AddExhibitorToExhibitorCategory](docs/sdks/exhibitor/README.md#addexhibitortoexhibitorcategory) - Assign Exhibitor to Category
* [RemoveExhibitorFromExhibitorCategory](docs/sdks/exhibitor/README.md#removeexhibitorfromexhibitorcategory) - Delete Exhibitor from Category
* [GetExhibitorQuestions](docs/sdks/exhibitor/README.md#getexhibitorquestions) - List Exhibitor Questions
* [GetExhibitors](docs/sdks/exhibitor/README.md#getexhibitors) - List Exhibitors
* [CreateExhibitor](docs/sdks/exhibitor/README.md#createexhibitor) - Create Exhibitor
* [GetExhibitor](docs/sdks/exhibitor/README.md#getexhibitor) - Get Exhibitor
* [UpdateExhibitor](docs/sdks/exhibitor/README.md#updateexhibitor) - Update Exhibitor
* [DeleteExhibitor](docs/sdks/exhibitor/README.md#deleteexhibitor) - Delete Exhibitor
* [UpdateExhibitorBanner](docs/sdks/exhibitor/README.md#updateexhibitorbanner) - Assign Exhibitor Banner Image
* [DeleteExhibitorBanner](docs/sdks/exhibitor/README.md#deleteexhibitorbanner) - Delete Exhibitor Banner Image
* [GetExhibitorAnswers](docs/sdks/exhibitor/README.md#getexhibitoranswers) - List Exhibitor Answers
* [UpdateExhibitorAnswers](docs/sdks/exhibitor/README.md#updateexhibitoranswers) - Update Exhibitor Answers
* [ListExhibitorCategories](docs/sdks/exhibitor/README.md#listexhibitorcategories) - List Exhibitor's Categories
* [UpdateExhibitorLogo](docs/sdks/exhibitor/README.md#updateexhibitorlogo) - Assign Exhibitor Logo Image
* [DeleteExhibitorLogo](docs/sdks/exhibitor/README.md#deleteexhibitorlogo) - Delete Exhibitor Logo Image
* [GetLeadQualificationQuestions](docs/sdks/exhibitor/README.md#getleadqualificationquestions) - List Qualification Questions
* [PostRegistrationPack](docs/sdks/exhibitor/README.md#postregistrationpack) - Create Registration Pack
* [GetExhibitorRegistrationPacks](docs/sdks/exhibitor/README.md#getexhibitorregistrationpacks) - List Registration Packs
* [GetRegistrationPack](docs/sdks/exhibitor/README.md#getregistrationpack) - Get Registration Pack
* [UpdateRegistrationPack](docs/sdks/exhibitor/README.md#updateregistrationpack) - Update Registration Pack
* [DeleteRegistrationPack](docs/sdks/exhibitor/README.md#deleteregistrationpack) - Delete Registration Pack
* [GetSponsorshipLevels](docs/sdks/exhibitor/README.md#getsponsorshiplevels) - List Sponsorship Levels
* [GetSponsorshipLevel](docs/sdks/exhibitor/README.md#getsponsorshiplevel) - Get Sponsorship Level

### [ExhibitorContent](docs/sdks/exhibitorcontent/README.md)

* [ListExhibitorFiles](docs/sdks/exhibitorcontent/README.md#listexhibitorfiles) - List Exhibitor Files
* [GetExhibitorFile](docs/sdks/exhibitorcontent/README.md#getexhibitorfile) - Get Exhibitor File
* [UpdateExhibitorFile](docs/sdks/exhibitorcontent/README.md#updateexhibitorfile) - Associate Exhibitor File
* [DisassociateExhibitorFile](docs/sdks/exhibitorcontent/README.md#disassociateexhibitorfile) - Disassociate Exhibitor File
* [ListExhibitorWeblinks](docs/sdks/exhibitorcontent/README.md#listexhibitorweblinks) - List Exhibitor Weblinks
* [CreateExhibitorWeblink](docs/sdks/exhibitorcontent/README.md#createexhibitorweblink) - Create Exhibitor Weblink
* [GetExhibitorWeblink](docs/sdks/exhibitorcontent/README.md#getexhibitorweblink) - Get Exhibitor Weblink
* [UpdateExhibitorWeblink](docs/sdks/exhibitorcontent/README.md#updateexhibitorweblink) - Update Exhibitor Weblink
* [DeleteExhibitorWeblink](docs/sdks/exhibitorcontent/README.md#deleteexhibitorweblink) - Delete Exhibitor Weblink

### [ExhibitorTeam](docs/sdks/exhibitorteam/README.md)

* [ListExhibitorAdmins](docs/sdks/exhibitorteam/README.md#listexhibitoradmins) - List Exhibitor Admins
* [PostExhibitorAdmin](docs/sdks/exhibitorteam/README.md#postexhibitoradmin) - Create Exhibitor Admin
* [GetExhibitorAdmin](docs/sdks/exhibitorteam/README.md#getexhibitoradmin) - Get Exhibitor Admin
* [UpdateExhibitorAdmin](docs/sdks/exhibitorteam/README.md#updateexhibitoradmin) - Update Exhibitor Admin
* [ListBoothStaff](docs/sdks/exhibitorteam/README.md#listboothstaff) - List Booth Staff
* [AssociateBoothStaff](docs/sdks/exhibitorteam/README.md#associateboothstaff) - Create Booth Staff
* [GetBoothStaff](docs/sdks/exhibitorteam/README.md#getboothstaff) - Get Booth Staff Member
* [DeleteBoothStaff](docs/sdks/exhibitorteam/README.md#deleteboothstaff) - Delete Booth Staff Member

### [File](docs/sdks/file/README.md)

* [UploadFile](docs/sdks/file/README.md#uploadfile) - Upload File
* [GetFile](docs/sdks/file/README.md#getfile) - Get File Location

### [Hooks](docs/sdks/hooks/README.md)

* [ListContactHooks](docs/sdks/hooks/README.md#listcontacthooks) - List Contact Hooks
* [CreateContactHook](docs/sdks/hooks/README.md#createcontacthook) - Create Contact Hook
* [UpdateContactHook](docs/sdks/hooks/README.md#updatecontacthook) - Update Contact Hook
* [DeleteContactHook](docs/sdks/hooks/README.md#deletecontacthook) - Delete Contact Hook

### [Housing](docs/sdks/housing/README.md)

* [CreateConnection](docs/sdks/housing/README.md#createconnection) - Create Connection
* [GetHousingEventsSummaries](docs/sdks/housing/README.md#gethousingeventssummaries) - Get Housing Events Summaries
* [GetHousingEventInfo](docs/sdks/housing/README.md#gethousingeventinfo) - Get Housing Event Info
* [GetHousingEventHotels](docs/sdks/housing/README.md#gethousingeventhotels) - Get Housing Event Hotels
* [GetHousingEventHotel](docs/sdks/housing/README.md#gethousingeventhotel) - Get Housing Event Hotel
* [GetHousingEventHotelAvailability](docs/sdks/housing/README.md#gethousingeventhotelavailability) - Get Event Hotel Availability
* [GetHousingEventRoomTypes](docs/sdks/housing/README.md#gethousingeventroomtypes) - Get Housing Event Room Types
* [GetRoomTypeDetails](docs/sdks/housing/README.md#getroomtypedetails) - Get Room Type Details
* [GetRoomTypeInventory](docs/sdks/housing/README.md#getroomtypeinventory) - Get Room Type Inventory
* [GetHousingEventInventory](docs/sdks/housing/README.md#gethousingeventinventory) - Get Housing Event Inventory
* [GetHousingEventReservations](docs/sdks/housing/README.md#gethousingeventreservations) - Get Housing Event Reservations
* [CreateReservationRequest](docs/sdks/housing/README.md#createreservationrequest) - Create Reservation Request
* [GetReservationRequest](docs/sdks/housing/README.md#getreservationrequest) - Get Reservation Request
* [UpdateReservationRequest](docs/sdks/housing/README.md#updatereservationrequest) - Update Reservation Request
* [CancelReservationRequest](docs/sdks/housing/README.md#cancelreservationrequest) - Cancel Reservation Request
* [LinkReservation](docs/sdks/housing/README.md#linkreservation) - Link Reservation
* [UnlinkReservation](docs/sdks/housing/README.md#unlinkreservation) - Unlink Reservation
* [CreateReservation](docs/sdks/housing/README.md#createreservation) - Create Reservation
* [GetReservation](docs/sdks/housing/README.md#getreservation) - Get Reservation
* [CancelReservation](docs/sdks/housing/README.md#cancelreservation) - Cancel Reservation
* [UpdateReservationSync](docs/sdks/housing/README.md#updatereservationsync) - Update Reservation

### [HousingHotels](docs/sdks/housinghotels/README.md)

* [UpdateHotelRoomRates](docs/sdks/housinghotels/README.md#updatehotelroomrates) - Update Hotel Room Rates

### [Leads](docs/sdks/leads/README.md)

* [~~GetEliteratureRequests~~](docs/sdks/leads/README.md#geteliteraturerequests) - List E-literature Requests :warning: **Deprecated**
* [GetLeadQualificationAnswers](docs/sdks/leads/README.md#getleadqualificationanswers) - List Qualification Answers
* [GetLeads](docs/sdks/leads/README.md#getleads) - List Leads
* [GetLeadsPostFiltersData](docs/sdks/leads/README.md#getleadspostfiltersdata) - List Leads

### [MeetingRequest](docs/sdks/meetingrequest/README.md)

* [GetMeetingRequestByEventId](docs/sdks/meetingrequest/README.md#getmeetingrequestbyeventid) - Get MR by Event ID
* [ListMRF](docs/sdks/meetingrequest/README.md#listmrf) - List MR Forms
* [GetMRFById](docs/sdks/meetingrequest/README.md#getmrfbyid) - Get MR Form
* [CreateMeetingRequest](docs/sdks/meetingrequest/README.md#createmeetingrequest) - Create MR (Bulk)
* [UpdateMeetingRequest](docs/sdks/meetingrequest/README.md#updatemeetingrequest) - Update MR (Bulk)
* [ListMeetingRequest](docs/sdks/meetingrequest/README.md#listmeetingrequest) - List MR
* [GetMeetingRequestById](docs/sdks/meetingrequest/README.md#getmeetingrequestbyid) - Get MR
* [ListMeetingRequestDocuments](docs/sdks/meetingrequest/README.md#listmeetingrequestdocuments) - List MR Documents

### [Orders](docs/sdks/orders/README.md)

* [GetAccountOrders](docs/sdks/orders/README.md#getaccountorders) - List Account Orders
* [GetAccountOrderById](docs/sdks/orders/README.md#getaccountorderbyid) - Get Order
* [GetAccountOrderItemsByOrderId](docs/sdks/orders/README.md#getaccountorderitemsbyorderid) - List Account Order Items
* [GetAccountOrderItem](docs/sdks/orders/README.md#getaccountorderitem) - Get Order Item

### [ProcessForm](docs/sdks/processform/README.md)

* [ListProcessFormSubmission](docs/sdks/processform/README.md#listprocessformsubmission) - List Process Form Submissions

### [ProposalDraft](docs/sdks/proposaldraft/README.md)

* [CreateProposalDraft](docs/sdks/proposaldraft/README.md#createproposaldraft) - Beta - Create Proposal Draft

### [RFPAdditionalDetails](docs/sdks/rfpadditionaldetails/README.md)

* [ListRfpPastEvents](docs/sdks/rfpadditionaldetails/README.md#listrfppastevents) - List RFP Past Events
* [CreateRfpPastEvent](docs/sdks/rfpadditionaldetails/README.md#createrfppastevent) - Create RFP Past Event
* [GetRfpPastEvent](docs/sdks/rfpadditionaldetails/README.md#getrfppastevent) - Get RFP Past Event
* [UpdateRfpPastEvent](docs/sdks/rfpadditionaldetails/README.md#updaterfppastevent) - Update RFP Past Event
* [DeleteRfpPastEvent](docs/sdks/rfpadditionaldetails/README.md#deleterfppastevent) - Delete RFP Past Event

### [RFPManagement](docs/sdks/rfpmanagement/README.md)

* [CreateRFP](docs/sdks/rfpmanagement/README.md#createrfp) - Create RFP
* [GetRfpLeadSource](docs/sdks/rfpmanagement/README.md#getrfpleadsource) - Get RFP Lead Source
* [GetRfpLeadSourceSection](docs/sdks/rfpmanagement/README.md#getrfpleadsourcesection) - Get RFP Lead Source Section
* [GetRFP](docs/sdks/rfpmanagement/README.md#getrfp) - Get RFP
* [UpdateRFP](docs/sdks/rfpmanagement/README.md#updaterfp) - Update RFP
* [SubmitRFP](docs/sdks/rfpmanagement/README.md#submitrfp) - Submit RFP

### [RFPRequirements](docs/sdks/rfprequirements/README.md)

* [ListRfpAgendaItems](docs/sdks/rfprequirements/README.md#listrfpagendaitems) - List RFP Agenda Items
* [CreateRfpAgendaItem](docs/sdks/rfprequirements/README.md#createrfpagendaitem) - Create RFP Agenda Item
* [ListRfpAgendaItemSchedules](docs/sdks/rfprequirements/README.md#listrfpagendaitemschedules) - List RFP Agenda Item Schedules
* [GetRfpAgendaItem](docs/sdks/rfprequirements/README.md#getrfpagendaitem) - Get RFP Agenda Item
* [UpdateRfpAgendaItem](docs/sdks/rfprequirements/README.md#updaterfpagendaitem) - Update RFP Agenda Item
* [DeleteRfpAgendaItem](docs/sdks/rfprequirements/README.md#deleterfpagendaitem) - Delete RFP Agenda Item
* [ListRfpAttachments](docs/sdks/rfprequirements/README.md#listrfpattachments) - List RFP Attachments
* [CreateRfpAttachment](docs/sdks/rfprequirements/README.md#createrfpattachment) - Create RFP Attachment
* [GetRfpAttachment](docs/sdks/rfprequirements/README.md#getrfpattachment) - Get RFP Attachment
* [DeleteRfpAttachment](docs/sdks/rfprequirements/README.md#deleterfpattachment) - Delete RFP Attachment
* [ListRfpCustomFields](docs/sdks/rfprequirements/README.md#listrfpcustomfields) - List RFP Custom Field Answers
* [GetRfpCustomFieldAnswers](docs/sdks/rfprequirements/README.md#getrfpcustomfieldanswers) - Get RFP Custom Field Answers
* [UpdateRfpCustomFieldAnswers](docs/sdks/rfprequirements/README.md#updaterfpcustomfieldanswers) - Update Custom Field Answers
* [GetRfpGuestRooms](docs/sdks/rfprequirements/README.md#getrfpguestrooms) - Get RFP Guest Rooms
* [UpdateRfpGuestRooms](docs/sdks/rfprequirements/README.md#updaterfpguestrooms) - Update RFP Guest Rooms
* [ListRfpInternalDocuments](docs/sdks/rfprequirements/README.md#listrfpinternaldocuments) - List RFP Internal Documents
* [GetRfpInternalDocument](docs/sdks/rfprequirements/README.md#getrfpinternaldocument) - Get RFP Internal Document
* [AssociateRfpInternalDocument](docs/sdks/rfprequirements/README.md#associaterfpinternaldocument) - Associate Internal Document
* [DisassociateRfpInternalDocument](docs/sdks/rfprequirements/README.md#disassociaterfpinternaldocument) - Disassociate Internal Document
* [ListRfpQuestions](docs/sdks/rfprequirements/README.md#listrfpquestions) - List RFP Questions
* [CreateRfpQuestion](docs/sdks/rfprequirements/README.md#createrfpquestion) - Create RFP Question
* [GetRfpQuestion](docs/sdks/rfprequirements/README.md#getrfpquestion) - Get RFP Question
* [UpdateRfpQuestion](docs/sdks/rfprequirements/README.md#updaterfpquestion) - Update RFP Question
* [DeleteRfpQuestion](docs/sdks/rfprequirements/README.md#deleterfpquestion) - Delete RFP Question

### [RFPSuppliers](docs/sdks/rfpsuppliers/README.md)

* [ListRfpRecipientsHistory](docs/sdks/rfpsuppliers/README.md#listrfprecipientshistory) - List RFP Recipients History
* [GetRfpSuppliers](docs/sdks/rfpsuppliers/README.md#getrfpsuppliers) - List RFP Suppliers
* [GetRfpSupplier](docs/sdks/rfpsuppliers/README.md#getrfpsupplier) - Get RFP Supplier
* [AssociateRfpSupplier](docs/sdks/rfpsuppliers/README.md#associaterfpsupplier) - Associate Supplier to RFP
* [DisassociateRfpSupplier](docs/sdks/rfpsuppliers/README.md#disassociaterfpsupplier) - Disassociate RFP Supplier

### [Seating](docs/sdks/seating/README.md)

* [ListSeating](docs/sdks/seating/README.md#listseating) - List Seating
* [GetEventTableAssignments](docs/sdks/seating/README.md#geteventtableassignments) - List All Seating Assignments
* [GetSeating](docs/sdks/seating/README.md#getseating) - Get Seating
* [GetTableAssignment](docs/sdks/seating/README.md#gettableassignment) - List Seating Assignments
* [ListTables](docs/sdks/seating/README.md#listtables) - List Tables
* [GetTable](docs/sdks/seating/README.md#gettable) - Get Table
* [ListSeats](docs/sdks/seating/README.md#listseats) - List Seats
* [GetSeat](docs/sdks/seating/README.md#getseat) - Get Seat

### [Sessions](docs/sdks/sessions/README.md)

* [GetSessionLocation](docs/sdks/sessions/README.md#getsessionlocation) - List Session Locations
* [AddSessionLocation](docs/sdks/sessions/README.md#addsessionlocation) - Add Session Location
* [CreateProgramItem](docs/sdks/sessions/README.md#createprogramitem) - Create Program Item
* [ListProgramItems](docs/sdks/sessions/README.md#listprogramitems) - List Program Items
* [FilterProgramItemDocuments](docs/sdks/sessions/README.md#filterprogramitemdocuments) - Filter Program Item Documents
* [ListProgramItemsPostFilters](docs/sdks/sessions/README.md#listprogramitemspostfilters) - List Program Items
* [UpdateProgramItem](docs/sdks/sessions/README.md#updateprogramitem) - Update Program Item
* [DeleteProgramItem](docs/sdks/sessions/README.md#deleteprogramitem) - Delete Session Program Item
* [~~GetProgramItemDocuments~~](docs/sdks/sessions/README.md#getprogramitemdocuments) - Get Program Item Documents :warning: **Deprecated**
* [RelateProgramItemToSessionDocument](docs/sdks/sessions/README.md#relateprogramitemtosessiondocument) - Add Program Item Document
* [GetProgramItemSessionDocument](docs/sdks/sessions/README.md#getprogramitemsessiondocument) - Get Program Item Document
* [DeleteProgramItemSessionDocument](docs/sdks/sessions/README.md#deleteprogramitemsessiondocument) - Delete Program Item Document
* [ListSessionsCategories](docs/sdks/sessions/README.md#listsessionscategories) - List Session Categories
* [CreateSessionCategory](docs/sdks/sessions/README.md#createsessioncategory) - Create Session Category
* [GetSessionSegments](docs/sdks/sessions/README.md#getsessionsegments) - Get Session Segments
* [ListSessions](docs/sdks/sessions/README.md#listsessions) - List Sessions
* [CreateSession](docs/sdks/sessions/README.md#createsession) - Create Session
* [ListSessionsPostFilters](docs/sdks/sessions/README.md#listsessionspostfilters) - List Sessions
* [GetSessionById](docs/sdks/sessions/README.md#getsessionbyid) - Get Session
* [UpdateSession](docs/sdks/sessions/README.md#updatesession) - Update Session
* [DeleteSession](docs/sdks/sessions/README.md#deletesession) - Delete Session
* [UpdateSessionCustomFieldAnswers](docs/sdks/sessions/README.md#updatesessioncustomfieldanswers) - Update Custom Field Answers
* [ListSessionDocs](docs/sdks/sessions/README.md#listsessiondocs) - List Session Documents
* [GetSessionDoc](docs/sdks/sessions/README.md#getsessiondoc) - Get Session Document
* [AddSessionDoc](docs/sdks/sessions/README.md#addsessiondoc) - Add Document To Session
* [DeleteSessionDocument](docs/sdks/sessions/README.md#deletesessiondocument) - Delete Document from Session
* [ListSessionSpeakers](docs/sdks/sessions/README.md#listsessionspeakers) - List Session's Speakers
* [AddSpeakerToSession](docs/sdks/sessions/README.md#addspeakertosession) - Assign Speaker to Session
* [RemoveSpeakerFromSession](docs/sdks/sessions/README.md#removespeakerfromsession) - Delete Speaker From Session

### [Signatures](docs/sdks/signatures/README.md)

* [GetSignatures](docs/sdks/signatures/README.md#getsignatures) - List Signatures

### [Speakers](docs/sdks/speakers/README.md)

* [GetSessionProgramSpeakers](docs/sdks/speakers/README.md#getsessionprogramspeakers) - Get Session Program Speakers
* [ListSessionProgramSpeakersPostFilters](docs/sdks/speakers/README.md#listsessionprogramspeakerspostfilters) - List Session Program Speakers
* [CreateSessionProgramSpeaker](docs/sdks/speakers/README.md#createsessionprogramspeaker) - Add Session Program Speaker
* [GetSessionProgramSpeaker](docs/sdks/speakers/README.md#getsessionprogramspeaker) - Get Session Program Speaker
* [DeleteSessionProgramSpeaker](docs/sdks/speakers/README.md#deletesessionprogramspeaker) - Delete Session Program Speaker
* [ListSpeakersCategories](docs/sdks/speakers/README.md#listspeakerscategories) - List Speakers Categories
* [AddSpeakerCategory](docs/sdks/speakers/README.md#addspeakercategory) - Create Speaker Category
* [ListSpeakers](docs/sdks/speakers/README.md#listspeakers) - List Speakers
* [CreateSpeaker](docs/sdks/speakers/README.md#createspeaker) - Create Speaker
* [ListSpeakersPostFilter](docs/sdks/speakers/README.md#listspeakerspostfilter) - List Speakers
* [UpdateSpeaker](docs/sdks/speakers/README.md#updatespeaker) - Update Speaker
* [DeleteSpeaker](docs/sdks/speakers/README.md#deletespeaker) - Delete Speaker
* [ListSpeakerDocs](docs/sdks/speakers/README.md#listspeakerdocs) - List Speaker's Documents
* [GetSpeakerDoc](docs/sdks/speakers/README.md#getspeakerdoc) - Get a document for a speaker
* [AddSpeakerDoc](docs/sdks/speakers/README.md#addspeakerdoc) - Add Document To Speaker
* [DeleteSpeakerDocument](docs/sdks/speakers/README.md#deletespeakerdocument) - Delete Document From Speaker
* [DeleteSpeakerProfileImage](docs/sdks/speakers/README.md#deletespeakerprofileimage) - Delete Speaker Profile Picture
* [AssignSpeakerProfileImage](docs/sdks/speakers/README.md#assignspeakerprofileimage) - Assign Speaker Profile Picture
* [ListSpeakerSessions](docs/sdks/speakers/README.md#listspeakersessions) - List Speaker's Sessions

### [Surveys](docs/sdks/surveys/README.md)

* [GetAllEventSurveyResponses](docs/sdks/surveys/README.md#getalleventsurveyresponses) - List All Event Responses
* [GetEventSurveys](docs/sdks/surveys/README.md#geteventsurveys) - List Event Surveys
* [GetEventSurveyQuestions](docs/sdks/surveys/README.md#geteventsurveyquestions) - List Event Survey Questions
* [GetEventSurveyRespondents](docs/sdks/surveys/README.md#geteventsurveyrespondents) - List Event Survey Respondents
* [CreateEventSurveyRespondent](docs/sdks/surveys/README.md#createeventsurveyrespondent) - Create Event Survey Respondent
* [UpdateEventSurveyRespondent](docs/sdks/surveys/README.md#updateeventsurveyrespondent) - Update Event Survey Respondent
* [CreateEventSurveyResponses](docs/sdks/surveys/README.md#createeventsurveyresponses) - Create Event Survey Responses
* [GetEventSurveyResponses](docs/sdks/surveys/README.md#geteventsurveyresponses) - List Event Survey Responses
* [GetLargeChoices](docs/sdks/surveys/README.md#getlargechoices) - List Large Choices
* [GetQuestions](docs/sdks/surveys/README.md#getquestions) - List Questions
* [GetRespondents](docs/sdks/surveys/README.md#getrespondents) - List Respondents
* [GetResponses](docs/sdks/surveys/README.md#getresponses) - List Responses
* [GetStandardSurveys](docs/sdks/surveys/README.md#getstandardsurveys) - List Standalone Surveys
* [GetStandardSurveyResponses](docs/sdks/surveys/README.md#getstandardsurveyresponses) - List Stdl. Survey Responses
* [GetStandardSurveyEmailTemplates](docs/sdks/surveys/README.md#getstandardsurveyemailtemplates) - List Stdl. Survey Email Templ.
* [GetStandardSurveyQuestions](docs/sdks/surveys/README.md#getstandardsurveyquestions) - List Stdl. Survey Questions
* [GetStandardSurveyRespondents](docs/sdks/surveys/README.md#getstandardsurveyrespondents) - List Stdl. Survey Respondents
* [CreateStandardSurveyRespondent](docs/sdks/surveys/README.md#createstandardsurveyrespondent) - Create Stdl. Survey Respondent
* [UpdateStandardSurveyRespondent](docs/sdks/surveys/README.md#updatestandardsurveyrespondent) - Update Stdl. Survey Respondent
* [SendStandardSurveyEmail](docs/sdks/surveys/README.md#sendstandardsurveyemail) - Send Standalone Survey Email
* [CreateStandardSurveyResponses](docs/sdks/surveys/README.md#createstandardsurveyresponses) - Create Stdl. Survey Responses
* [UpdateStandardSurveyResponses](docs/sdks/surveys/README.md#updatestandardsurveyresponses) - Update Stdl. Survey Responses
* [GetSurvey](docs/sdks/surveys/README.md#getsurvey) - List Surveys

### [Transactions](docs/sdks/transactions/README.md)

* [GetAccountTransactions](docs/sdks/transactions/README.md#getaccounttransactions) - List Account Transactions
* [GetTransaction](docs/sdks/transactions/README.md#gettransaction) - Get Transaction
* [GetAccountTransactionItems](docs/sdks/transactions/README.md#getaccounttransactionitems) - List Account Transaction Items
* [GetAccountTransactionItem](docs/sdks/transactions/README.md#getaccounttransactionitem) - Get Transaction Item

### [TravelAccounts](docs/sdks/travelaccounts/README.md)

* [ListTravelAccounts](docs/sdks/travelaccounts/README.md#listtravelaccounts) - List Travel Accounts
* [ListSupplierAccounts](docs/sdks/travelaccounts/README.md#listsupplieraccounts) - List Supplier Accounts
* [GetTravelAccount](docs/sdks/travelaccounts/README.md#gettravelaccount) - Get Travel Account
* [GetSupplierAccount](docs/sdks/travelaccounts/README.md#getsupplieraccount) - Get Supplier Account

### [TravelRFPs](docs/sdks/travelrfps/README.md)

* [ListTravelPrograms](docs/sdks/travelrfps/README.md#listtravelprograms) - List Travel Programs
* [ListTravelProgramsQuestions](docs/sdks/travelrfps/README.md#listtravelprogramsquestions) - List Travel Programs Questions
* [GetTravelProgram](docs/sdks/travelrfps/README.md#gettravelprogram) - Get Travel Program
* [ListTravelProgramQuestions](docs/sdks/travelrfps/README.md#listtravelprogramquestions) - List Travel Program Questions
* [GetTravelProgramQuestion](docs/sdks/travelrfps/README.md#gettravelprogramquestion) - Get Travel Program Question
* [ListTravelProposals](docs/sdks/travelrfps/README.md#listtravelproposals) - List Travel Proposals
* [ListTravelProposalBids](docs/sdks/travelrfps/README.md#listtravelproposalbids) - List Travel Proposal Bids
* [GetTravelProposalBid](docs/sdks/travelrfps/README.md#gettravelproposalbid) - Get Travel Proposal Bid
* [ListTravelBuyerProposalBids](docs/sdks/travelrfps/README.md#listtravelbuyerproposalbids) - List Buyer Proposal Bids
* [GetTravelBuyerProposalBid](docs/sdks/travelrfps/README.md#gettravelbuyerproposalbid) - Get Buyer Proposal Bid
* [ListTravelProposalStaticContent](docs/sdks/travelrfps/README.md#listtravelproposalstaticcontent) - List Static Contents
* [GetTravelProposal](docs/sdks/travelrfps/README.md#gettravelproposal) - Get Travel Proposal
* [GetTravelProposalStaticContent](docs/sdks/travelrfps/README.md#gettravelproposalstaticcontent) - Get Static Content

### [TravelSuppliers](docs/sdks/travelsuppliers/README.md)

* [PropertyApiListBrands](docs/sdks/travelsuppliers/README.md#propertyapilistbrands) - List Supplier Brands
* [PropertyApiGetBrand](docs/sdks/travelsuppliers/README.md#propertyapigetbrand) - Get Supplier Brand
* [PropertyApiListChains](docs/sdks/travelsuppliers/README.md#propertyapilistchains) - List Supplier Chains
* [PropertyApiGetChain](docs/sdks/travelsuppliers/README.md#propertyapigetchain) - Get Supplier Chain
* [PropertyApiListProperties](docs/sdks/travelsuppliers/README.md#propertyapilistproperties) - List Supplier Properties
* [PropertyApiGetProperty](docs/sdks/travelsuppliers/README.md#propertyapigetproperty) - Get Supplier Property
* [BtApiGetPropertyRooms](docs/sdks/travelsuppliers/README.md#btapigetpropertyrooms) - List Supplier Property Rooms
* [PropertyApiGetPropertyRoom](docs/sdks/travelsuppliers/README.md#propertyapigetpropertyroom) - Get Supplier Property Room

### [Usage](docs/sdks/usage/README.md)

* [GetUsage](docs/sdks/usage/README.md#getusage) - Get Current Usage
* [GetUsageTier](docs/sdks/usage/README.md#getusagetier) - Get Current Usage Tier

### [UserSCIM](docs/sdks/userscim/README.md)

* [GetUserGroups](docs/sdks/userscim/README.md#getusergroups) - Get SCIM Groups
* [GetResourceTypes](docs/sdks/userscim/README.md#getresourcetypes) - List Resource Types
* [GetResourceType](docs/sdks/userscim/README.md#getresourcetype) - Get Resource Type
* [GetSchemas](docs/sdks/userscim/README.md#getschemas) - List Schemas
* [GetSchema](docs/sdks/userscim/README.md#getschema) - Get Schema
* [GetServiceProviderConfig](docs/sdks/userscim/README.md#getserviceproviderconfig) - Get Service Provider Config
* [CreateUser](docs/sdks/userscim/README.md#createuser) - Create User
* [ListUsers](docs/sdks/userscim/README.md#listusers) - List Users
* [GetUser](docs/sdks/userscim/README.md#getuser) - Get User
* [UpdateUser](docs/sdks/userscim/README.md#updateuser) - Update User
* [DeleteUser](docs/sdks/userscim/README.md#deleteuser) - Delete User

### [Users](docs/sdks/users/README.md)

* [GetAccountUserGroups](docs/sdks/users/README.md#getaccountusergroups) - List Account User Groups
* [CreateAccountUserGroup](docs/sdks/users/README.md#createaccountusergroup) - Create Account User Group
* [GetAccountUserGroup](docs/sdks/users/README.md#getaccountusergroup) - Get Account User Group
* [UpdateAccountUserGroup](docs/sdks/users/README.md#updateaccountusergroup) - Update Account User Group
* [DeleteAccountUserGroup](docs/sdks/users/README.md#deleteaccountusergroup) - Delete Account User Group
* [AddUserToAccountUserGroup](docs/sdks/users/README.md#addusertoaccountusergroup) - Associate User to Group
* [DeleteUserFromAccountUserGroup](docs/sdks/users/README.md#deleteuserfromaccountusergroup) - Delete User from Group
* [ListAccountUsers](docs/sdks/users/README.md#listaccountusers) - List Account Users
* [ListAccountUsersFilter](docs/sdks/users/README.md#listaccountusersfilter) - List Account Users
* [GetAccountUser](docs/sdks/users/README.md#getaccountuser) - Get Account User
* [UpdateAccountUserCustomFieldAnswer](docs/sdks/users/README.md#updateaccountusercustomfieldanswer) - Update Custom Field Answer

### [VenueAvailability](docs/sdks/venueavailability/README.md)

* [GetVenueAvailabilitySettings](docs/sdks/venueavailability/README.md#getvenueavailabilitysettings) - Get Availability Settings
* [UpdateVenueAvailabilitySettings](docs/sdks/venueavailability/README.md#updatevenueavailabilitysettings) - Update Availability Settings
* [ListVenueNeedDates](docs/sdks/venueavailability/README.md#listvenueneeddates) - List Venue Need Dates
* [CreateVenueNeedDate](docs/sdks/venueavailability/README.md#createvenueneeddate) - Create Venue Need Date
* [GetVenueNeedDate](docs/sdks/venueavailability/README.md#getvenueneeddate) - Get Venue Need Date
* [UpdateVenueNeedDate](docs/sdks/venueavailability/README.md#updatevenueneeddate) - Update Venue Need Date
* [DeleteVenueNeedDate](docs/sdks/venueavailability/README.md#deletevenueneeddate) - Delete Venue Need Date

### [VenueContent](docs/sdks/venuecontent/README.md)

* [GetVenueAmenities](docs/sdks/venuecontent/README.md#getvenueamenities) - Get Venue Amenities
* [UpdateVenueAmenities](docs/sdks/venuecontent/README.md#updatevenueamenities) - Update Venue Amenities
* [ListVenueAttractions](docs/sdks/venuecontent/README.md#listvenueattractions) - List Venue Attractions
* [CreateVenueAttraction](docs/sdks/venuecontent/README.md#createvenueattraction) - Create Venue Attraction
* [GetVenueAttraction](docs/sdks/venuecontent/README.md#getvenueattraction) - Get Venue Attraction
* [UpdateVenueAttraction](docs/sdks/venuecontent/README.md#updatevenueattraction) - Update Venue Attraction
* [DeleteVenueAttraction](docs/sdks/venuecontent/README.md#deletevenueattraction) - Delete Venue Attraction
* [AssociateAttractionImage](docs/sdks/venuecontent/README.md#associateattractionimage) - Associate Attraction Image
* [GetAttractionImages](docs/sdks/venuecontent/README.md#getattractionimages) - Get Attraction Images
* [DisassociateAttractionImage](docs/sdks/venuecontent/README.md#disassociateattractionimage) - Remove Attraction Image
* [CreateVenueImageMetadata](docs/sdks/venuecontent/README.md#createvenueimagemetadata) - Create Venue Image Metadata
* [ListVenueImagesMetadata](docs/sdks/venuecontent/README.md#listvenueimagesmetadata) - List Venue Images Metadata
* [UpdateVenueImageMetadata](docs/sdks/venuecontent/README.md#updatevenueimagemetadata) - Update Venue Image Metadata
* [GetVenueImageMetadata](docs/sdks/venuecontent/README.md#getvenueimagemetadata) - Get Venue Image Metadata
* [AssociateVenueImage](docs/sdks/venuecontent/README.md#associatevenueimage) - Associate Venue Image
* [DisassociateVenueImage](docs/sdks/venuecontent/README.md#disassociatevenueimage) - Remove Venue Image

### [VenueLeadCatchers](docs/sdks/venueleadcatchers/README.md)

* [CreateLeadCatcher](docs/sdks/venueleadcatchers/README.md#createleadcatcher) - Create Lead Catcher
* [ListLeadCatchersOverview](docs/sdks/venueleadcatchers/README.md#listleadcatchersoverview) - List Lead Catchers Overview
* [UpdateLeadCatcher](docs/sdks/venueleadcatchers/README.md#updateleadcatcher) - Update Lead Catcher
* [PatchLeadCatcher](docs/sdks/venueleadcatchers/README.md#patchleadcatcher) - Patch Lead Catcher
* [DeleteLeadCatcher](docs/sdks/venueleadcatchers/README.md#deleteleadcatcher) - Delete Lead Catcher
* [GetLeadCatcherOverview](docs/sdks/venueleadcatchers/README.md#getleadcatcheroverview) - Get Lead Catcher Overview

### [VenueMeetingRooms](docs/sdks/venuemeetingrooms/README.md)

* [CreateMeetingRoom](docs/sdks/venuemeetingrooms/README.md#createmeetingroom) - Create Meeting Room
* [ListMeetingRoomsOverviews](docs/sdks/venuemeetingrooms/README.md#listmeetingroomsoverviews) - List Meeting Rooms Overviews
* [UpdateMeetingRoom](docs/sdks/venuemeetingrooms/README.md#updatemeetingroom) - Update Meeting Room
* [PatchMeetingRoom](docs/sdks/venuemeetingrooms/README.md#patchmeetingroom) - Patch Meeting Room
* [AssociateMeetingRoomImage](docs/sdks/venuemeetingrooms/README.md#associatemeetingroomimage) - Associate Meeting Room Image
* [ListMeetingRoomImages](docs/sdks/venuemeetingrooms/README.md#listmeetingroomimages) - List Meeting Room Images
* [DisassociateMeetingRoomImage](docs/sdks/venuemeetingrooms/README.md#disassociatemeetingroomimage) - Remove Meeting Room Image
* [GetMeetingRoomOverview](docs/sdks/venuemeetingrooms/README.md#getmeetingroomoverview) - Get Meeting Room Overview

### [VenueProfiles](docs/sdks/venueprofiles/README.md)

* [UpdateVenueDetails](docs/sdks/venueprofiles/README.md#updatevenuedetails) - Update Venue Details
* [PatchVenueDetails](docs/sdks/venueprofiles/README.md#patchvenuedetails) - Patch Venue Details
* [GetVenueDetailsOverview](docs/sdks/venueprofiles/README.md#getvenuedetailsoverview) - Get Venue Details Overview
* [UpdateVenueFacility](docs/sdks/venueprofiles/README.md#updatevenuefacility) - Update Venue Facility
* [PatchVenueFacility](docs/sdks/venueprofiles/README.md#patchvenuefacility) - Patch Venue Facility
* [GetVenueRatings](docs/sdks/venueprofiles/README.md#getvenueratings) - Get Venue Ratings
* [UpdateVenueRatings](docs/sdks/venueprofiles/README.md#updatevenueratings) - Update Venue Ratings

### [Video](docs/sdks/video/README.md)

* [ListVideos](docs/sdks/video/README.md#listvideos) - List Videos
* [GetVideoViews](docs/sdks/video/README.md#getvideoviews) - List Video Views
* [ListAudioTracks](docs/sdks/video/README.md#listaudiotracks) - List Audio Tracks
* [ListVideoRenditions](docs/sdks/video/README.md#listvideorenditions) - List Video Renditions
* [CreateTextTrack](docs/sdks/video/README.md#createtexttrack) - Create Text Track
* [ListVideoTextTracks](docs/sdks/video/README.md#listvideotexttracks) - List Text Tracks
* [UpdateTextTrack](docs/sdks/video/README.md#updatetexttrack) - Update Text Track

### [Webcasts](docs/sdks/webcasts/README.md)

* [CreateWebcast](docs/sdks/webcasts/README.md#createwebcast) - Create Webcast
* [ListWebcasts](docs/sdks/webcasts/README.md#listwebcasts) - List Webcasts
* [ListAttendeeLinks](docs/sdks/webcasts/README.md#listattendeelinks) - List Attendee Links
* [ListPlayers](docs/sdks/webcasts/README.md#listplayers) - List Players
* [GetWebcastById](docs/sdks/webcasts/README.md#getwebcastbyid) - Get Webcast
* [DeleteWebcast](docs/sdks/webcasts/README.md#deletewebcast) - Delete Webcast
* [UpdateWebcast](docs/sdks/webcasts/README.md#updatewebcast) - Update Webcast
* [CreateAttendeeLinks](docs/sdks/webcasts/README.md#createattendeelinks) - Create Attendee Links
* [UpdateAttendeeLinks](docs/sdks/webcasts/README.md#updateattendeelinks) - Update Attendee Links
* [~~ListWebcastAttendeeLinks~~](docs/sdks/webcasts/README.md#listwebcastattendeelinks) - List Attendee Links :warning: **Deprecated**
* [DeleteAttendeeLink](docs/sdks/webcasts/README.md#deleteattendeelink) - Delete Attendee Link

</details>
<!-- End Available Resources and Operations [operations] -->

<!-- Start Pagination [pagination] -->
## Pagination

Some of the endpoints in this SDK support pagination. To use pagination, you make your SDK calls as usual, but the
returned response object will have a `Next` method that can be called to pull down the next group of results. If the
return value of `Next` is `null`, then there are no more pages to be fetched.

Here's an example of one such pagination call:
```csharp
using Cvent.SDK;
using Cvent.SDK.Models.Components;
using Cvent.SDK.Models.Requests;

var sdk = new CventSDK(security: new Security() {
    OAuth2ClientCredentials = new SchemeOAuth2ClientCredentials() {
        ClientID = "<YOUR_CLIENT_ID_HERE>",
        ClientSecret = "<YOUR_CLIENT_SECRET_HERE>",
        TokenURL = "<YOUR_TOKEN_URL_HERE>",
        Scopes = "<YOUR_SCOPES_HERE>",
    },
});

GetAccountUserGroupsRequest req = new GetAccountUserGroupsRequest() {
    Token = "1a2b3c4d5e6f7g8h9i10j11k",
    Filter = "name eq 'My User Group'",
};

GetAccountUserGroupsResponse? res = await sdk.Users.GetAccountUserGroupsAsync(req);

while (res != null)
{
    // handle items

    res = await res.Next!();
}
```
<!-- End Pagination [pagination] -->

<!-- Start Retries [retries] -->
## Retries

Some of the endpoints in this SDK support retries. If you use the SDK without any configuration, it will fall back to the default retry strategy provided by the API. However, the default retry strategy can be overridden on a per-operation basis, or across the entire SDK.

To change the default retry strategy for a single API call, simply pass a `RetryConfig` to the call:
```csharp
using Cvent.SDK;
using Cvent.SDK.Models.Components;
using Cvent.SDK.Models.Requests;

var sdk = new CventSDK(security: new Security() {
    OAuth2ClientCredentials = new SchemeOAuth2ClientCredentials() {
        ClientID = "<YOUR_CLIENT_ID_HERE>",
        ClientSecret = "<YOUR_CLIENT_SECRET_HERE>",
        TokenURL = "<YOUR_TOKEN_URL_HERE>",
        Scopes = "<YOUR_SCOPES_HERE>",
    },
});

GetAccountUserGroupsRequest req = new GetAccountUserGroupsRequest() {
    Token = "1a2b3c4d5e6f7g8h9i10j11k",
    Filter = "name eq 'My User Group'",
};

GetAccountUserGroupsResponse? res = await sdk.Users.GetAccountUserGroupsAsync(
    retryConfig: new RetryConfig(
        strategy: RetryConfig.RetryStrategy.BACKOFF,
        backoff: new BackoffStrategy(
            initialIntervalMs: 1L,
            maxIntervalMs: 50L,
            maxElapsedTimeMs: 100L,
            exponent: 1.1
        ),
        retryConnectionErrors: false
    ),
    request: req
);

while (res != null)
{
    // handle items

    res = await res.Next!();
}
```

If you'd like to override the default retry strategy for all operations that support retries, you can use the `RetryConfig` optional parameter when intitializing the SDK:
```csharp
using Cvent.SDK;
using Cvent.SDK.Models.Components;
using Cvent.SDK.Models.Requests;

var sdk = new CventSDK(
    retryConfig: new RetryConfig(
        strategy: RetryConfig.RetryStrategy.BACKOFF,
        backoff: new BackoffStrategy(
            initialIntervalMs: 1L,
            maxIntervalMs: 50L,
            maxElapsedTimeMs: 100L,
            exponent: 1.1
        ),
        retryConnectionErrors: false
    ),
    security: new Security() {
        OAuth2ClientCredentials = new SchemeOAuth2ClientCredentials() {
            ClientID = "<YOUR_CLIENT_ID_HERE>",
            ClientSecret = "<YOUR_CLIENT_SECRET_HERE>",
            TokenURL = "<YOUR_TOKEN_URL_HERE>",
            Scopes = "<YOUR_SCOPES_HERE>",
        },
    }
);

GetAccountUserGroupsRequest req = new GetAccountUserGroupsRequest() {
    Token = "1a2b3c4d5e6f7g8h9i10j11k",
    Filter = "name eq 'My User Group'",
};

GetAccountUserGroupsResponse? res = await sdk.Users.GetAccountUserGroupsAsync(req);

while (res != null)
{
    // handle items

    res = await res.Next!();
}
```
<!-- End Retries [retries] -->

<!-- Start Error Handling [errors] -->
## Error Handling

[`CventSDKException`](./src/Cvent/SDK/Models/Errors/CventSDKException.cs) is the base exception class for all HTTP error responses. It has the following properties:

| Property      | Type                  | Description           |
|---------------|-----------------------|-----------------------|
| `Message`     | *string*              | Error message         |
| `Request`     | *HttpRequestMessage*  | HTTP request object   |
| `Response`    | *HttpResponseMessage* | HTTP response object  |

Some exceptions in this SDK include an additional `Payload` field, which will contain deserialized custom error data when present. Possible exceptions are listed in the [Error Classes](#error-classes) section.

### Example

```csharp
using Cvent.SDK;
using Cvent.SDK.Models.Components;
using Cvent.SDK.Models.Errors;
using Cvent.SDK.Models.Requests;

var sdk = new CventSDK(security: new Security() {
    OAuth2ClientCredentials = new SchemeOAuth2ClientCredentials() {
        ClientID = "<YOUR_CLIENT_ID_HERE>",
        ClientSecret = "<YOUR_CLIENT_SECRET_HERE>",
        TokenURL = "<YOUR_TOKEN_URL_HERE>",
        Scopes = "<YOUR_SCOPES_HERE>",
    },
});

try
{
    GetAccountUserGroupsRequest req = new GetAccountUserGroupsRequest() {
        Token = "1a2b3c4d5e6f7g8h9i10j11k",
        Filter = "name eq 'My User Group'",
    };

    GetAccountUserGroupsResponse? res = await sdk.Users.GetAccountUserGroupsAsync(req);

    while (res != null)
    {
        // handle items

        res = await res.Next!();
    }
}
catch (CventSDKException ex) // all SDK exceptions inherit from CventSDKException
{
    // ex.ToString() provides a detailed error message
    System.Console.WriteLine(ex);

    // Base exception fields
    HttpRequestMessage request = ex.Request;
    HttpResponseMessage response = ex.Response;
    var statusCode = (int)response.StatusCode;
    var responseBody = ex.Body;

    if (ex is Models.Errors.ErrorResponse12) // different exceptions may be thrown depending on the method
    {
        // Check error data fields
        Models.Errors.ErrorResponse12Payload payload = ex.Payload;
        long Code = payload.Code;
        string Message = payload.Message;
        // ...
    }

    // An underlying cause may be provided
    if (ex.InnerException != null)
    {
        Exception cause = ex.InnerException;
    }
}
catch (System.Net.Http.HttpRequestException ex)
{
    // Check ex.InnerException for Network connectivity errors
}
```

### Error Classes

**Primary exceptions:**
* [`CventSDKException`](./src/Cvent/SDK/Models/Errors/CventSDKException.cs): The base class for HTTP error responses.
  * [`ErrorResponse12`](./src/Cvent/SDK/Models/Errors/ErrorResponse12.cs): Represents an error response with additional details of cascading error messages. *

<details><summary>Less common exceptions (7)</summary>

* [`System.Net.Http.HttpRequestException`](https://learn.microsoft.com/en-us/dotnet/api/system.net.http.httprequestexception): Network connectivity error. For more details about the underlying cause, inspect the `ex.InnerException`.

* Inheriting from [`CventSDKException`](./src/Cvent/SDK/Models/Errors/CventSDKException.cs):
  * [`ErrorResponse`](./src/Cvent/SDK/Models/Errors/ErrorResponse.cs): Represents an error response with additional details of cascading error messages. Applicable to 18 of 538 methods.*
  * [`ErrorResponse18`](./src/Cvent/SDK/Models/Errors/ErrorResponse18.cs): The error response. Applicable to 11 of 538 methods.*
  * [`SegmentsErrorResponse`](./src/Cvent/SDK/Models/Errors/SegmentsErrorResponse.cs): Segments error response details. Status code `400`. Applicable to 2 of 538 methods.*
  * [`Oauth2TokenPostResponse0Exception`](./src/Cvent/SDK/Models/Errors/Oauth2TokenPostResponse0Exception.cs): A bad token response. Status code `400`. Applicable to 1 of 538 methods.*
  * [`EventRoleAssignmentNotificationFailureResponseException`](./src/Cvent/SDK/Models/Errors/EventRoleAssignmentNotificationFailureResponseException.cs): Standard error response for a notification failure while creating an event-role assignment. The top-level code and details[].code are the integer HTTP status code (503). Status code `503`. Applicable to 1 of 538 methods.*
  * [`ResponseValidationError`](./src/Cvent/SDK/Models/Errors/ResponseValidationError.cs): Thrown when the response data could not be deserialized into the expected type.
</details>

\* Refer to the [relevant documentation](#available-resources-and-operations) to determine whether an exception applies to a specific operation.
<!-- End Error Handling [errors] -->

<!-- Start Server Selection [server] -->
## Server Selection

### Select Server by Index

You can override the default server globally by passing a server index to the `serverIndex: int` optional parameter when initializing the SDK client instance. The selected server will then be used as the default on the operations that use it. This table lists the indexes associated with the available servers:

| #   | Server                                  | Description |
| --- | --------------------------------------- | ----------- |
| 0   | `https://api-platform.cvent.com/ea`     |             |
| 1   | `https://api-platform-eur.cvent.com/ea` |             |

#### Example

```csharp
using Cvent.SDK;
using Cvent.SDK.Models.Components;
using Cvent.SDK.Models.Requests;

var sdk = new CventSDK(
    serverIndex: 0,
    security: new Security() {
        OAuth2ClientCredentials = new SchemeOAuth2ClientCredentials() {
            ClientID = "<YOUR_CLIENT_ID_HERE>",
            ClientSecret = "<YOUR_CLIENT_SECRET_HERE>",
            TokenURL = "<YOUR_TOKEN_URL_HERE>",
            Scopes = "<YOUR_SCOPES_HERE>",
        },
    }
);

GetAccountUserGroupsRequest req = new GetAccountUserGroupsRequest() {
    Token = "1a2b3c4d5e6f7g8h9i10j11k",
    Filter = "name eq 'My User Group'",
};

GetAccountUserGroupsResponse? res = await sdk.Users.GetAccountUserGroupsAsync(req);

while (res != null)
{
    // handle items

    res = await res.Next!();
}
```

### Override Server URL Per-Client

The default server can also be overridden globally by passing a URL to the `serverUrl: string` optional parameter when initializing the SDK client instance. For example:
```csharp
using Cvent.SDK;
using Cvent.SDK.Models.Components;
using Cvent.SDK.Models.Requests;

var sdk = new CventSDK(
    serverUrl: "https://api-platform-eur.cvent.com/ea",
    security: new Security() {
        OAuth2ClientCredentials = new SchemeOAuth2ClientCredentials() {
            ClientID = "<YOUR_CLIENT_ID_HERE>",
            ClientSecret = "<YOUR_CLIENT_SECRET_HERE>",
            TokenURL = "<YOUR_TOKEN_URL_HERE>",
            Scopes = "<YOUR_SCOPES_HERE>",
        },
    }
);

GetAccountUserGroupsRequest req = new GetAccountUserGroupsRequest() {
    Token = "1a2b3c4d5e6f7g8h9i10j11k",
    Filter = "name eq 'My User Group'",
};

GetAccountUserGroupsResponse? res = await sdk.Users.GetAccountUserGroupsAsync(req);

while (res != null)
{
    // handle items

    res = await res.Next!();
}
```

### Override Server URL Per-Operation

The server URL can also be overridden on a per-operation basis, provided a server list was specified for the operation. For example:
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

CardTokenRequest req = new CardTokenRequest() {
    CreditCard = new CreditCardRequestJson() {
        AccountHolderName = "John Doe",
        ExpMonth = 11,
        ExpYear = 2026,
        Cvv = "123",
        AddressLine1 = "123 Main Street",
        AddressLine2 = "First Floor",
        AddressLine3 = "Apt 101",
        AddressCity = "McLean",
        AddressStateProvince = "VA",
        AddressPostalCode = "12345",
        AddressCountry = "USA",
        AddressCountryAlpha2 = "US",
        ContactPhone = "910-999-9999",
        Email = "jdoe@example.com",
        Number = "4111111111111111",
    },
};

var res = await sdk.CardTokens.CreateCardTokensAsync(
    request: req,
    serverUrl: "https://secure-ecommerce.api-platform.cvent.com/ea"
);

// handle response
```
<!-- End Server Selection [server] -->

<!-- Start Custom HTTP Client [http-client] -->
## Custom HTTP Client

The C# SDK makes API calls using an `ISpeakeasyHttpClient` that wraps the native
[HttpClient](https://docs.microsoft.com/en-us/dotnet/api/system.net.http.httpclient). This
client provides the ability to attach hooks around the request lifecycle that can be used to modify the request or handle
errors and response.

The `ISpeakeasyHttpClient` interface allows you to either use the default `SpeakeasyHttpClient` that comes with the SDK,
or provide your own custom implementation with customized configuration such as custom message handlers, timeouts,
connection pooling, and other HTTP client settings.

The following example shows how to create a custom HTTP client with request modification and error handling:

```csharp
using Cvent.SDK;
using Cvent.SDK.Utils;
using System.Net.Http;
using System.Threading;
using System.Threading.Tasks;

// Create a custom HTTP client
public class CustomHttpClient : ISpeakeasyHttpClient
{
    private readonly ISpeakeasyHttpClient _defaultClient;

    public CustomHttpClient()
    {
        _defaultClient = new SpeakeasyHttpClient();
    }

    public async Task<HttpResponseMessage> SendAsync(HttpRequestMessage request, CancellationToken? cancellationToken = null)
    {
        // Add custom header and timeout
        request.Headers.Add("x-custom-header", "custom value");
        request.Headers.Add("x-request-timeout", "30");
        
        try
        {
            var response = await _defaultClient.SendAsync(request, cancellationToken);
            // Log successful response
            Console.WriteLine($"Request successful: {response.StatusCode}");
            return response;
        }
        catch (Exception error)
        {
            // Log error
            Console.WriteLine($"Request failed: {error.Message}");
            throw;
        }
    }

    public void Dispose()
    {
        _httpClient?.Dispose();
        _defaultClient?.Dispose();
    }
}

// Use the custom HTTP client with the SDK
var customHttpClient = new CustomHttpClient();
var sdk = new CventSDK(client: customHttpClient);
```

<details>
<summary>You can also provide a completely custom HTTP client with your own configuration:</summary>

```csharp
using Cvent.SDK.Utils;
using System.Net.Http;
using System.Threading;
using System.Threading.Tasks;

// Custom HTTP client with custom configuration
public class AdvancedHttpClient : ISpeakeasyHttpClient
{
    private readonly HttpClient _httpClient;

    public AdvancedHttpClient()
    {
        var handler = new HttpClientHandler()
        {
            MaxConnectionsPerServer = 10,
            // ServerCertificateCustomValidationCallback = customCertValidation, // Custom SSL validation if needed
        };

        _httpClient = new HttpClient(handler)
        {
            Timeout = TimeSpan.FromSeconds(30)
        };
    }

    public async Task<HttpResponseMessage> SendAsync(HttpRequestMessage request, CancellationToken? cancellationToken = null)
    {
        return await _httpClient.SendAsync(request, cancellationToken ?? CancellationToken.None);
    }

    public void Dispose()
    {
        _httpClient?.Dispose();
    }
}

var sdk = CventSDK.Builder()
    .WithClient(new AdvancedHttpClient())
    .Build();
```
</details>

<details>
<summary>For simple debugging, you can enable request/response logging by implementing a custom client:</summary>

```csharp
public class LoggingHttpClient : ISpeakeasyHttpClient
{
    private readonly ISpeakeasyHttpClient _innerClient;

    public LoggingHttpClient(ISpeakeasyHttpClient innerClient = null)
    {
        _innerClient = innerClient ?? new SpeakeasyHttpClient();
    }

    public async Task<HttpResponseMessage> SendAsync(HttpRequestMessage request, CancellationToken? cancellationToken = null)
    {
        // Log request
        Console.WriteLine($"Sending {request.Method} request to {request.RequestUri}");
        
        var response = await _innerClient.SendAsync(request, cancellationToken);
        
        // Log response
        Console.WriteLine($"Received {response.StatusCode} response");
        
        return response;
    }

    public void Dispose() => _innerClient?.Dispose();
}

var sdk = new CventSDK(client: new LoggingHttpClient());
```
</details>

The SDK also provides built-in hook support through the `SDKConfiguration.Hooks` system, which automatically handles
`BeforeRequestAsync`, `AfterSuccessAsync`, and `AfterErrorAsync` hooks for advanced request lifecycle management.
<!-- End Custom HTTP Client [http-client] -->

<!-- Start License [license] -->
## License

This SDK is licensed under the MIT License. See [LICENSE.txt](LICENSE.txt) for the full license text and third party notices.

Use of this SDK is subject to [Cvent's Product Terms of Use](https://www.cvent.com/en/product-terms-of-use).
<!-- End License [license] -->

<style>
  :root {
    --badge-gray-bg: #f3f4f6;
    --badge-gray-border: #d1d5db;
    --badge-gray-text: #374151;
    --badge-blue-bg: #eff6ff;
    --badge-blue-border: #3b82f6;
    --badge-blue-text: #3b82f6;
  }
  @media (prefers-color-scheme: dark) {
    :root {
      --badge-gray-bg: #374151;
      --badge-gray-border: #4b5563;
      --badge-gray-text: #f3f4f6;
      --badge-blue-bg: #1e3a8a;
      --badge-blue-border: #3b82f6;
      --badge-blue-text: #93c5fd;
    }
  }
  h1 {
    border-bottom: none !important;
    margin-bottom: 4px;
    margin-top: 0;
    letter-spacing: 0.5px;
    font-weight: 600;
  }
  .badge-text {
    letter-spacing: 1px;
    font-weight: 300;
  }
  .badge-container {
    display: inline-flex;
    align-items: center;
    background: var(--badge-gray-bg);
    border: 1px solid var(--badge-gray-border);
    border-radius: 6px;
    overflow: hidden;
    font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Helvetica, Arial, sans-serif;
    font-size: 11px;
    text-decoration: none;
    vertical-align: middle;
  }
  .badge-container.blue {
    background: var(--badge-blue-bg);
    border-color: var(--badge-blue-border);
  }
  .badge-icon-section {
    padding: 4px 8px;
    border-right: 1px solid var(--badge-gray-border);
    display: flex;
    align-items: center;
  }
  .badge-text-section {
    padding: 4px 10px;
    color: var(--badge-gray-text);
    font-weight: 400;
  }
  .badge-container.blue .badge-text-section {
    color: var(--badge-blue-text);
  }
  .badge-link {
    text-decoration: none;
    margin-left: 8px;
    display: inline-flex;
    vertical-align: middle;
  }
  .badge-link:hover {
    text-decoration: none;
  }
  .badge-link:first-child {
    margin-left: 0;
  }
  .badge-icon-section svg {
    color: var(--badge-gray-text);
  }
  .badge-container.blue .badge-icon-section svg {
    color: var(--badge-blue-text);
  }
</style>
<!-- Placeholder for Future Speakeasy SDK Sections -->
