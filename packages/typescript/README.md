# @cvent/sdk

Developer-friendly & type-safe Typescript SDK specifically catered to leverage *@cvent/sdk* API.

<!-- Start Summary [summary] -->
## Summary

Cvent REST APIs: Official Cvent SDK providing typed access to Cvent REST APIs for event management, contacts, attendees, and more using OAuth2 authentication.
For documentation, see the README and USAGE. To get credentials, visit https://developers.cvent.com/docs/rest-api/overview.


For more information about the API: [Cvent Developer Documentation](https://developers.cvent.com/docs)
<!-- End Summary [summary] -->

<!-- Start Table of Contents [toc] -->
## Table of Contents
<!-- $toc-max-depth=2 -->
* [@cvent/sdk](#cventsdk)
  * [SDK Installation](#sdk-installation)
  * [Requirements](#requirements)
  * [SDK Example Usage](#sdk-example-usage)
  * [Authentication](#authentication)
  * [Available Resources and Operations](#available-resources-and-operations)
  * [Standalone functions](#standalone-functions)
  * [Pagination](#pagination)
  * [File uploads](#file-uploads)
  * [Retries](#retries)
  * [Error Handling](#error-handling)
  * [Server Selection](#server-selection)
  * [Custom HTTP Client](#custom-http-client)
  * [Debugging](#debugging)
  * [License](#license)

<!-- End Table of Contents [toc] -->

<!-- Start SDK Installation [installation] -->
## SDK Installation

The SDK can be installed with either [npm](https://www.npmjs.com/), [pnpm](https://pnpm.io/), [bun](https://bun.sh/) or [yarn](https://classic.yarnpkg.com/en/) package managers.

### NPM

```bash
npm add @cvent/sdk
```

### PNPM

```bash
pnpm add @cvent/sdk
```

### Bun

```bash
bun add @cvent/sdk
```

### Yarn

```bash
yarn add @cvent/sdk
```

> [!NOTE]
> This package is published with CommonJS and ES Modules (ESM) support.
<!-- End SDK Installation [installation] -->

<!-- Start Requirements [requirements] -->
## Requirements

For supported JavaScript runtimes, please consult [RUNTIMES.md](RUNTIMES.md).
<!-- End Requirements [requirements] -->

<!-- Start SDK Example Usage [usage] -->
## SDK Example Usage

### Example

```typescript
import { CventSDK } from "@cvent/sdk";

const cventSDK = new CventSDK({
  security: {
    oAuth2ClientCredentials: {
      clientID: process.env["CVENTSDK_CLIENT_ID"] ?? "",
      clientSecret: process.env["CVENTSDK_CLIENT_SECRET"] ?? "",
      tokenURL: process.env["CVENTSDK_TOKEN_URL"] ?? "",
      scopes: process.env["CVENTSDK_SCOPES"] ?? "",
    },
  },
});

async function run() {
  const result = await cventSDK.users.getAccountUserGroups({
    token: "1a2b3c4d5e6f7g8h9i10j11k",
    filter: "name eq 'My User Group'",
  });

  for await (const page of result) {
    console.log(page);
  }
}

run();

```
<!-- End SDK Example Usage [usage] -->

<!-- Start Authentication [security] -->
## Authentication

### Per-Client Security Schemes

This SDK supports the following security schemes globally:

| Name                      | Type   | Scheme       | Environment Variable                  |
| ------------------------- | ------ | ------------ | ------------------------------------- |
| `oAuth2ClientCredentials` | oauth2 | OAuth2 token | `CVENTSDK_O_AUTH2_CLIENT_CREDENTIALS` |
| `oAuth2AuthorizationCode` | oauth2 | OAuth2 token | `CVENTSDK_O_AUTH2_AUTHORIZATION_CODE` |

You can set the security parameters through the `security` optional parameter when initializing the SDK client instance. The selected scheme will be used by default to authenticate with the API for all operations that support it. For example:
```typescript
import { CventSDK } from "@cvent/sdk";

const cventSDK = new CventSDK({
  security: {
    oAuth2ClientCredentials: {
      clientID: process.env["CVENTSDK_CLIENT_ID"] ?? "",
      clientSecret: process.env["CVENTSDK_CLIENT_SECRET"] ?? "",
      tokenURL: process.env["CVENTSDK_TOKEN_URL"] ?? "",
      scopes: process.env["CVENTSDK_SCOPES"] ?? "",
    },
  },
});

async function run() {
  const result = await cventSDK.users.getAccountUserGroups({
    token: "1a2b3c4d5e6f7g8h9i10j11k",
    filter: "name eq 'My User Group'",
  });

  for await (const page of result) {
    console.log(page);
  }
}

run();

```

### Per-Operation Security Schemes

Some operations in this SDK require the security scheme to be specified at the request level. For example:
```typescript
import { CventSDK } from "@cvent/sdk";

const cventSDK = new CventSDK();

async function run() {
  const result = await cventSDK.authentication.oauth2Token({
    username: "",
    password: "",
  }, {
    grantType: "client_credentials",
    clientId: "djc98u3jiedmi283eu928",
    scope: "event/events:read event/attendees:read",
    redirectUri: "https://example.com/redirect",
    refreshToken: "dn43ud8uj32nk2je",
    code: "AUTHORIZATION_CODE",
  });

  console.log(result);
}

run();

```
<!-- End Authentication [security] -->

<!-- Start Available Resources and Operations [operations] -->
## Available Resources and Operations

<details open>
<summary>Available methods</summary>

### [Appointments](docs/sdks/appointments/README.md)

* [listAppointmentAttendees](docs/sdks/appointments/README.md#listappointmentattendees) - List Appt Attendees
* [getAppointmentAttendeeById](docs/sdks/appointments/README.md#getappointmentattendeebyid) - Get Appt Attendee
* [listAvailability](docs/sdks/appointments/README.md#listavailability) - List Availability
* [getAvailabilityById](docs/sdks/appointments/README.md#getavailabilitybyid) - Get Availability
* [listAppointmentEvents](docs/sdks/appointments/README.md#listappointmentevents) - List Appt Events
* [getAppointmentEventById](docs/sdks/appointments/README.md#getappointmenteventbyid) - Get Appt Event
* [listAvailableTimes](docs/sdks/appointments/README.md#listavailabletimes) - List Available Times
* [listAppointmentTypes](docs/sdks/appointments/README.md#listappointmenttypes) - List Appointment Types
* [createAppointment](docs/sdks/appointments/README.md#createappointment) - Create Appointment
* [updateAppointment](docs/sdks/appointments/README.md#updateappointment) - Update Appointments
* [cancelAppointment](docs/sdks/appointments/README.md#cancelappointment) - Cancel Appointment
* [listLocations](docs/sdks/appointments/README.md#listlocations) - List Locations
* [listMeetingInterests](docs/sdks/appointments/README.md#listmeetinginterests) - List Interests
* [getMeetingInterestById](docs/sdks/appointments/README.md#getmeetinginterestbyid) - Get Interest
* [listAppointments](docs/sdks/appointments/README.md#listappointments) - List Appointments
* [getAppointmentById](docs/sdks/appointments/README.md#getappointmentbyid) - Get Appointment

### [AttendeeActivities](docs/sdks/attendeeactivities/README.md)

* [listAttendeeActivities](docs/sdks/attendeeactivities/README.md#listattendeeactivities) - List Activities
* [createAttendeeActivity](docs/sdks/attendeeactivities/README.md#createattendeeactivity) - Add External Activity
* [listExternalAttendeeActivitiesMetadata](docs/sdks/attendeeactivities/README.md#listexternalattendeeactivitiesmetadata) - List Ext. Activities Metadata
* [createExternalAttendeeActivityMetadata](docs/sdks/attendeeactivities/README.md#createexternalattendeeactivitymetadata) - Add Ext. Activities Metadata
* [deleteExternalAttendeeActivityMetadata](docs/sdks/attendeeactivities/README.md#deleteexternalattendeeactivitymetadata) - Delete Ext Activities Metadata
* [updateExternalAttendeeActivityMetadata](docs/sdks/attendeeactivities/README.md#updateexternalattendeeactivitymetadata) - Update Ext Activities Metadata

### [AttendeeInsights](docs/sdks/attendeeinsights/README.md)

* [listAttendeeInsights](docs/sdks/attendeeinsights/README.md#listattendeeinsights) - List Engagement Scores
* [getAttendeeInsightsById](docs/sdks/attendeeinsights/README.md#getattendeeinsightsbyid) - Get Engagement Score
* [getScores](docs/sdks/attendeeinsights/README.md#getscores) - Get Scores
* [getStats](docs/sdks/attendeeinsights/README.md#getstats) - Get Stats

### [AttendeeMessages](docs/sdks/attendeemessages/README.md)

* [getAttendeeMessagesMembers](docs/sdks/attendeemessages/README.md#getattendeemessagesmembers) - Get Messaging Members

### [Attendees](docs/sdks/attendees/README.md)

* [listDurations](docs/sdks/attendees/README.md#listdurations) - List Attendance Duration
* [createAttendee](docs/sdks/attendees/README.md#createattendee) - Add Attendees
* [listAttendees](docs/sdks/attendees/README.md#listattendees) - List Attendees
* [listAttendeesPostFilter](docs/sdks/attendees/README.md#listattendeespostfilter) - List Attendees
* [getAttendeeById](docs/sdks/attendees/README.md#getattendeebyid) - Get Attendee
* [updateAttendee](docs/sdks/attendees/README.md#updateattendee) - Update Attendee
* [updateAttendeeSubscriptionStatus](docs/sdks/attendees/README.md#updateattendeesubscriptionstatus) - Update Email Subscription
* [updateInternalInfoAnswers](docs/sdks/attendees/README.md#updateinternalinfoanswers) - Update Internal Information
* [listOptionalItems](docs/sdks/attendees/README.md#listoptionalitems) - List Attendee Optional Items
* [postBadge](docs/sdks/attendees/README.md#postbadge) - Create Badge
* [getBadge](docs/sdks/attendees/README.md#getbadge) - List Badges
* [getBadgesPostFilters](docs/sdks/attendees/README.md#getbadgespostfilters) - List Badges
* [updateBadge](docs/sdks/attendees/README.md#updatebadge) - Update Badge

### [AudienceSegments](docs/sdks/audiencesegments/README.md)

* [listAttendeeAudienceSegments](docs/sdks/audiencesegments/README.md#listattendeeaudiencesegments) - List Associated Segments
* [disassociateAttendeeFromAudienceSegments](docs/sdks/audiencesegments/README.md#disassociateattendeefromaudiencesegments) - Delete Attendee Associations
* [listAssociatedAudienceSegments](docs/sdks/audiencesegments/README.md#listassociatedaudiencesegments) - List Associated Segments
* [createAudienceSegment](docs/sdks/audiencesegments/README.md#createaudiencesegment) - Create Audience Segment
* [listAudienceSegments](docs/sdks/audiencesegments/README.md#listaudiencesegments) - List Audience Segments
* [listAudienceSegmentsPostFilter](docs/sdks/audiencesegments/README.md#listaudiencesegmentspostfilter) - List Audience Segments
* [getAudienceSegmentById](docs/sdks/audiencesegments/README.md#getaudiencesegmentbyid) - Get Audience Segment
* [updateAudienceSegment](docs/sdks/audiencesegments/README.md#updateaudiencesegment) - Update Audience Segment
* [deleteAudienceSegment](docs/sdks/audiencesegments/README.md#deleteaudiencesegment) - Delete Audience Segment
* [listSegmentAssociatedAttendees](docs/sdks/audiencesegments/README.md#listsegmentassociatedattendees) - List Associated Attendees
* [associateAttendeeToSegment](docs/sdks/audiencesegments/README.md#associateattendeetosegment) - Associate Attendee to Segment
* [disassociateAttendeeFromAudienceSegment](docs/sdks/audiencesegments/README.md#disassociateattendeefromaudiencesegment) - Disassociate Attendee

### [Authentication](docs/sdks/authentication/README.md)

* [oauth2Authorize](docs/sdks/authentication/README.md#oauth2authorize) - Get Authorization Code
* [oauth2Token](docs/sdks/authentication/README.md#oauth2token) - Get Token
* [validateToken](docs/sdks/authentication/README.md#validatetoken) - Validate Token

### [BadgePrintJob](docs/sdks/badgeprintjob/README.md)

* [createBadgePrintJob](docs/sdks/badgeprintjob/README.md#createbadgeprintjob) - Create Badge Print Job
* [getEventBadgePrintJobs](docs/sdks/badgeprintjob/README.md#geteventbadgeprintjobs) - List Badge Print Jobs
* [getBadgePrintJob](docs/sdks/badgeprintjob/README.md#getbadgeprintjob) - Get Badge Print Job

### [BadgePrinterPools](docs/sdks/badgeprinterpools/README.md)

* [getBadgePrinterPools](docs/sdks/badgeprinterpools/README.md#getbadgeprinterpools) - List Badge Printer Pools
* [getBadgePrinterPool](docs/sdks/badgeprinterpools/README.md#getbadgeprinterpool) - Get Badge Printer Pool

### [BudgetCards](docs/sdks/budgetcards/README.md)

* [getCards](docs/sdks/budgetcards/README.md#getcards) - List Cards
* [getCardTransactions](docs/sdks/budgetcards/README.md#getcardtransactions) - List Card Transactions
* [createCardTransaction](docs/sdks/budgetcards/README.md#createcardtransaction) - Create Card Transaction
* [deleteCardTransaction](docs/sdks/budgetcards/README.md#deletecardtransaction) - Delete Card Transaction
* [updateCardTransaction](docs/sdks/budgetcards/README.md#updatecardtransaction) - Update Card Transaction

### [BudgetPayments](docs/sdks/budgetpayments/README.md)

* [createPayment](docs/sdks/budgetpayments/README.md#createpayment) - Create Budget Payment
* [updatePayment](docs/sdks/budgetpayments/README.md#updatepayment) - Update Budget Payment
* [deletePayment](docs/sdks/budgetpayments/README.md#deletepayment) - Delete Budget Payment
* [getPayments](docs/sdks/budgetpayments/README.md#getpayments) - List Budget Payments
* [attachInvoiceToPayment](docs/sdks/budgetpayments/README.md#attachinvoicetopayment) - Assign Invoice To Payment

### [Budgets](docs/sdks/budgets/README.md)

* [getAccountBudgetItems](docs/sdks/budgets/README.md#getaccountbudgetitems) - List Budget Items
* [getAccountVendors](docs/sdks/budgets/README.md#getaccountvendors) - List Account Vendors
* [getCurrencyConversionRate](docs/sdks/budgets/README.md#getcurrencyconversionrate) - List Currency Conversion Rates
* [createCurrencyConversionRate](docs/sdks/budgets/README.md#createcurrencyconversionrate) - Create Conversion Rate
* [updateCurrencyConversionRate](docs/sdks/budgets/README.md#updatecurrencyconversionrate) - Update Conversion Rate
* [deleteCurrencyConversionRate](docs/sdks/budgets/README.md#deletecurrencyconversionrate) - Delete Conversion Rate
* [getBudgetItems](docs/sdks/budgets/README.md#getbudgetitems) - List Event Budget Items
* [createBudgetItem](docs/sdks/budgets/README.md#createbudgetitem) - Create Budget Item
* [getBudgetAllocations](docs/sdks/budgets/README.md#getbudgetallocations) - List Budget Allocations
* [updateBudgetItem](docs/sdks/budgets/README.md#updatebudgetitem) - Update Budget Item
* [updateBudgetAllocations](docs/sdks/budgets/README.md#updatebudgetallocations) - Update Budget Allocations
* [deleteBudgetAllocations](docs/sdks/budgets/README.md#deletebudgetallocations) - Delete Budget Allocations
* [answerBudgetCustomField](docs/sdks/budgets/README.md#answerbudgetcustomfield) - Update Custom Field Answers
* [getEventBudgetTotals](docs/sdks/budgets/README.md#geteventbudgettotals) - List Budget Totals

### [Bulk](docs/sdks/bulk/README.md)

* [createBulkJob](docs/sdks/bulk/README.md#createbulkjob) - Create Bulk Job
* [getBulkJobById](docs/sdks/bulk/README.md#getbulkjobbyid) - Get Bulk Job
* [cancelBulkJob](docs/sdks/bulk/README.md#cancelbulkjob) - Cancel Bulk Job
* [uploadBulkJobData](docs/sdks/bulk/README.md#uploadbulkjobdata) - Upload Bulk Job Data
* [listBulkJobResult](docs/sdks/bulk/README.md#listbulkjobresult) - List Bulk Job Result
* [runBulkJob](docs/sdks/bulk/README.md#runbulkjob) - Run Bulk Job

### [Campaigns](docs/sdks/campaigns/README.md)

* [getCampaigns](docs/sdks/campaigns/README.md#getcampaigns) - List eMarketing Campaigns
* [getEmailTemplates](docs/sdks/campaigns/README.md#getemailtemplates) - List Email Templates
* [sendEMarketingEmails](docs/sdks/campaigns/README.md#sendemarketingemails) - Send Email To Recipients
* [getEmarketingEmailStatus](docs/sdks/campaigns/README.md#getemarketingemailstatus) - List Emarketing Email Status

### [CardTokens](docs/sdks/cardtokens/README.md)

* [createCardTokens](docs/sdks/cardtokens/README.md#createcardtokens) - Create a Credit Card Token

### [Compliance](docs/sdks/compliance/README.md)

* [getConfiguration](docs/sdks/compliance/README.md#getconfiguration) - Get Communication Config
* [updateConfiguration](docs/sdks/compliance/README.md#updateconfiguration) - Update Communication Config
* [getCommunicationLogMessages](docs/sdks/compliance/README.md#getcommunicationlogmessages) - List Communication Messages
* [filterCommunicationLogMessages](docs/sdks/compliance/README.md#filtercommunicationlogmessages) - List Communication Messages

### [Contacts](docs/sdks/contacts/README.md)

* [createContactGroup](docs/sdks/contacts/README.md#createcontactgroup) - Create Contact Group
* [listContactGroups](docs/sdks/contacts/README.md#listcontactgroups) - List Contact Groups
* [getContactGroupById](docs/sdks/contacts/README.md#getcontactgroupbyid) - Get Contact Group
* [updateContactGroup](docs/sdks/contacts/README.md#updatecontactgroup) - Update Contact Group
* [deleteContactGroup](docs/sdks/contacts/README.md#deletecontactgroup) - Delete Contact Group
* [getContactIdsByContactGroup](docs/sdks/contacts/README.md#getcontactidsbycontactgroup) - Get Ids in Contact Group
* [addContactToContactGroup](docs/sdks/contacts/README.md#addcontacttocontactgroup) - Add Contact To Group
* [removeContactFromContactGroup](docs/sdks/contacts/README.md#removecontactfromcontactgroup) - Remove Contact From Group
* [listContactTypes](docs/sdks/contacts/README.md#listcontacttypes) - List Contact Types
* [listContacts](docs/sdks/contacts/README.md#listcontacts) - List Contacts
* [updateContacts](docs/sdks/contacts/README.md#updatecontacts) - Update Contacts
* [patchContacts](docs/sdks/contacts/README.md#patchcontacts) - Patch Contacts
* [createContacts](docs/sdks/contacts/README.md#createcontacts) - Create Contacts
* [listContactsPostFilters](docs/sdks/contacts/README.md#listcontactspostfilters) - List Contacts
* [getContactObfuscationStatusById](docs/sdks/contacts/README.md#getcontactobfuscationstatusbyid) - Get Obfuscation Status
* [getChangeHistoryForASpecificContact](docs/sdks/contacts/README.md#getchangehistoryforaspecificcontact) - Get Contact Change History
* [getContactById](docs/sdks/contacts/README.md#getcontactbyid) - Get Contact
* [updateContactById](docs/sdks/contacts/README.md#updatecontactbyid) - Update Contact
* [patchContactById](docs/sdks/contacts/README.md#patchcontactbyid) - Patch Contact
* [deleteContactById](docs/sdks/contacts/README.md#deletecontactbyid) - Delete Contact
* [updateContactCustomFieldAnswers](docs/sdks/contacts/README.md#updatecontactcustomfieldanswers) - Update Custom Field Answers
* [mergeContacts](docs/sdks/contacts/README.md#mergecontacts) - Merge Contacts
* [obfuscateContactById](docs/sdks/contacts/README.md#obfuscatecontactbyid) - Obfuscate a Contact
* [deleteContactProfileImage](docs/sdks/contacts/README.md#deletecontactprofileimage) - Delete Contact Profile Picture
* [assignContactProfileImage](docs/sdks/contacts/README.md#assigncontactprofileimage) - Assign Contact Profile Picture
* [getContactRelationshipsById](docs/sdks/contacts/README.md#getcontactrelationshipsbyid) - Get Related Contact Ids
* [createContactRelationship](docs/sdks/contacts/README.md#createcontactrelationship) - Add Contact Relationship
* [deleteContactRelationship](docs/sdks/contacts/README.md#deletecontactrelationship) - Delete Contact Relationship

### [CustomFields](docs/sdks/customfields/README.md)

* [listCustomFields](docs/sdks/customfields/README.md#listcustomfields) - List Custom Fields
* [createCustomField](docs/sdks/customfields/README.md#createcustomfield) - Create Custom Field
* [updateCustomField](docs/sdks/customfields/README.md#updatecustomfield) - Update Custom Field
* [getCustomField](docs/sdks/customfields/README.md#getcustomfield) - Get Custom Field
* [updateCustomFieldAdvancedLogic](docs/sdks/customfields/README.md#updatecustomfieldadvancedlogic) - Update Advanced Logic
* [createCustomFieldTranslation](docs/sdks/customfields/README.md#createcustomfieldtranslation) - Create Custom Fld. Translation
* [updateCustomFieldTranslation](docs/sdks/customfields/README.md#updatecustomfieldtranslation) - Update Custom Fld. Translation

### [Discounts](docs/sdks/discounts/README.md)

* [listEventDiscounts](docs/sdks/discounts/README.md#listeventdiscounts) - List Event Discounts
* [createEventDiscount](docs/sdks/discounts/README.md#createeventdiscount) - Create Event Discount
* [listDiscountedAgendaItems](docs/sdks/discounts/README.md#listdiscountedagendaitems) - List Discounted Agenda Items
* [updateEventDiscount](docs/sdks/discounts/README.md#updateeventdiscount) - Update Event Discount
* [linkAgendaItemToDiscount](docs/sdks/discounts/README.md#linkagendaitemtodiscount) - Link Agenda Item to Discount
* [unlinkAgendaItemFromDiscount](docs/sdks/discounts/README.md#unlinkagendaitemfromdiscount) - Unlink Agenda Item Discount

### [Emails](docs/sdks/emails/README.md)

* [getBounceDetails](docs/sdks/emails/README.md#getbouncedetails) - List Email Bounces
* [getEmailsHistory](docs/sdks/emails/README.md#getemailshistory) - Get Emails History Data
* [~~getEmailStatus~~](docs/sdks/emails/README.md#getemailstatus) - List Email Status :warning: **Deprecated**

### [EventCredits](docs/sdks/eventcredits/README.md)

* [getAttendeeCredits](docs/sdks/eventcredits/README.md#getattendeecredits) - List Attendee Event Credits

### [EventFeatures](docs/sdks/eventfeatures/README.md)

* [getEventFeatures](docs/sdks/eventfeatures/README.md#geteventfeatures) - List Event Features
* [updateEventFeatures](docs/sdks/eventfeatures/README.md#updateeventfeatures) - Update Event Feature
* [launchEventFeatures](docs/sdks/eventfeatures/README.md#launcheventfeatures) - Launch Event Feature
* [listEventWeblinks](docs/sdks/eventfeatures/README.md#listeventweblinks) - List Event Weblinks

### [EventRole](docs/sdks/eventrole/README.md)

* [listEventRoleAssignment](docs/sdks/eventrole/README.md#listeventroleassignment) - List Event Role Assignments
* [createEventRoleAssignment](docs/sdks/eventrole/README.md#createeventroleassignment) - Assign Event Role
* [deleteEventRoleAssignment](docs/sdks/eventrole/README.md#deleteeventroleassignment) - Unassign Event Role

### [EventTravel](docs/sdks/eventtravel/README.md)

* [getAirActualDetail](docs/sdks/eventtravel/README.md#getairactualdetail) - Get Air Actual
* [getAirRequests](docs/sdks/eventtravel/README.md#getairrequests) - Get Air Requests
* [getAlternateTravelAnswers](docs/sdks/eventtravel/README.md#getalternatetravelanswers) - Get Alternate Travel Answers
* [getHotelRequests](docs/sdks/eventtravel/README.md#gethotelrequests) - Get Hotel Requests
* [getHousingReservationRequests](docs/sdks/eventtravel/README.md#gethousingreservationrequests) - Get Housing Requests

### [Events](docs/sdks/events/README.md)

* [listAdmissionItems](docs/sdks/events/README.md#listadmissionitems) - List Admission Items
* [listAdmissionItemsPostFilters](docs/sdks/events/README.md#listadmissionitemspostfilters) - List Admission Items
* [getEventQuestions](docs/sdks/events/README.md#geteventquestions) - List Event Questions
* [getChoicesForQuestion](docs/sdks/events/README.md#getchoicesforquestion) - Get Question Choices
* [getEvents](docs/sdks/events/README.md#getevents) - List Events
* [createEventAsync](docs/sdks/events/README.md#createeventasync) - Create Event Async
* [getEventAsyncStatus](docs/sdks/events/README.md#geteventasyncstatus) - Get Event Async Status
* [getEventCopyStatus](docs/sdks/events/README.md#geteventcopystatus) - Get Event Copy Status
* [sendEventEmails](docs/sdks/events/README.md#sendeventemails) - Send Email To Attendees
* [getEventEmailStatus](docs/sdks/events/README.md#geteventemailstatus) - List Event Email Status
* [getEventsPostFilters](docs/sdks/events/README.md#geteventspostfilters) - List Events
* [getEventById](docs/sdks/events/README.md#geteventbyid) - Get Event
* [updateEvent](docs/sdks/events/README.md#updateevent) - Update Event
* [eventCheckIn](docs/sdks/events/README.md#eventcheckin) - Event Check-In
* [deleteEventCheckIn](docs/sdks/events/README.md#deleteeventcheckin) - Remove Check-In
* [copyEvent](docs/sdks/events/README.md#copyevent) - Copy Event
* [answerEventCustomField](docs/sdks/events/README.md#answereventcustomfield) - Event Custom Field Answers
* [listDonationItems](docs/sdks/events/README.md#listdonationitems) - List Donation Items
* [listDonationItemsPostFilter](docs/sdks/events/README.md#listdonationitemspostfilter) - List Donation Items
* [listEventEmails](docs/sdks/events/README.md#listeventemails) - List Event Emails
* [listFeeItems](docs/sdks/events/README.md#listfeeitems) - List Fee Items
* [getInvitationList](docs/sdks/events/README.md#getinvitationlist) - List Invitation Lists
* [listMembershipItems](docs/sdks/events/README.md#listmembershipitems) - List Membership Items
* [listMembershipItemsPostFilter](docs/sdks/events/README.md#listmembershipitemspostfilter) - List Membership Items
* [getOrders](docs/sdks/events/README.md#getorders) - List Orders
* [getOrderItems](docs/sdks/events/README.md#getorderitems) - List Order Items
* [associateDiscountCodeToOrderItem](docs/sdks/events/README.md#associatediscountcodetoorderitem) - Assign Discount to Order Item
* [getEventPlanningDocuments](docs/sdks/events/README.md#geteventplanningdocuments) - List Event Planning Documents
* [listQuantityItems](docs/sdks/events/README.md#listquantityitems) - List Quantity Items
* [listQuantityItemsPostFilter](docs/sdks/events/README.md#listquantityitemspostfilter) - List Quantity Items
* [listRegistrationPaths](docs/sdks/events/README.md#listregistrationpaths) - List Registration Paths
* [listRegistrationTypes](docs/sdks/events/README.md#listregistrationtypes) - List Registration Types
* [updateRegistrationType](docs/sdks/events/README.md#updateregistrationtype) - Update Event Registration Type
* [listTaxes](docs/sdks/events/README.md#listtaxes) - List Taxes
* [getTransactions](docs/sdks/events/README.md#gettransactions) - List Transactions
* [postTransactions](docs/sdks/events/README.md#posttransactions) - Create Transaction
* [getTransactionItems](docs/sdks/events/README.md#gettransactionitems) - List Transaction Items
* [listEventUserGroups](docs/sdks/events/README.md#listeventusergroups) - List Event User Groups
* [associateEventUserGroup](docs/sdks/events/README.md#associateeventusergroup) - Associate User Group to Event
* [disassociateEventUserGroup](docs/sdks/events/README.md#disassociateeventusergroup) - Disassociate Group from Event
* [listEventVouchers](docs/sdks/events/README.md#listeventvouchers) - List Event Vouchers
* [listEventVouchersPostFilter](docs/sdks/events/README.md#listeventvoucherspostfilter) - List Event Vouchers (Filter)
* [listEventVoucherAttendees](docs/sdks/events/README.md#listeventvoucherattendees) - List Voucher Attendees
* [updateQuantityItemRegistrationForAttendee](docs/sdks/events/README.md#updatequantityitemregistrationforattendee) - Update Quantity Item
* [listSessionsAttendance](docs/sdks/events/README.md#listsessionsattendance) - Session Attendance
* [listSessionsEnrollment](docs/sdks/events/README.md#listsessionsenrollment) - List Session Registrants
* [listSessionsEnrollmentPostFilter](docs/sdks/events/README.md#listsessionsenrollmentpostfilter) - List Session Registrants
* [deleteSessionAttendance](docs/sdks/events/README.md#deletesessionattendance) - Del Session Check-in
* [sessionCheckIn](docs/sdks/events/README.md#sessioncheckin) - Session Check-In
* [updateSessionCheckIn](docs/sdks/events/README.md#updatesessioncheckin) - Update Session Check-In
* [createSessionEnrollment](docs/sdks/events/README.md#createsessionenrollment) - Create Session Registration
* [deleteSessionEnrollment](docs/sdks/events/README.md#deletesessionenrollment) - Delete Session Registration

### [EventsPlusHub](docs/sdks/eventsplushub/README.md)

* [listHubs](docs/sdks/eventsplushub/README.md#listhubs) - List Events+ Hubs
* [getHubMembers](docs/sdks/eventsplushub/README.md#gethubmembers) - Get Events+ Hub Members

### [Exhibitor](docs/sdks/exhibitor/README.md)

* [getExhibitorCategories](docs/sdks/exhibitor/README.md#getexhibitorcategories) - List Exhibitor Categories
* [createExhibitorCategory](docs/sdks/exhibitor/README.md#createexhibitorcategory) - Create Exhibitor Category
* [updateExhibitorCategory](docs/sdks/exhibitor/README.md#updateexhibitorcategory) - Update Exhibitor Category
* [deleteExhibitorCategory](docs/sdks/exhibitor/README.md#deleteexhibitorcategory) - Delete Exhibitor Category
* [updateExhibitorCategoryBanner](docs/sdks/exhibitor/README.md#updateexhibitorcategorybanner) - Assign Banner to Category
* [deleteExhibitorCategoryImage](docs/sdks/exhibitor/README.md#deleteexhibitorcategoryimage) - Delete Banner from Category
* [listExhibitors](docs/sdks/exhibitor/README.md#listexhibitors) - List Category's Exhibitors
* [addExhibitorToExhibitorCategory](docs/sdks/exhibitor/README.md#addexhibitortoexhibitorcategory) - Assign Exhibitor to Category
* [removeExhibitorFromExhibitorCategory](docs/sdks/exhibitor/README.md#removeexhibitorfromexhibitorcategory) - Delete Exhibitor from Category
* [getExhibitorQuestions](docs/sdks/exhibitor/README.md#getexhibitorquestions) - List Exhibitor Questions
* [getExhibitors](docs/sdks/exhibitor/README.md#getexhibitors) - List Exhibitors
* [createExhibitor](docs/sdks/exhibitor/README.md#createexhibitor) - Create Exhibitor
* [getExhibitor](docs/sdks/exhibitor/README.md#getexhibitor) - Get Exhibitor
* [updateExhibitor](docs/sdks/exhibitor/README.md#updateexhibitor) - Update Exhibitor
* [deleteExhibitor](docs/sdks/exhibitor/README.md#deleteexhibitor) - Delete Exhibitor
* [updateExhibitorBanner](docs/sdks/exhibitor/README.md#updateexhibitorbanner) - Assign Exhibitor Banner Image
* [deleteExhibitorBanner](docs/sdks/exhibitor/README.md#deleteexhibitorbanner) - Delete Exhibitor Banner Image
* [getExhibitorAnswers](docs/sdks/exhibitor/README.md#getexhibitoranswers) - List Exhibitor Answers
* [updateExhibitorAnswers](docs/sdks/exhibitor/README.md#updateexhibitoranswers) - Update Exhibitor Answers
* [listExhibitorCategories](docs/sdks/exhibitor/README.md#listexhibitorcategories) - List Exhibitor's Categories
* [updateExhibitorLogo](docs/sdks/exhibitor/README.md#updateexhibitorlogo) - Assign Exhibitor Logo Image
* [deleteExhibitorLogo](docs/sdks/exhibitor/README.md#deleteexhibitorlogo) - Delete Exhibitor Logo Image
* [getLeadQualificationQuestions](docs/sdks/exhibitor/README.md#getleadqualificationquestions) - List Qualification Questions
* [postRegistrationPack](docs/sdks/exhibitor/README.md#postregistrationpack) - Create Registration Pack
* [getExhibitorRegistrationPacks](docs/sdks/exhibitor/README.md#getexhibitorregistrationpacks) - List Registration Packs
* [getRegistrationPack](docs/sdks/exhibitor/README.md#getregistrationpack) - Get Registration Pack
* [updateRegistrationPack](docs/sdks/exhibitor/README.md#updateregistrationpack) - Update Registration Pack
* [deleteRegistrationPack](docs/sdks/exhibitor/README.md#deleteregistrationpack) - Delete Registration Pack
* [getSponsorshipLevels](docs/sdks/exhibitor/README.md#getsponsorshiplevels) - List Sponsorship Levels
* [getSponsorshipLevel](docs/sdks/exhibitor/README.md#getsponsorshiplevel) - Get Sponsorship Level

### [ExhibitorContent](docs/sdks/exhibitorcontent/README.md)

* [listExhibitorFiles](docs/sdks/exhibitorcontent/README.md#listexhibitorfiles) - List Exhibitor Files
* [getExhibitorFile](docs/sdks/exhibitorcontent/README.md#getexhibitorfile) - Get Exhibitor File
* [updateExhibitorFile](docs/sdks/exhibitorcontent/README.md#updateexhibitorfile) - Associate Exhibitor File
* [disassociateExhibitorFile](docs/sdks/exhibitorcontent/README.md#disassociateexhibitorfile) - Disassociate Exhibitor File
* [listExhibitorWeblinks](docs/sdks/exhibitorcontent/README.md#listexhibitorweblinks) - List Exhibitor Weblinks
* [createExhibitorWeblink](docs/sdks/exhibitorcontent/README.md#createexhibitorweblink) - Create Exhibitor Weblink
* [getExhibitorWeblink](docs/sdks/exhibitorcontent/README.md#getexhibitorweblink) - Get Exhibitor Weblink
* [updateExhibitorWeblink](docs/sdks/exhibitorcontent/README.md#updateexhibitorweblink) - Update Exhibitor Weblink
* [deleteExhibitorWeblink](docs/sdks/exhibitorcontent/README.md#deleteexhibitorweblink) - Delete Exhibitor Weblink

### [ExhibitorTeam](docs/sdks/exhibitorteam/README.md)

* [listExhibitorAdmins](docs/sdks/exhibitorteam/README.md#listexhibitoradmins) - List Exhibitor Admins
* [postExhibitorAdmin](docs/sdks/exhibitorteam/README.md#postexhibitoradmin) - Create Exhibitor Admin
* [getExhibitorAdmin](docs/sdks/exhibitorteam/README.md#getexhibitoradmin) - Get Exhibitor Admin
* [updateExhibitorAdmin](docs/sdks/exhibitorteam/README.md#updateexhibitoradmin) - Update Exhibitor Admin
* [listBoothStaff](docs/sdks/exhibitorteam/README.md#listboothstaff) - List Booth Staff
* [associateBoothStaff](docs/sdks/exhibitorteam/README.md#associateboothstaff) - Create Booth Staff
* [getBoothStaff](docs/sdks/exhibitorteam/README.md#getboothstaff) - Get Booth Staff Member
* [deleteBoothStaff](docs/sdks/exhibitorteam/README.md#deleteboothstaff) - Delete Booth Staff Member

### [File](docs/sdks/file/README.md)

* [uploadFile](docs/sdks/file/README.md#uploadfile) - Upload File
* [getFile](docs/sdks/file/README.md#getfile) - Get File Location

### [Hooks](docs/sdks/hooks/README.md)

* [listContactHooks](docs/sdks/hooks/README.md#listcontacthooks) - List Contact Hooks
* [createContactHook](docs/sdks/hooks/README.md#createcontacthook) - Create Contact Hook
* [updateContactHook](docs/sdks/hooks/README.md#updatecontacthook) - Update Contact Hook
* [deleteContactHook](docs/sdks/hooks/README.md#deletecontacthook) - Delete Contact Hook

### [Housing](docs/sdks/housing/README.md)

* [createConnection](docs/sdks/housing/README.md#createconnection) - Create Connection
* [getHousingEventsSummaries](docs/sdks/housing/README.md#gethousingeventssummaries) - Get Housing Events Summaries
* [getHousingEventInfo](docs/sdks/housing/README.md#gethousingeventinfo) - Get Housing Event Info
* [getHousingEventHotels](docs/sdks/housing/README.md#gethousingeventhotels) - Get Housing Event Hotels
* [getHousingEventHotel](docs/sdks/housing/README.md#gethousingeventhotel) - Get Housing Event Hotel
* [getHousingEventHotelAvailability](docs/sdks/housing/README.md#gethousingeventhotelavailability) - Get Event Hotel Availability
* [getHousingEventRoomTypes](docs/sdks/housing/README.md#gethousingeventroomtypes) - Get Housing Event Room Types
* [getRoomTypeDetails](docs/sdks/housing/README.md#getroomtypedetails) - Get Room Type Details
* [getRoomTypeInventory](docs/sdks/housing/README.md#getroomtypeinventory) - Get Room Type Inventory
* [getHousingEventInventory](docs/sdks/housing/README.md#gethousingeventinventory) - Get Housing Event Inventory
* [getHousingEventReservations](docs/sdks/housing/README.md#gethousingeventreservations) - Get Housing Event Reservations
* [createReservationRequest](docs/sdks/housing/README.md#createreservationrequest) - Create Reservation Request
* [getReservationRequest](docs/sdks/housing/README.md#getreservationrequest) - Get Reservation Request
* [updateReservationRequest](docs/sdks/housing/README.md#updatereservationrequest) - Update Reservation Request
* [cancelReservationRequest](docs/sdks/housing/README.md#cancelreservationrequest) - Cancel Reservation Request
* [linkReservation](docs/sdks/housing/README.md#linkreservation) - Link Reservation
* [unlinkReservation](docs/sdks/housing/README.md#unlinkreservation) - Unlink Reservation
* [createReservation](docs/sdks/housing/README.md#createreservation) - Create Reservation
* [getReservation](docs/sdks/housing/README.md#getreservation) - Get Reservation
* [cancelReservation](docs/sdks/housing/README.md#cancelreservation) - Cancel Reservation
* [updateReservationSync](docs/sdks/housing/README.md#updatereservationsync) - Update Reservation

### [HousingHotels](docs/sdks/housinghotels/README.md)

* [updateHotelRoomRates](docs/sdks/housinghotels/README.md#updatehotelroomrates) - Update Hotel Room Rates

### [Leads](docs/sdks/leads/README.md)

* [~~getEliteratureRequests~~](docs/sdks/leads/README.md#geteliteraturerequests) - List E-literature Requests :warning: **Deprecated**
* [getLeadQualificationAnswers](docs/sdks/leads/README.md#getleadqualificationanswers) - List Qualification Answers
* [getLeads](docs/sdks/leads/README.md#getleads) - List Leads
* [getLeadsPostFiltersData](docs/sdks/leads/README.md#getleadspostfiltersdata) - List Leads

### [MeetingRequest](docs/sdks/meetingrequest/README.md)

* [getMeetingRequestByEventId](docs/sdks/meetingrequest/README.md#getmeetingrequestbyeventid) - Get MR by Event ID
* [listMRF](docs/sdks/meetingrequest/README.md#listmrf) - List MR Forms
* [getMRFById](docs/sdks/meetingrequest/README.md#getmrfbyid) - Get MR Form
* [createMeetingRequest](docs/sdks/meetingrequest/README.md#createmeetingrequest) - Create MR (Bulk)
* [updateMeetingRequest](docs/sdks/meetingrequest/README.md#updatemeetingrequest) - Update MR (Bulk)
* [listMeetingRequest](docs/sdks/meetingrequest/README.md#listmeetingrequest) - List MR
* [getMeetingRequestById](docs/sdks/meetingrequest/README.md#getmeetingrequestbyid) - Get MR
* [listMeetingRequestDocuments](docs/sdks/meetingrequest/README.md#listmeetingrequestdocuments) - List MR Documents

### [Orders](docs/sdks/orders/README.md)

* [getAccountOrders](docs/sdks/orders/README.md#getaccountorders) - List Account Orders
* [getAccountOrderById](docs/sdks/orders/README.md#getaccountorderbyid) - Get Order
* [getAccountOrderItemsByOrderId](docs/sdks/orders/README.md#getaccountorderitemsbyorderid) - List Account Order Items
* [getAccountOrderItem](docs/sdks/orders/README.md#getaccountorderitem) - Get Order Item

### [ProcessForm](docs/sdks/processform/README.md)

* [listProcessFormSubmission](docs/sdks/processform/README.md#listprocessformsubmission) - List Process Form Submissions

### [ProposalDraft](docs/sdks/proposaldraft/README.md)

* [createProposalDraft](docs/sdks/proposaldraft/README.md#createproposaldraft) - Beta - Create Proposal Draft

### [RFPAdditionalDetails](docs/sdks/rfpadditionaldetails/README.md)

* [listRfpPastEvents](docs/sdks/rfpadditionaldetails/README.md#listrfppastevents) - List RFP Past Events
* [createRfpPastEvent](docs/sdks/rfpadditionaldetails/README.md#createrfppastevent) - Create RFP Past Event
* [getRfpPastEvent](docs/sdks/rfpadditionaldetails/README.md#getrfppastevent) - Get RFP Past Event
* [updateRfpPastEvent](docs/sdks/rfpadditionaldetails/README.md#updaterfppastevent) - Update RFP Past Event
* [deleteRfpPastEvent](docs/sdks/rfpadditionaldetails/README.md#deleterfppastevent) - Delete RFP Past Event

### [RFPManagement](docs/sdks/rfpmanagement/README.md)

* [createRFP](docs/sdks/rfpmanagement/README.md#createrfp) - Create RFP
* [getRfpLeadSource](docs/sdks/rfpmanagement/README.md#getrfpleadsource) - Get RFP Lead Source
* [getRfpLeadSourceSection](docs/sdks/rfpmanagement/README.md#getrfpleadsourcesection) - Get RFP Lead Source Section
* [getRFP](docs/sdks/rfpmanagement/README.md#getrfp) - Get RFP
* [updateRFP](docs/sdks/rfpmanagement/README.md#updaterfp) - Update RFP
* [submitRFP](docs/sdks/rfpmanagement/README.md#submitrfp) - Submit RFP

### [RFPRequirements](docs/sdks/rfprequirements/README.md)

* [listRfpAgendaItems](docs/sdks/rfprequirements/README.md#listrfpagendaitems) - List RFP Agenda Items
* [createRfpAgendaItem](docs/sdks/rfprequirements/README.md#createrfpagendaitem) - Create RFP Agenda Item
* [listRfpAgendaItemSchedules](docs/sdks/rfprequirements/README.md#listrfpagendaitemschedules) - List RFP Agenda Item Schedules
* [getRfpAgendaItem](docs/sdks/rfprequirements/README.md#getrfpagendaitem) - Get RFP Agenda Item
* [updateRfpAgendaItem](docs/sdks/rfprequirements/README.md#updaterfpagendaitem) - Update RFP Agenda Item
* [deleteRfpAgendaItem](docs/sdks/rfprequirements/README.md#deleterfpagendaitem) - Delete RFP Agenda Item
* [listRfpAttachments](docs/sdks/rfprequirements/README.md#listrfpattachments) - List RFP Attachments
* [createRfpAttachment](docs/sdks/rfprequirements/README.md#createrfpattachment) - Create RFP Attachment
* [getRfpAttachment](docs/sdks/rfprequirements/README.md#getrfpattachment) - Get RFP Attachment
* [deleteRfpAttachment](docs/sdks/rfprequirements/README.md#deleterfpattachment) - Delete RFP Attachment
* [listRfpCustomFields](docs/sdks/rfprequirements/README.md#listrfpcustomfields) - List RFP Custom Field Answers
* [getRfpCustomFieldAnswers](docs/sdks/rfprequirements/README.md#getrfpcustomfieldanswers) - Get RFP Custom Field Answers
* [updateRfpCustomFieldAnswers](docs/sdks/rfprequirements/README.md#updaterfpcustomfieldanswers) - Update Custom Field Answers
* [getRfpGuestRooms](docs/sdks/rfprequirements/README.md#getrfpguestrooms) - Get RFP Guest Rooms
* [updateRfpGuestRooms](docs/sdks/rfprequirements/README.md#updaterfpguestrooms) - Update RFP Guest Rooms
* [listRfpInternalDocuments](docs/sdks/rfprequirements/README.md#listrfpinternaldocuments) - List RFP Internal Documents
* [getRfpInternalDocument](docs/sdks/rfprequirements/README.md#getrfpinternaldocument) - Get RFP Internal Document
* [associateRfpInternalDocument](docs/sdks/rfprequirements/README.md#associaterfpinternaldocument) - Associate Internal Document
* [disassociateRfpInternalDocument](docs/sdks/rfprequirements/README.md#disassociaterfpinternaldocument) - Disassociate Internal Document
* [listRfpQuestions](docs/sdks/rfprequirements/README.md#listrfpquestions) - List RFP Questions
* [createRfpQuestion](docs/sdks/rfprequirements/README.md#createrfpquestion) - Create RFP Question
* [getRfpQuestion](docs/sdks/rfprequirements/README.md#getrfpquestion) - Get RFP Question
* [updateRfpQuestion](docs/sdks/rfprequirements/README.md#updaterfpquestion) - Update RFP Question
* [deleteRfpQuestion](docs/sdks/rfprequirements/README.md#deleterfpquestion) - Delete RFP Question

### [RFPSuppliers](docs/sdks/rfpsuppliers/README.md)

* [listRfpRecipientsHistory](docs/sdks/rfpsuppliers/README.md#listrfprecipientshistory) - List RFP Recipients History
* [getRfpSuppliers](docs/sdks/rfpsuppliers/README.md#getrfpsuppliers) - List RFP Suppliers
* [getRfpSupplier](docs/sdks/rfpsuppliers/README.md#getrfpsupplier) - Get RFP Supplier
* [associateRfpSupplier](docs/sdks/rfpsuppliers/README.md#associaterfpsupplier) - Associate Supplier to RFP
* [disassociateRfpSupplier](docs/sdks/rfpsuppliers/README.md#disassociaterfpsupplier) - Disassociate RFP Supplier

### [Seating](docs/sdks/seating/README.md)

* [listSeating](docs/sdks/seating/README.md#listseating) - List Seating
* [getEventTableAssignments](docs/sdks/seating/README.md#geteventtableassignments) - List All Seating Assignments
* [getSeating](docs/sdks/seating/README.md#getseating) - Get Seating
* [getTableAssignment](docs/sdks/seating/README.md#gettableassignment) - List Seating Assignments
* [listTables](docs/sdks/seating/README.md#listtables) - List Tables
* [getTable](docs/sdks/seating/README.md#gettable) - Get Table
* [listSeats](docs/sdks/seating/README.md#listseats) - List Seats
* [getSeat](docs/sdks/seating/README.md#getseat) - Get Seat

### [Sessions](docs/sdks/sessions/README.md)

* [getSessionLocation](docs/sdks/sessions/README.md#getsessionlocation) - List Session Locations
* [addSessionLocation](docs/sdks/sessions/README.md#addsessionlocation) - Add Session Location
* [createProgramItem](docs/sdks/sessions/README.md#createprogramitem) - Create Program Item
* [listProgramItems](docs/sdks/sessions/README.md#listprogramitems) - List Program Items
* [filterProgramItemDocuments](docs/sdks/sessions/README.md#filterprogramitemdocuments) - Filter Program Item Documents
* [listProgramItemsPostFilters](docs/sdks/sessions/README.md#listprogramitemspostfilters) - List Program Items
* [updateProgramItem](docs/sdks/sessions/README.md#updateprogramitem) - Update Program Item
* [deleteProgramItem](docs/sdks/sessions/README.md#deleteprogramitem) - Delete Session Program Item
* [~~getProgramItemDocuments~~](docs/sdks/sessions/README.md#getprogramitemdocuments) - Get Program Item Documents :warning: **Deprecated**
* [relateProgramItemToSessionDocument](docs/sdks/sessions/README.md#relateprogramitemtosessiondocument) - Add Program Item Document
* [getProgramItemSessionDocument](docs/sdks/sessions/README.md#getprogramitemsessiondocument) - Get Program Item Document
* [deleteProgramItemSessionDocument](docs/sdks/sessions/README.md#deleteprogramitemsessiondocument) - Delete Program Item Document
* [listSessionsCategories](docs/sdks/sessions/README.md#listsessionscategories) - List Session Categories
* [createSessionCategory](docs/sdks/sessions/README.md#createsessioncategory) - Create Session Category
* [getSessionSegments](docs/sdks/sessions/README.md#getsessionsegments) - Get Session Segments
* [listSessions](docs/sdks/sessions/README.md#listsessions) - List Sessions
* [createSession](docs/sdks/sessions/README.md#createsession) - Create Session
* [listSessionsPostFilters](docs/sdks/sessions/README.md#listsessionspostfilters) - List Sessions
* [getSessionById](docs/sdks/sessions/README.md#getsessionbyid) - Get Session
* [updateSession](docs/sdks/sessions/README.md#updatesession) - Update Session
* [deleteSession](docs/sdks/sessions/README.md#deletesession) - Delete Session
* [updateSessionCustomFieldAnswers](docs/sdks/sessions/README.md#updatesessioncustomfieldanswers) - Update Custom Field Answers
* [listSessionDocs](docs/sdks/sessions/README.md#listsessiondocs) - List Session Documents
* [getSessionDoc](docs/sdks/sessions/README.md#getsessiondoc) - Get Session Document
* [addSessionDoc](docs/sdks/sessions/README.md#addsessiondoc) - Add Document To Session
* [deleteSessionDocument](docs/sdks/sessions/README.md#deletesessiondocument) - Delete Document from Session
* [listSessionSpeakers](docs/sdks/sessions/README.md#listsessionspeakers) - List Session's Speakers
* [addSpeakerToSession](docs/sdks/sessions/README.md#addspeakertosession) - Assign Speaker to Session
* [removeSpeakerFromSession](docs/sdks/sessions/README.md#removespeakerfromsession) - Delete Speaker From Session

### [Signatures](docs/sdks/signatures/README.md)

* [getSignatures](docs/sdks/signatures/README.md#getsignatures) - List Signatures

### [Speakers](docs/sdks/speakers/README.md)

* [getSessionProgramSpeakers](docs/sdks/speakers/README.md#getsessionprogramspeakers) - Get Session Program Speakers
* [listSessionProgramSpeakersPostFilters](docs/sdks/speakers/README.md#listsessionprogramspeakerspostfilters) - List Session Program Speakers
* [createSessionProgramSpeaker](docs/sdks/speakers/README.md#createsessionprogramspeaker) - Add Session Program Speaker
* [getSessionProgramSpeaker](docs/sdks/speakers/README.md#getsessionprogramspeaker) - Get Session Program Speaker
* [deleteSessionProgramSpeaker](docs/sdks/speakers/README.md#deletesessionprogramspeaker) - Delete Session Program Speaker
* [listSpeakersCategories](docs/sdks/speakers/README.md#listspeakerscategories) - List Speakers Categories
* [addSpeakerCategory](docs/sdks/speakers/README.md#addspeakercategory) - Create Speaker Category
* [listSpeakers](docs/sdks/speakers/README.md#listspeakers) - List Speakers
* [createSpeaker](docs/sdks/speakers/README.md#createspeaker) - Create Speaker
* [listSpeakersPostFilter](docs/sdks/speakers/README.md#listspeakerspostfilter) - List Speakers
* [updateSpeaker](docs/sdks/speakers/README.md#updatespeaker) - Update Speaker
* [deleteSpeaker](docs/sdks/speakers/README.md#deletespeaker) - Delete Speaker
* [listSpeakerDocs](docs/sdks/speakers/README.md#listspeakerdocs) - List Speaker's Documents
* [getSpeakerDoc](docs/sdks/speakers/README.md#getspeakerdoc) - Get a document for a speaker
* [addSpeakerDoc](docs/sdks/speakers/README.md#addspeakerdoc) - Add Document To Speaker
* [deleteSpeakerDocument](docs/sdks/speakers/README.md#deletespeakerdocument) - Delete Document From Speaker
* [deleteSpeakerProfileImage](docs/sdks/speakers/README.md#deletespeakerprofileimage) - Delete Speaker Profile Picture
* [assignSpeakerProfileImage](docs/sdks/speakers/README.md#assignspeakerprofileimage) - Assign Speaker Profile Picture
* [listSpeakerSessions](docs/sdks/speakers/README.md#listspeakersessions) - List Speaker's Sessions

### [Surveys](docs/sdks/surveys/README.md)

* [getAllEventSurveyResponses](docs/sdks/surveys/README.md#getalleventsurveyresponses) - List All Event Responses
* [getEventSurveys](docs/sdks/surveys/README.md#geteventsurveys) - List Event Surveys
* [getEventSurveyQuestions](docs/sdks/surveys/README.md#geteventsurveyquestions) - List Event Survey Questions
* [getEventSurveyRespondents](docs/sdks/surveys/README.md#geteventsurveyrespondents) - List Event Survey Respondents
* [createEventSurveyRespondent](docs/sdks/surveys/README.md#createeventsurveyrespondent) - Create Event Survey Respondent
* [updateEventSurveyRespondent](docs/sdks/surveys/README.md#updateeventsurveyrespondent) - Update Event Survey Respondent
* [createEventSurveyResponses](docs/sdks/surveys/README.md#createeventsurveyresponses) - Create Event Survey Responses
* [getEventSurveyResponses](docs/sdks/surveys/README.md#geteventsurveyresponses) - List Event Survey Responses
* [getLargeChoices](docs/sdks/surveys/README.md#getlargechoices) - List Large Choices
* [getQuestions](docs/sdks/surveys/README.md#getquestions) - List Questions
* [getRespondents](docs/sdks/surveys/README.md#getrespondents) - List Respondents
* [getResponses](docs/sdks/surveys/README.md#getresponses) - List Responses
* [getStandardSurveys](docs/sdks/surveys/README.md#getstandardsurveys) - List Standalone Surveys
* [getStandardSurveyResponses](docs/sdks/surveys/README.md#getstandardsurveyresponses) - List Stdl. Survey Responses
* [getStandardSurveyEmailTemplates](docs/sdks/surveys/README.md#getstandardsurveyemailtemplates) - List Stdl. Survey Email Templ.
* [getStandardSurveyQuestions](docs/sdks/surveys/README.md#getstandardsurveyquestions) - List Stdl. Survey Questions
* [getStandardSurveyRespondents](docs/sdks/surveys/README.md#getstandardsurveyrespondents) - List Stdl. Survey Respondents
* [createStandardSurveyRespondent](docs/sdks/surveys/README.md#createstandardsurveyrespondent) - Create Stdl. Survey Respondent
* [updateStandardSurveyRespondent](docs/sdks/surveys/README.md#updatestandardsurveyrespondent) - Update Stdl. Survey Respondent
* [sendStandardSurveyEmail](docs/sdks/surveys/README.md#sendstandardsurveyemail) - Send Standalone Survey Email
* [createStandardSurveyResponses](docs/sdks/surveys/README.md#createstandardsurveyresponses) - Create Stdl. Survey Responses
* [updateStandardSurveyResponses](docs/sdks/surveys/README.md#updatestandardsurveyresponses) - Update Stdl. Survey Responses
* [getSurvey](docs/sdks/surveys/README.md#getsurvey) - List Surveys

### [Transactions](docs/sdks/transactions/README.md)

* [getAccountTransactions](docs/sdks/transactions/README.md#getaccounttransactions) - List Account Transactions
* [getTransaction](docs/sdks/transactions/README.md#gettransaction) - Get Transaction
* [getAccountTransactionItems](docs/sdks/transactions/README.md#getaccounttransactionitems) - List Account Transaction Items
* [getAccountTransactionItem](docs/sdks/transactions/README.md#getaccounttransactionitem) - Get Transaction Item

### [TravelAccounts](docs/sdks/travelaccounts/README.md)

* [listTravelAccounts](docs/sdks/travelaccounts/README.md#listtravelaccounts) - List Travel Accounts
* [listSupplierAccounts](docs/sdks/travelaccounts/README.md#listsupplieraccounts) - List Supplier Accounts
* [getTravelAccount](docs/sdks/travelaccounts/README.md#gettravelaccount) - Get Travel Account
* [getSupplierAccount](docs/sdks/travelaccounts/README.md#getsupplieraccount) - Get Supplier Account

### [TravelRFPs](docs/sdks/travelrfps/README.md)

* [listTravelPrograms](docs/sdks/travelrfps/README.md#listtravelprograms) - List Travel Programs
* [listTravelProgramsQuestions](docs/sdks/travelrfps/README.md#listtravelprogramsquestions) - List Travel Programs Questions
* [getTravelProgram](docs/sdks/travelrfps/README.md#gettravelprogram) - Get Travel Program
* [listTravelProgramQuestions](docs/sdks/travelrfps/README.md#listtravelprogramquestions) - List Travel Program Questions
* [getTravelProgramQuestion](docs/sdks/travelrfps/README.md#gettravelprogramquestion) - Get Travel Program Question
* [listTravelProposals](docs/sdks/travelrfps/README.md#listtravelproposals) - List Travel Proposals
* [listTravelProposalBids](docs/sdks/travelrfps/README.md#listtravelproposalbids) - List Travel Proposal Bids
* [getTravelProposalBid](docs/sdks/travelrfps/README.md#gettravelproposalbid) - Get Travel Proposal Bid
* [listTravelBuyerProposalBids](docs/sdks/travelrfps/README.md#listtravelbuyerproposalbids) - List Buyer Proposal Bids
* [getTravelBuyerProposalBid](docs/sdks/travelrfps/README.md#gettravelbuyerproposalbid) - Get Buyer Proposal Bid
* [listTravelProposalStaticContent](docs/sdks/travelrfps/README.md#listtravelproposalstaticcontent) - List Static Contents
* [getTravelProposal](docs/sdks/travelrfps/README.md#gettravelproposal) - Get Travel Proposal
* [getTravelProposalStaticContent](docs/sdks/travelrfps/README.md#gettravelproposalstaticcontent) - Get Static Content

### [TravelSuppliers](docs/sdks/travelsuppliers/README.md)

* [propertyApiListBrands](docs/sdks/travelsuppliers/README.md#propertyapilistbrands) - List Supplier Brands
* [propertyApiGetBrand](docs/sdks/travelsuppliers/README.md#propertyapigetbrand) - Get Supplier Brand
* [propertyApiListChains](docs/sdks/travelsuppliers/README.md#propertyapilistchains) - List Supplier Chains
* [propertyApiGetChain](docs/sdks/travelsuppliers/README.md#propertyapigetchain) - Get Supplier Chain
* [propertyApiListProperties](docs/sdks/travelsuppliers/README.md#propertyapilistproperties) - List Supplier Properties
* [propertyApiGetProperty](docs/sdks/travelsuppliers/README.md#propertyapigetproperty) - Get Supplier Property
* [btApiGetPropertyRooms](docs/sdks/travelsuppliers/README.md#btapigetpropertyrooms) - List Supplier Property Rooms
* [propertyApiGetPropertyRoom](docs/sdks/travelsuppliers/README.md#propertyapigetpropertyroom) - Get Supplier Property Room

### [Usage](docs/sdks/usage/README.md)

* [getUsage](docs/sdks/usage/README.md#getusage) - Get Current Usage
* [getUsageTier](docs/sdks/usage/README.md#getusagetier) - Get Current Usage Tier

### [UserSCIM](docs/sdks/userscim/README.md)

* [getUserGroups](docs/sdks/userscim/README.md#getusergroups) - Get SCIM Groups
* [getResourceTypes](docs/sdks/userscim/README.md#getresourcetypes) - List Resource Types
* [getResourceType](docs/sdks/userscim/README.md#getresourcetype) - Get Resource Type
* [getSchemas](docs/sdks/userscim/README.md#getschemas) - List Schemas
* [getSchema](docs/sdks/userscim/README.md#getschema) - Get Schema
* [getServiceProviderConfig](docs/sdks/userscim/README.md#getserviceproviderconfig) - Get Service Provider Config
* [createUser](docs/sdks/userscim/README.md#createuser) - Create User
* [listUsers](docs/sdks/userscim/README.md#listusers) - List Users
* [getUser](docs/sdks/userscim/README.md#getuser) - Get User
* [updateUser](docs/sdks/userscim/README.md#updateuser) - Update User
* [deleteUser](docs/sdks/userscim/README.md#deleteuser) - Delete User

### [Users](docs/sdks/users/README.md)

* [getAccountUserGroups](docs/sdks/users/README.md#getaccountusergroups) - List Account User Groups
* [createAccountUserGroup](docs/sdks/users/README.md#createaccountusergroup) - Create Account User Group
* [getAccountUserGroup](docs/sdks/users/README.md#getaccountusergroup) - Get Account User Group
* [updateAccountUserGroup](docs/sdks/users/README.md#updateaccountusergroup) - Update Account User Group
* [deleteAccountUserGroup](docs/sdks/users/README.md#deleteaccountusergroup) - Delete Account User Group
* [addUserToAccountUserGroup](docs/sdks/users/README.md#addusertoaccountusergroup) - Associate User to Group
* [deleteUserFromAccountUserGroup](docs/sdks/users/README.md#deleteuserfromaccountusergroup) - Delete User from Group
* [listAccountUsers](docs/sdks/users/README.md#listaccountusers) - List Account Users
* [listAccountUsersFilter](docs/sdks/users/README.md#listaccountusersfilter) - List Account Users
* [getAccountUser](docs/sdks/users/README.md#getaccountuser) - Get Account User
* [updateAccountUserCustomFieldAnswer](docs/sdks/users/README.md#updateaccountusercustomfieldanswer) - Update Custom Field Answer

### [VenueAvailability](docs/sdks/venueavailability/README.md)

* [getVenueAvailabilitySettings](docs/sdks/venueavailability/README.md#getvenueavailabilitysettings) - Get Availability Settings
* [updateVenueAvailabilitySettings](docs/sdks/venueavailability/README.md#updatevenueavailabilitysettings) - Update Availability Settings
* [listVenueNeedDates](docs/sdks/venueavailability/README.md#listvenueneeddates) - List Venue Need Dates
* [createVenueNeedDate](docs/sdks/venueavailability/README.md#createvenueneeddate) - Create Venue Need Date
* [getVenueNeedDate](docs/sdks/venueavailability/README.md#getvenueneeddate) - Get Venue Need Date
* [updateVenueNeedDate](docs/sdks/venueavailability/README.md#updatevenueneeddate) - Update Venue Need Date
* [deleteVenueNeedDate](docs/sdks/venueavailability/README.md#deletevenueneeddate) - Delete Venue Need Date

### [VenueContent](docs/sdks/venuecontent/README.md)

* [getVenueAmenities](docs/sdks/venuecontent/README.md#getvenueamenities) - Get Venue Amenities
* [updateVenueAmenities](docs/sdks/venuecontent/README.md#updatevenueamenities) - Update Venue Amenities
* [listVenueAttractions](docs/sdks/venuecontent/README.md#listvenueattractions) - List Venue Attractions
* [createVenueAttraction](docs/sdks/venuecontent/README.md#createvenueattraction) - Create Venue Attraction
* [getVenueAttraction](docs/sdks/venuecontent/README.md#getvenueattraction) - Get Venue Attraction
* [updateVenueAttraction](docs/sdks/venuecontent/README.md#updatevenueattraction) - Update Venue Attraction
* [deleteVenueAttraction](docs/sdks/venuecontent/README.md#deletevenueattraction) - Delete Venue Attraction
* [associateAttractionImage](docs/sdks/venuecontent/README.md#associateattractionimage) - Associate Attraction Image
* [getAttractionImages](docs/sdks/venuecontent/README.md#getattractionimages) - Get Attraction Images
* [disassociateAttractionImage](docs/sdks/venuecontent/README.md#disassociateattractionimage) - Remove Attraction Image
* [createVenueImageMetadata](docs/sdks/venuecontent/README.md#createvenueimagemetadata) - Create Venue Image Metadata
* [listVenueImagesMetadata](docs/sdks/venuecontent/README.md#listvenueimagesmetadata) - List Venue Images Metadata
* [updateVenueImageMetadata](docs/sdks/venuecontent/README.md#updatevenueimagemetadata) - Update Venue Image Metadata
* [getVenueImageMetadata](docs/sdks/venuecontent/README.md#getvenueimagemetadata) - Get Venue Image Metadata
* [associateVenueImage](docs/sdks/venuecontent/README.md#associatevenueimage) - Associate Venue Image
* [disassociateVenueImage](docs/sdks/venuecontent/README.md#disassociatevenueimage) - Remove Venue Image

### [VenueLeadCatchers](docs/sdks/venueleadcatchers/README.md)

* [createLeadCatcher](docs/sdks/venueleadcatchers/README.md#createleadcatcher) - Create Lead Catcher
* [listLeadCatchersOverview](docs/sdks/venueleadcatchers/README.md#listleadcatchersoverview) - List Lead Catchers Overview
* [updateLeadCatcher](docs/sdks/venueleadcatchers/README.md#updateleadcatcher) - Update Lead Catcher
* [patchLeadCatcher](docs/sdks/venueleadcatchers/README.md#patchleadcatcher) - Patch Lead Catcher
* [deleteLeadCatcher](docs/sdks/venueleadcatchers/README.md#deleteleadcatcher) - Delete Lead Catcher
* [getLeadCatcherOverview](docs/sdks/venueleadcatchers/README.md#getleadcatcheroverview) - Get Lead Catcher Overview

### [VenueMeetingRooms](docs/sdks/venuemeetingrooms/README.md)

* [createMeetingRoom](docs/sdks/venuemeetingrooms/README.md#createmeetingroom) - Create Meeting Room
* [listMeetingRoomsOverviews](docs/sdks/venuemeetingrooms/README.md#listmeetingroomsoverviews) - List Meeting Rooms Overviews
* [updateMeetingRoom](docs/sdks/venuemeetingrooms/README.md#updatemeetingroom) - Update Meeting Room
* [patchMeetingRoom](docs/sdks/venuemeetingrooms/README.md#patchmeetingroom) - Patch Meeting Room
* [associateMeetingRoomImage](docs/sdks/venuemeetingrooms/README.md#associatemeetingroomimage) - Associate Meeting Room Image
* [listMeetingRoomImages](docs/sdks/venuemeetingrooms/README.md#listmeetingroomimages) - List Meeting Room Images
* [disassociateMeetingRoomImage](docs/sdks/venuemeetingrooms/README.md#disassociatemeetingroomimage) - Remove Meeting Room Image
* [getMeetingRoomOverview](docs/sdks/venuemeetingrooms/README.md#getmeetingroomoverview) - Get Meeting Room Overview

### [VenueProfiles](docs/sdks/venueprofiles/README.md)

* [updateVenueDetails](docs/sdks/venueprofiles/README.md#updatevenuedetails) - Update Venue Details
* [patchVenueDetails](docs/sdks/venueprofiles/README.md#patchvenuedetails) - Patch Venue Details
* [getVenueDetailsOverview](docs/sdks/venueprofiles/README.md#getvenuedetailsoverview) - Get Venue Details Overview
* [updateVenueFacility](docs/sdks/venueprofiles/README.md#updatevenuefacility) - Update Venue Facility
* [patchVenueFacility](docs/sdks/venueprofiles/README.md#patchvenuefacility) - Patch Venue Facility
* [getVenueRatings](docs/sdks/venueprofiles/README.md#getvenueratings) - Get Venue Ratings
* [updateVenueRatings](docs/sdks/venueprofiles/README.md#updatevenueratings) - Update Venue Ratings

### [Video](docs/sdks/video/README.md)

* [listVideos](docs/sdks/video/README.md#listvideos) - List Videos
* [getVideoViews](docs/sdks/video/README.md#getvideoviews) - List Video Views
* [listAudioTracks](docs/sdks/video/README.md#listaudiotracks) - List Audio Tracks
* [listVideoRenditions](docs/sdks/video/README.md#listvideorenditions) - List Video Renditions
* [createTextTrack](docs/sdks/video/README.md#createtexttrack) - Create Text Track
* [listVideoTextTracks](docs/sdks/video/README.md#listvideotexttracks) - List Text Tracks
* [updateTextTrack](docs/sdks/video/README.md#updatetexttrack) - Update Text Track

### [Webcasts](docs/sdks/webcasts/README.md)

* [createWebcast](docs/sdks/webcasts/README.md#createwebcast) - Create Webcast
* [listWebcasts](docs/sdks/webcasts/README.md#listwebcasts) - List Webcasts
* [listAttendeeLinks](docs/sdks/webcasts/README.md#listattendeelinks) - List Attendee Links
* [listPlayers](docs/sdks/webcasts/README.md#listplayers) - List Players
* [getWebcastById](docs/sdks/webcasts/README.md#getwebcastbyid) - Get Webcast
* [deleteWebcast](docs/sdks/webcasts/README.md#deletewebcast) - Delete Webcast
* [updateWebcast](docs/sdks/webcasts/README.md#updatewebcast) - Update Webcast
* [createAttendeeLinks](docs/sdks/webcasts/README.md#createattendeelinks) - Create Attendee Links
* [updateAttendeeLinks](docs/sdks/webcasts/README.md#updateattendeelinks) - Update Attendee Links
* [~~listWebcastAttendeeLinks~~](docs/sdks/webcasts/README.md#listwebcastattendeelinks) - List Attendee Links :warning: **Deprecated**
* [deleteAttendeeLink](docs/sdks/webcasts/README.md#deleteattendeelink) - Delete Attendee Link

</details>
<!-- End Available Resources and Operations [operations] -->

<!-- Start Standalone functions [standalone-funcs] -->
## Standalone functions

All the methods listed above are available as standalone functions. These
functions are ideal for use in applications running in the browser, serverless
runtimes or other environments where application bundle size is a primary
concern. When using a bundler to build your application, all unused
functionality will be either excluded from the final bundle or tree-shaken away.

To read more about standalone functions, check [FUNCTIONS.md](./FUNCTIONS.md).

<details>

<summary>Available standalone functions</summary>

- [`appointmentsCancelAppointment`](docs/sdks/appointments/README.md#cancelappointment) - Cancel Appointment
- [`appointmentsCreateAppointment`](docs/sdks/appointments/README.md#createappointment) - Create Appointment
- [`appointmentsGetAppointmentAttendeeById`](docs/sdks/appointments/README.md#getappointmentattendeebyid) - Get Appt Attendee
- [`appointmentsGetAppointmentById`](docs/sdks/appointments/README.md#getappointmentbyid) - Get Appointment
- [`appointmentsGetAppointmentEventById`](docs/sdks/appointments/README.md#getappointmenteventbyid) - Get Appt Event
- [`appointmentsGetAvailabilityById`](docs/sdks/appointments/README.md#getavailabilitybyid) - Get Availability
- [`appointmentsGetMeetingInterestById`](docs/sdks/appointments/README.md#getmeetinginterestbyid) - Get Interest
- [`appointmentsListAppointmentAttendees`](docs/sdks/appointments/README.md#listappointmentattendees) - List Appt Attendees
- [`appointmentsListAppointmentEvents`](docs/sdks/appointments/README.md#listappointmentevents) - List Appt Events
- [`appointmentsListAppointments`](docs/sdks/appointments/README.md#listappointments) - List Appointments
- [`appointmentsListAppointmentTypes`](docs/sdks/appointments/README.md#listappointmenttypes) - List Appointment Types
- [`appointmentsListAvailability`](docs/sdks/appointments/README.md#listavailability) - List Availability
- [`appointmentsListAvailableTimes`](docs/sdks/appointments/README.md#listavailabletimes) - List Available Times
- [`appointmentsListLocations`](docs/sdks/appointments/README.md#listlocations) - List Locations
- [`appointmentsListMeetingInterests`](docs/sdks/appointments/README.md#listmeetinginterests) - List Interests
- [`appointmentsUpdateAppointment`](docs/sdks/appointments/README.md#updateappointment) - Update Appointments
- [`attendeeActivitiesCreateAttendeeActivity`](docs/sdks/attendeeactivities/README.md#createattendeeactivity) - Add External Activity
- [`attendeeActivitiesCreateExternalAttendeeActivityMetadata`](docs/sdks/attendeeactivities/README.md#createexternalattendeeactivitymetadata) - Add Ext. Activities Metadata
- [`attendeeActivitiesDeleteExternalAttendeeActivityMetadata`](docs/sdks/attendeeactivities/README.md#deleteexternalattendeeactivitymetadata) - Delete Ext Activities Metadata
- [`attendeeActivitiesListAttendeeActivities`](docs/sdks/attendeeactivities/README.md#listattendeeactivities) - List Activities
- [`attendeeActivitiesListExternalAttendeeActivitiesMetadata`](docs/sdks/attendeeactivities/README.md#listexternalattendeeactivitiesmetadata) - List Ext. Activities Metadata
- [`attendeeActivitiesUpdateExternalAttendeeActivityMetadata`](docs/sdks/attendeeactivities/README.md#updateexternalattendeeactivitymetadata) - Update Ext Activities Metadata
- [`attendeeInsightsGetAttendeeInsightsById`](docs/sdks/attendeeinsights/README.md#getattendeeinsightsbyid) - Get Engagement Score
- [`attendeeInsightsGetScores`](docs/sdks/attendeeinsights/README.md#getscores) - Get Scores
- [`attendeeInsightsGetStats`](docs/sdks/attendeeinsights/README.md#getstats) - Get Stats
- [`attendeeInsightsListAttendeeInsights`](docs/sdks/attendeeinsights/README.md#listattendeeinsights) - List Engagement Scores
- [`attendeeMessagesGetAttendeeMessagesMembers`](docs/sdks/attendeemessages/README.md#getattendeemessagesmembers) - Get Messaging Members
- [`attendeesCreateAttendee`](docs/sdks/attendees/README.md#createattendee) - Add Attendees
- [`attendeesGetAttendeeById`](docs/sdks/attendees/README.md#getattendeebyid) - Get Attendee
- [`attendeesGetBadge`](docs/sdks/attendees/README.md#getbadge) - List Badges
- [`attendeesGetBadgesPostFilters`](docs/sdks/attendees/README.md#getbadgespostfilters) - List Badges
- [`attendeesListAttendees`](docs/sdks/attendees/README.md#listattendees) - List Attendees
- [`attendeesListAttendeesPostFilter`](docs/sdks/attendees/README.md#listattendeespostfilter) - List Attendees
- [`attendeesListDurations`](docs/sdks/attendees/README.md#listdurations) - List Attendance Duration
- [`attendeesListOptionalItems`](docs/sdks/attendees/README.md#listoptionalitems) - List Attendee Optional Items
- [`attendeesPostBadge`](docs/sdks/attendees/README.md#postbadge) - Create Badge
- [`attendeesUpdateAttendee`](docs/sdks/attendees/README.md#updateattendee) - Update Attendee
- [`attendeesUpdateAttendeeSubscriptionStatus`](docs/sdks/attendees/README.md#updateattendeesubscriptionstatus) - Update Email Subscription
- [`attendeesUpdateBadge`](docs/sdks/attendees/README.md#updatebadge) - Update Badge
- [`attendeesUpdateInternalInfoAnswers`](docs/sdks/attendees/README.md#updateinternalinfoanswers) - Update Internal Information
- [`audienceSegmentsAssociateAttendeeToSegment`](docs/sdks/audiencesegments/README.md#associateattendeetosegment) - Associate Attendee to Segment
- [`audienceSegmentsCreateAudienceSegment`](docs/sdks/audiencesegments/README.md#createaudiencesegment) - Create Audience Segment
- [`audienceSegmentsDeleteAudienceSegment`](docs/sdks/audiencesegments/README.md#deleteaudiencesegment) - Delete Audience Segment
- [`audienceSegmentsDisassociateAttendeeFromAudienceSegment`](docs/sdks/audiencesegments/README.md#disassociateattendeefromaudiencesegment) - Disassociate Attendee
- [`audienceSegmentsDisassociateAttendeeFromAudienceSegments`](docs/sdks/audiencesegments/README.md#disassociateattendeefromaudiencesegments) - Delete Attendee Associations
- [`audienceSegmentsGetAudienceSegmentById`](docs/sdks/audiencesegments/README.md#getaudiencesegmentbyid) - Get Audience Segment
- [`audienceSegmentsListAssociatedAudienceSegments`](docs/sdks/audiencesegments/README.md#listassociatedaudiencesegments) - List Associated Segments
- [`audienceSegmentsListAttendeeAudienceSegments`](docs/sdks/audiencesegments/README.md#listattendeeaudiencesegments) - List Associated Segments
- [`audienceSegmentsListAudienceSegments`](docs/sdks/audiencesegments/README.md#listaudiencesegments) - List Audience Segments
- [`audienceSegmentsListAudienceSegmentsPostFilter`](docs/sdks/audiencesegments/README.md#listaudiencesegmentspostfilter) - List Audience Segments
- [`audienceSegmentsListSegmentAssociatedAttendees`](docs/sdks/audiencesegments/README.md#listsegmentassociatedattendees) - List Associated Attendees
- [`audienceSegmentsUpdateAudienceSegment`](docs/sdks/audiencesegments/README.md#updateaudiencesegment) - Update Audience Segment
- [`authenticationOauth2Authorize`](docs/sdks/authentication/README.md#oauth2authorize) - Get Authorization Code
- [`authenticationOauth2Token`](docs/sdks/authentication/README.md#oauth2token) - Get Token
- [`authenticationValidateToken`](docs/sdks/authentication/README.md#validatetoken) - Validate Token
- [`badgePrinterPoolsGetBadgePrinterPool`](docs/sdks/badgeprinterpools/README.md#getbadgeprinterpool) - Get Badge Printer Pool
- [`badgePrinterPoolsGetBadgePrinterPools`](docs/sdks/badgeprinterpools/README.md#getbadgeprinterpools) - List Badge Printer Pools
- [`badgePrintJobCreateBadgePrintJob`](docs/sdks/badgeprintjob/README.md#createbadgeprintjob) - Create Badge Print Job
- [`badgePrintJobGetBadgePrintJob`](docs/sdks/badgeprintjob/README.md#getbadgeprintjob) - Get Badge Print Job
- [`badgePrintJobGetEventBadgePrintJobs`](docs/sdks/badgeprintjob/README.md#geteventbadgeprintjobs) - List Badge Print Jobs
- [`budgetCardsCreateCardTransaction`](docs/sdks/budgetcards/README.md#createcardtransaction) - Create Card Transaction
- [`budgetCardsDeleteCardTransaction`](docs/sdks/budgetcards/README.md#deletecardtransaction) - Delete Card Transaction
- [`budgetCardsGetCards`](docs/sdks/budgetcards/README.md#getcards) - List Cards
- [`budgetCardsGetCardTransactions`](docs/sdks/budgetcards/README.md#getcardtransactions) - List Card Transactions
- [`budgetCardsUpdateCardTransaction`](docs/sdks/budgetcards/README.md#updatecardtransaction) - Update Card Transaction
- [`budgetPaymentsAttachInvoiceToPayment`](docs/sdks/budgetpayments/README.md#attachinvoicetopayment) - Assign Invoice To Payment
- [`budgetPaymentsCreatePayment`](docs/sdks/budgetpayments/README.md#createpayment) - Create Budget Payment
- [`budgetPaymentsDeletePayment`](docs/sdks/budgetpayments/README.md#deletepayment) - Delete Budget Payment
- [`budgetPaymentsGetPayments`](docs/sdks/budgetpayments/README.md#getpayments) - List Budget Payments
- [`budgetPaymentsUpdatePayment`](docs/sdks/budgetpayments/README.md#updatepayment) - Update Budget Payment
- [`budgetsAnswerBudgetCustomField`](docs/sdks/budgets/README.md#answerbudgetcustomfield) - Update Custom Field Answers
- [`budgetsCreateBudgetItem`](docs/sdks/budgets/README.md#createbudgetitem) - Create Budget Item
- [`budgetsCreateCurrencyConversionRate`](docs/sdks/budgets/README.md#createcurrencyconversionrate) - Create Conversion Rate
- [`budgetsDeleteBudgetAllocations`](docs/sdks/budgets/README.md#deletebudgetallocations) - Delete Budget Allocations
- [`budgetsDeleteCurrencyConversionRate`](docs/sdks/budgets/README.md#deletecurrencyconversionrate) - Delete Conversion Rate
- [`budgetsGetAccountBudgetItems`](docs/sdks/budgets/README.md#getaccountbudgetitems) - List Budget Items
- [`budgetsGetAccountVendors`](docs/sdks/budgets/README.md#getaccountvendors) - List Account Vendors
- [`budgetsGetBudgetAllocations`](docs/sdks/budgets/README.md#getbudgetallocations) - List Budget Allocations
- [`budgetsGetBudgetItems`](docs/sdks/budgets/README.md#getbudgetitems) - List Event Budget Items
- [`budgetsGetCurrencyConversionRate`](docs/sdks/budgets/README.md#getcurrencyconversionrate) - List Currency Conversion Rates
- [`budgetsGetEventBudgetTotals`](docs/sdks/budgets/README.md#geteventbudgettotals) - List Budget Totals
- [`budgetsUpdateBudgetAllocations`](docs/sdks/budgets/README.md#updatebudgetallocations) - Update Budget Allocations
- [`budgetsUpdateBudgetItem`](docs/sdks/budgets/README.md#updatebudgetitem) - Update Budget Item
- [`budgetsUpdateCurrencyConversionRate`](docs/sdks/budgets/README.md#updatecurrencyconversionrate) - Update Conversion Rate
- [`bulkCancelBulkJob`](docs/sdks/bulk/README.md#cancelbulkjob) - Cancel Bulk Job
- [`bulkCreateBulkJob`](docs/sdks/bulk/README.md#createbulkjob) - Create Bulk Job
- [`bulkGetBulkJobById`](docs/sdks/bulk/README.md#getbulkjobbyid) - Get Bulk Job
- [`bulkListBulkJobResult`](docs/sdks/bulk/README.md#listbulkjobresult) - List Bulk Job Result
- [`bulkRunBulkJob`](docs/sdks/bulk/README.md#runbulkjob) - Run Bulk Job
- [`bulkUploadBulkJobData`](docs/sdks/bulk/README.md#uploadbulkjobdata) - Upload Bulk Job Data
- [`campaignsGetCampaigns`](docs/sdks/campaigns/README.md#getcampaigns) - List eMarketing Campaigns
- [`campaignsGetEmailTemplates`](docs/sdks/campaigns/README.md#getemailtemplates) - List Email Templates
- [`campaignsGetEmarketingEmailStatus`](docs/sdks/campaigns/README.md#getemarketingemailstatus) - List Emarketing Email Status
- [`campaignsSendEMarketingEmails`](docs/sdks/campaigns/README.md#sendemarketingemails) - Send Email To Recipients
- [`cardTokensCreateCardTokens`](docs/sdks/cardtokens/README.md#createcardtokens) - Create a Credit Card Token
- [`complianceFilterCommunicationLogMessages`](docs/sdks/compliance/README.md#filtercommunicationlogmessages) - List Communication Messages
- [`complianceGetCommunicationLogMessages`](docs/sdks/compliance/README.md#getcommunicationlogmessages) - List Communication Messages
- [`complianceGetConfiguration`](docs/sdks/compliance/README.md#getconfiguration) - Get Communication Config
- [`complianceUpdateConfiguration`](docs/sdks/compliance/README.md#updateconfiguration) - Update Communication Config
- [`contactsAddContactToContactGroup`](docs/sdks/contacts/README.md#addcontacttocontactgroup) - Add Contact To Group
- [`contactsAssignContactProfileImage`](docs/sdks/contacts/README.md#assigncontactprofileimage) - Assign Contact Profile Picture
- [`contactsCreateContactGroup`](docs/sdks/contacts/README.md#createcontactgroup) - Create Contact Group
- [`contactsCreateContactRelationship`](docs/sdks/contacts/README.md#createcontactrelationship) - Add Contact Relationship
- [`contactsCreateContacts`](docs/sdks/contacts/README.md#createcontacts) - Create Contacts
- [`contactsDeleteContactById`](docs/sdks/contacts/README.md#deletecontactbyid) - Delete Contact
- [`contactsDeleteContactGroup`](docs/sdks/contacts/README.md#deletecontactgroup) - Delete Contact Group
- [`contactsDeleteContactProfileImage`](docs/sdks/contacts/README.md#deletecontactprofileimage) - Delete Contact Profile Picture
- [`contactsDeleteContactRelationship`](docs/sdks/contacts/README.md#deletecontactrelationship) - Delete Contact Relationship
- [`contactsGetChangeHistoryForASpecificContact`](docs/sdks/contacts/README.md#getchangehistoryforaspecificcontact) - Get Contact Change History
- [`contactsGetContactById`](docs/sdks/contacts/README.md#getcontactbyid) - Get Contact
- [`contactsGetContactGroupById`](docs/sdks/contacts/README.md#getcontactgroupbyid) - Get Contact Group
- [`contactsGetContactIdsByContactGroup`](docs/sdks/contacts/README.md#getcontactidsbycontactgroup) - Get Ids in Contact Group
- [`contactsGetContactObfuscationStatusById`](docs/sdks/contacts/README.md#getcontactobfuscationstatusbyid) - Get Obfuscation Status
- [`contactsGetContactRelationshipsById`](docs/sdks/contacts/README.md#getcontactrelationshipsbyid) - Get Related Contact Ids
- [`contactsListContactGroups`](docs/sdks/contacts/README.md#listcontactgroups) - List Contact Groups
- [`contactsListContacts`](docs/sdks/contacts/README.md#listcontacts) - List Contacts
- [`contactsListContactsPostFilters`](docs/sdks/contacts/README.md#listcontactspostfilters) - List Contacts
- [`contactsListContactTypes`](docs/sdks/contacts/README.md#listcontacttypes) - List Contact Types
- [`contactsMergeContacts`](docs/sdks/contacts/README.md#mergecontacts) - Merge Contacts
- [`contactsObfuscateContactById`](docs/sdks/contacts/README.md#obfuscatecontactbyid) - Obfuscate a Contact
- [`contactsPatchContactById`](docs/sdks/contacts/README.md#patchcontactbyid) - Patch Contact
- [`contactsPatchContacts`](docs/sdks/contacts/README.md#patchcontacts) - Patch Contacts
- [`contactsRemoveContactFromContactGroup`](docs/sdks/contacts/README.md#removecontactfromcontactgroup) - Remove Contact From Group
- [`contactsUpdateContactById`](docs/sdks/contacts/README.md#updatecontactbyid) - Update Contact
- [`contactsUpdateContactCustomFieldAnswers`](docs/sdks/contacts/README.md#updatecontactcustomfieldanswers) - Update Custom Field Answers
- [`contactsUpdateContactGroup`](docs/sdks/contacts/README.md#updatecontactgroup) - Update Contact Group
- [`contactsUpdateContacts`](docs/sdks/contacts/README.md#updatecontacts) - Update Contacts
- [`customFieldsCreateCustomField`](docs/sdks/customfields/README.md#createcustomfield) - Create Custom Field
- [`customFieldsCreateCustomFieldTranslation`](docs/sdks/customfields/README.md#createcustomfieldtranslation) - Create Custom Fld. Translation
- [`customFieldsGetCustomField`](docs/sdks/customfields/README.md#getcustomfield) - Get Custom Field
- [`customFieldsListCustomFields`](docs/sdks/customfields/README.md#listcustomfields) - List Custom Fields
- [`customFieldsUpdateCustomField`](docs/sdks/customfields/README.md#updatecustomfield) - Update Custom Field
- [`customFieldsUpdateCustomFieldAdvancedLogic`](docs/sdks/customfields/README.md#updatecustomfieldadvancedlogic) - Update Advanced Logic
- [`customFieldsUpdateCustomFieldTranslation`](docs/sdks/customfields/README.md#updatecustomfieldtranslation) - Update Custom Fld. Translation
- [`discountsCreateEventDiscount`](docs/sdks/discounts/README.md#createeventdiscount) - Create Event Discount
- [`discountsLinkAgendaItemToDiscount`](docs/sdks/discounts/README.md#linkagendaitemtodiscount) - Link Agenda Item to Discount
- [`discountsListDiscountedAgendaItems`](docs/sdks/discounts/README.md#listdiscountedagendaitems) - List Discounted Agenda Items
- [`discountsListEventDiscounts`](docs/sdks/discounts/README.md#listeventdiscounts) - List Event Discounts
- [`discountsUnlinkAgendaItemFromDiscount`](docs/sdks/discounts/README.md#unlinkagendaitemfromdiscount) - Unlink Agenda Item Discount
- [`discountsUpdateEventDiscount`](docs/sdks/discounts/README.md#updateeventdiscount) - Update Event Discount
- [`emailsGetBounceDetails`](docs/sdks/emails/README.md#getbouncedetails) - List Email Bounces
- [`emailsGetEmailsHistory`](docs/sdks/emails/README.md#getemailshistory) - Get Emails History Data
- [`eventCreditsGetAttendeeCredits`](docs/sdks/eventcredits/README.md#getattendeecredits) - List Attendee Event Credits
- [`eventFeaturesGetEventFeatures`](docs/sdks/eventfeatures/README.md#geteventfeatures) - List Event Features
- [`eventFeaturesLaunchEventFeatures`](docs/sdks/eventfeatures/README.md#launcheventfeatures) - Launch Event Feature
- [`eventFeaturesListEventWeblinks`](docs/sdks/eventfeatures/README.md#listeventweblinks) - List Event Weblinks
- [`eventFeaturesUpdateEventFeatures`](docs/sdks/eventfeatures/README.md#updateeventfeatures) - Update Event Feature
- [`eventRoleCreateEventRoleAssignment`](docs/sdks/eventrole/README.md#createeventroleassignment) - Assign Event Role
- [`eventRoleDeleteEventRoleAssignment`](docs/sdks/eventrole/README.md#deleteeventroleassignment) - Unassign Event Role
- [`eventRoleListEventRoleAssignment`](docs/sdks/eventrole/README.md#listeventroleassignment) - List Event Role Assignments
- [`eventsAnswerEventCustomField`](docs/sdks/events/README.md#answereventcustomfield) - Event Custom Field Answers
- [`eventsAssociateDiscountCodeToOrderItem`](docs/sdks/events/README.md#associatediscountcodetoorderitem) - Assign Discount to Order Item
- [`eventsAssociateEventUserGroup`](docs/sdks/events/README.md#associateeventusergroup) - Associate User Group to Event
- [`eventsCopyEvent`](docs/sdks/events/README.md#copyevent) - Copy Event
- [`eventsCreateEventAsync`](docs/sdks/events/README.md#createeventasync) - Create Event Async
- [`eventsCreateSessionEnrollment`](docs/sdks/events/README.md#createsessionenrollment) - Create Session Registration
- [`eventsDeleteEventCheckIn`](docs/sdks/events/README.md#deleteeventcheckin) - Remove Check-In
- [`eventsDeleteSessionAttendance`](docs/sdks/events/README.md#deletesessionattendance) - Del Session Check-in
- [`eventsDeleteSessionEnrollment`](docs/sdks/events/README.md#deletesessionenrollment) - Delete Session Registration
- [`eventsDisassociateEventUserGroup`](docs/sdks/events/README.md#disassociateeventusergroup) - Disassociate Group from Event
- [`eventsEventCheckIn`](docs/sdks/events/README.md#eventcheckin) - Event Check-In
- [`eventsGetChoicesForQuestion`](docs/sdks/events/README.md#getchoicesforquestion) - Get Question Choices
- [`eventsGetEventAsyncStatus`](docs/sdks/events/README.md#geteventasyncstatus) - Get Event Async Status
- [`eventsGetEventById`](docs/sdks/events/README.md#geteventbyid) - Get Event
- [`eventsGetEventCopyStatus`](docs/sdks/events/README.md#geteventcopystatus) - Get Event Copy Status
- [`eventsGetEventEmailStatus`](docs/sdks/events/README.md#geteventemailstatus) - List Event Email Status
- [`eventsGetEventPlanningDocuments`](docs/sdks/events/README.md#geteventplanningdocuments) - List Event Planning Documents
- [`eventsGetEventQuestions`](docs/sdks/events/README.md#geteventquestions) - List Event Questions
- [`eventsGetEvents`](docs/sdks/events/README.md#getevents) - List Events
- [`eventsGetEventsPostFilters`](docs/sdks/events/README.md#geteventspostfilters) - List Events
- [`eventsGetInvitationList`](docs/sdks/events/README.md#getinvitationlist) - List Invitation Lists
- [`eventsGetOrderItems`](docs/sdks/events/README.md#getorderitems) - List Order Items
- [`eventsGetOrders`](docs/sdks/events/README.md#getorders) - List Orders
- [`eventsGetTransactionItems`](docs/sdks/events/README.md#gettransactionitems) - List Transaction Items
- [`eventsGetTransactions`](docs/sdks/events/README.md#gettransactions) - List Transactions
- [`eventsListAdmissionItems`](docs/sdks/events/README.md#listadmissionitems) - List Admission Items
- [`eventsListAdmissionItemsPostFilters`](docs/sdks/events/README.md#listadmissionitemspostfilters) - List Admission Items
- [`eventsListDonationItems`](docs/sdks/events/README.md#listdonationitems) - List Donation Items
- [`eventsListDonationItemsPostFilter`](docs/sdks/events/README.md#listdonationitemspostfilter) - List Donation Items
- [`eventsListEventEmails`](docs/sdks/events/README.md#listeventemails) - List Event Emails
- [`eventsListEventUserGroups`](docs/sdks/events/README.md#listeventusergroups) - List Event User Groups
- [`eventsListEventVoucherAttendees`](docs/sdks/events/README.md#listeventvoucherattendees) - List Voucher Attendees
- [`eventsListEventVouchers`](docs/sdks/events/README.md#listeventvouchers) - List Event Vouchers
- [`eventsListEventVouchersPostFilter`](docs/sdks/events/README.md#listeventvoucherspostfilter) - List Event Vouchers (Filter)
- [`eventsListFeeItems`](docs/sdks/events/README.md#listfeeitems) - List Fee Items
- [`eventsListMembershipItems`](docs/sdks/events/README.md#listmembershipitems) - List Membership Items
- [`eventsListMembershipItemsPostFilter`](docs/sdks/events/README.md#listmembershipitemspostfilter) - List Membership Items
- [`eventsListQuantityItems`](docs/sdks/events/README.md#listquantityitems) - List Quantity Items
- [`eventsListQuantityItemsPostFilter`](docs/sdks/events/README.md#listquantityitemspostfilter) - List Quantity Items
- [`eventsListRegistrationPaths`](docs/sdks/events/README.md#listregistrationpaths) - List Registration Paths
- [`eventsListRegistrationTypes`](docs/sdks/events/README.md#listregistrationtypes) - List Registration Types
- [`eventsListSessionsAttendance`](docs/sdks/events/README.md#listsessionsattendance) - Session Attendance
- [`eventsListSessionsEnrollment`](docs/sdks/events/README.md#listsessionsenrollment) - List Session Registrants
- [`eventsListSessionsEnrollmentPostFilter`](docs/sdks/events/README.md#listsessionsenrollmentpostfilter) - List Session Registrants
- [`eventsListTaxes`](docs/sdks/events/README.md#listtaxes) - List Taxes
- [`eventsPlusHubGetHubMembers`](docs/sdks/eventsplushub/README.md#gethubmembers) - Get Events+ Hub Members
- [`eventsPlusHubListHubs`](docs/sdks/eventsplushub/README.md#listhubs) - List Events+ Hubs
- [`eventsPostTransactions`](docs/sdks/events/README.md#posttransactions) - Create Transaction
- [`eventsSendEventEmails`](docs/sdks/events/README.md#sendeventemails) - Send Email To Attendees
- [`eventsSessionCheckIn`](docs/sdks/events/README.md#sessioncheckin) - Session Check-In
- [`eventsUpdateEvent`](docs/sdks/events/README.md#updateevent) - Update Event
- [`eventsUpdateQuantityItemRegistrationForAttendee`](docs/sdks/events/README.md#updatequantityitemregistrationforattendee) - Update Quantity Item
- [`eventsUpdateRegistrationType`](docs/sdks/events/README.md#updateregistrationtype) - Update Event Registration Type
- [`eventsUpdateSessionCheckIn`](docs/sdks/events/README.md#updatesessioncheckin) - Update Session Check-In
- [`eventTravelGetAirActualDetail`](docs/sdks/eventtravel/README.md#getairactualdetail) - Get Air Actual
- [`eventTravelGetAirRequests`](docs/sdks/eventtravel/README.md#getairrequests) - Get Air Requests
- [`eventTravelGetAlternateTravelAnswers`](docs/sdks/eventtravel/README.md#getalternatetravelanswers) - Get Alternate Travel Answers
- [`eventTravelGetHotelRequests`](docs/sdks/eventtravel/README.md#gethotelrequests) - Get Hotel Requests
- [`eventTravelGetHousingReservationRequests`](docs/sdks/eventtravel/README.md#gethousingreservationrequests) - Get Housing Requests
- [`exhibitorAddExhibitorToExhibitorCategory`](docs/sdks/exhibitor/README.md#addexhibitortoexhibitorcategory) - Assign Exhibitor to Category
- [`exhibitorContentCreateExhibitorWeblink`](docs/sdks/exhibitorcontent/README.md#createexhibitorweblink) - Create Exhibitor Weblink
- [`exhibitorContentDeleteExhibitorWeblink`](docs/sdks/exhibitorcontent/README.md#deleteexhibitorweblink) - Delete Exhibitor Weblink
- [`exhibitorContentDisassociateExhibitorFile`](docs/sdks/exhibitorcontent/README.md#disassociateexhibitorfile) - Disassociate Exhibitor File
- [`exhibitorContentGetExhibitorFile`](docs/sdks/exhibitorcontent/README.md#getexhibitorfile) - Get Exhibitor File
- [`exhibitorContentGetExhibitorWeblink`](docs/sdks/exhibitorcontent/README.md#getexhibitorweblink) - Get Exhibitor Weblink
- [`exhibitorContentListExhibitorFiles`](docs/sdks/exhibitorcontent/README.md#listexhibitorfiles) - List Exhibitor Files
- [`exhibitorContentListExhibitorWeblinks`](docs/sdks/exhibitorcontent/README.md#listexhibitorweblinks) - List Exhibitor Weblinks
- [`exhibitorContentUpdateExhibitorFile`](docs/sdks/exhibitorcontent/README.md#updateexhibitorfile) - Associate Exhibitor File
- [`exhibitorContentUpdateExhibitorWeblink`](docs/sdks/exhibitorcontent/README.md#updateexhibitorweblink) - Update Exhibitor Weblink
- [`exhibitorCreateExhibitor`](docs/sdks/exhibitor/README.md#createexhibitor) - Create Exhibitor
- [`exhibitorCreateExhibitorCategory`](docs/sdks/exhibitor/README.md#createexhibitorcategory) - Create Exhibitor Category
- [`exhibitorDeleteExhibitor`](docs/sdks/exhibitor/README.md#deleteexhibitor) - Delete Exhibitor
- [`exhibitorDeleteExhibitorBanner`](docs/sdks/exhibitor/README.md#deleteexhibitorbanner) - Delete Exhibitor Banner Image
- [`exhibitorDeleteExhibitorCategory`](docs/sdks/exhibitor/README.md#deleteexhibitorcategory) - Delete Exhibitor Category
- [`exhibitorDeleteExhibitorCategoryImage`](docs/sdks/exhibitor/README.md#deleteexhibitorcategoryimage) - Delete Banner from Category
- [`exhibitorDeleteExhibitorLogo`](docs/sdks/exhibitor/README.md#deleteexhibitorlogo) - Delete Exhibitor Logo Image
- [`exhibitorDeleteRegistrationPack`](docs/sdks/exhibitor/README.md#deleteregistrationpack) - Delete Registration Pack
- [`exhibitorGetExhibitor`](docs/sdks/exhibitor/README.md#getexhibitor) - Get Exhibitor
- [`exhibitorGetExhibitorAnswers`](docs/sdks/exhibitor/README.md#getexhibitoranswers) - List Exhibitor Answers
- [`exhibitorGetExhibitorCategories`](docs/sdks/exhibitor/README.md#getexhibitorcategories) - List Exhibitor Categories
- [`exhibitorGetExhibitorQuestions`](docs/sdks/exhibitor/README.md#getexhibitorquestions) - List Exhibitor Questions
- [`exhibitorGetExhibitorRegistrationPacks`](docs/sdks/exhibitor/README.md#getexhibitorregistrationpacks) - List Registration Packs
- [`exhibitorGetExhibitors`](docs/sdks/exhibitor/README.md#getexhibitors) - List Exhibitors
- [`exhibitorGetLeadQualificationQuestions`](docs/sdks/exhibitor/README.md#getleadqualificationquestions) - List Qualification Questions
- [`exhibitorGetRegistrationPack`](docs/sdks/exhibitor/README.md#getregistrationpack) - Get Registration Pack
- [`exhibitorGetSponsorshipLevel`](docs/sdks/exhibitor/README.md#getsponsorshiplevel) - Get Sponsorship Level
- [`exhibitorGetSponsorshipLevels`](docs/sdks/exhibitor/README.md#getsponsorshiplevels) - List Sponsorship Levels
- [`exhibitorListExhibitorCategories`](docs/sdks/exhibitor/README.md#listexhibitorcategories) - List Exhibitor's Categories
- [`exhibitorListExhibitors`](docs/sdks/exhibitor/README.md#listexhibitors) - List Category's Exhibitors
- [`exhibitorPostRegistrationPack`](docs/sdks/exhibitor/README.md#postregistrationpack) - Create Registration Pack
- [`exhibitorRemoveExhibitorFromExhibitorCategory`](docs/sdks/exhibitor/README.md#removeexhibitorfromexhibitorcategory) - Delete Exhibitor from Category
- [`exhibitorTeamAssociateBoothStaff`](docs/sdks/exhibitorteam/README.md#associateboothstaff) - Create Booth Staff
- [`exhibitorTeamDeleteBoothStaff`](docs/sdks/exhibitorteam/README.md#deleteboothstaff) - Delete Booth Staff Member
- [`exhibitorTeamGetBoothStaff`](docs/sdks/exhibitorteam/README.md#getboothstaff) - Get Booth Staff Member
- [`exhibitorTeamGetExhibitorAdmin`](docs/sdks/exhibitorteam/README.md#getexhibitoradmin) - Get Exhibitor Admin
- [`exhibitorTeamListBoothStaff`](docs/sdks/exhibitorteam/README.md#listboothstaff) - List Booth Staff
- [`exhibitorTeamListExhibitorAdmins`](docs/sdks/exhibitorteam/README.md#listexhibitoradmins) - List Exhibitor Admins
- [`exhibitorTeamPostExhibitorAdmin`](docs/sdks/exhibitorteam/README.md#postexhibitoradmin) - Create Exhibitor Admin
- [`exhibitorTeamUpdateExhibitorAdmin`](docs/sdks/exhibitorteam/README.md#updateexhibitoradmin) - Update Exhibitor Admin
- [`exhibitorUpdateExhibitor`](docs/sdks/exhibitor/README.md#updateexhibitor) - Update Exhibitor
- [`exhibitorUpdateExhibitorAnswers`](docs/sdks/exhibitor/README.md#updateexhibitoranswers) - Update Exhibitor Answers
- [`exhibitorUpdateExhibitorBanner`](docs/sdks/exhibitor/README.md#updateexhibitorbanner) - Assign Exhibitor Banner Image
- [`exhibitorUpdateExhibitorCategory`](docs/sdks/exhibitor/README.md#updateexhibitorcategory) - Update Exhibitor Category
- [`exhibitorUpdateExhibitorCategoryBanner`](docs/sdks/exhibitor/README.md#updateexhibitorcategorybanner) - Assign Banner to Category
- [`exhibitorUpdateExhibitorLogo`](docs/sdks/exhibitor/README.md#updateexhibitorlogo) - Assign Exhibitor Logo Image
- [`exhibitorUpdateRegistrationPack`](docs/sdks/exhibitor/README.md#updateregistrationpack) - Update Registration Pack
- [`fileGetFile`](docs/sdks/file/README.md#getfile) - Get File Location
- [`fileUploadFile`](docs/sdks/file/README.md#uploadfile) - Upload File
- [`hooksCreateContactHook`](docs/sdks/hooks/README.md#createcontacthook) - Create Contact Hook
- [`hooksDeleteContactHook`](docs/sdks/hooks/README.md#deletecontacthook) - Delete Contact Hook
- [`hooksListContactHooks`](docs/sdks/hooks/README.md#listcontacthooks) - List Contact Hooks
- [`hooksUpdateContactHook`](docs/sdks/hooks/README.md#updatecontacthook) - Update Contact Hook
- [`housingCancelReservation`](docs/sdks/housing/README.md#cancelreservation) - Cancel Reservation
- [`housingCancelReservationRequest`](docs/sdks/housing/README.md#cancelreservationrequest) - Cancel Reservation Request
- [`housingCreateConnection`](docs/sdks/housing/README.md#createconnection) - Create Connection
- [`housingCreateReservation`](docs/sdks/housing/README.md#createreservation) - Create Reservation
- [`housingCreateReservationRequest`](docs/sdks/housing/README.md#createreservationrequest) - Create Reservation Request
- [`housingGetHousingEventHotel`](docs/sdks/housing/README.md#gethousingeventhotel) - Get Housing Event Hotel
- [`housingGetHousingEventHotelAvailability`](docs/sdks/housing/README.md#gethousingeventhotelavailability) - Get Event Hotel Availability
- [`housingGetHousingEventHotels`](docs/sdks/housing/README.md#gethousingeventhotels) - Get Housing Event Hotels
- [`housingGetHousingEventInfo`](docs/sdks/housing/README.md#gethousingeventinfo) - Get Housing Event Info
- [`housingGetHousingEventInventory`](docs/sdks/housing/README.md#gethousingeventinventory) - Get Housing Event Inventory
- [`housingGetHousingEventReservations`](docs/sdks/housing/README.md#gethousingeventreservations) - Get Housing Event Reservations
- [`housingGetHousingEventRoomTypes`](docs/sdks/housing/README.md#gethousingeventroomtypes) - Get Housing Event Room Types
- [`housingGetHousingEventsSummaries`](docs/sdks/housing/README.md#gethousingeventssummaries) - Get Housing Events Summaries
- [`housingGetReservation`](docs/sdks/housing/README.md#getreservation) - Get Reservation
- [`housingGetReservationRequest`](docs/sdks/housing/README.md#getreservationrequest) - Get Reservation Request
- [`housingGetRoomTypeDetails`](docs/sdks/housing/README.md#getroomtypedetails) - Get Room Type Details
- [`housingGetRoomTypeInventory`](docs/sdks/housing/README.md#getroomtypeinventory) - Get Room Type Inventory
- [`housingHotelsUpdateHotelRoomRates`](docs/sdks/housinghotels/README.md#updatehotelroomrates) - Update Hotel Room Rates
- [`housingLinkReservation`](docs/sdks/housing/README.md#linkreservation) - Link Reservation
- [`housingUnlinkReservation`](docs/sdks/housing/README.md#unlinkreservation) - Unlink Reservation
- [`housingUpdateReservationRequest`](docs/sdks/housing/README.md#updatereservationrequest) - Update Reservation Request
- [`housingUpdateReservationSync`](docs/sdks/housing/README.md#updatereservationsync) - Update Reservation
- [`leadsGetLeadQualificationAnswers`](docs/sdks/leads/README.md#getleadqualificationanswers) - List Qualification Answers
- [`leadsGetLeads`](docs/sdks/leads/README.md#getleads) - List Leads
- [`leadsGetLeadsPostFiltersData`](docs/sdks/leads/README.md#getleadspostfiltersdata) - List Leads
- [`meetingRequestCreateMeetingRequest`](docs/sdks/meetingrequest/README.md#createmeetingrequest) - Create MR (Bulk)
- [`meetingRequestGetMeetingRequestByEventId`](docs/sdks/meetingrequest/README.md#getmeetingrequestbyeventid) - Get MR by Event ID
- [`meetingRequestGetMeetingRequestById`](docs/sdks/meetingrequest/README.md#getmeetingrequestbyid) - Get MR
- [`meetingRequestGetMRFById`](docs/sdks/meetingrequest/README.md#getmrfbyid) - Get MR Form
- [`meetingRequestListMeetingRequest`](docs/sdks/meetingrequest/README.md#listmeetingrequest) - List MR
- [`meetingRequestListMeetingRequestDocuments`](docs/sdks/meetingrequest/README.md#listmeetingrequestdocuments) - List MR Documents
- [`meetingRequestListMRF`](docs/sdks/meetingrequest/README.md#listmrf) - List MR Forms
- [`meetingRequestUpdateMeetingRequest`](docs/sdks/meetingrequest/README.md#updatemeetingrequest) - Update MR (Bulk)
- [`ordersGetAccountOrderById`](docs/sdks/orders/README.md#getaccountorderbyid) - Get Order
- [`ordersGetAccountOrderItem`](docs/sdks/orders/README.md#getaccountorderitem) - Get Order Item
- [`ordersGetAccountOrderItemsByOrderId`](docs/sdks/orders/README.md#getaccountorderitemsbyorderid) - List Account Order Items
- [`ordersGetAccountOrders`](docs/sdks/orders/README.md#getaccountorders) - List Account Orders
- [`processFormListProcessFormSubmission`](docs/sdks/processform/README.md#listprocessformsubmission) - List Process Form Submissions
- [`proposalDraftCreateProposalDraft`](docs/sdks/proposaldraft/README.md#createproposaldraft) - Beta - Create Proposal Draft
- [`rfpAdditionalDetailsCreateRFPPastEvent`](docs/sdks/rfpadditionaldetails/README.md#createrfppastevent) - Create RFP Past Event
- [`rfpAdditionalDetailsDeleteRFPPastEvent`](docs/sdks/rfpadditionaldetails/README.md#deleterfppastevent) - Delete RFP Past Event
- [`rfpAdditionalDetailsGetRFPPastEvent`](docs/sdks/rfpadditionaldetails/README.md#getrfppastevent) - Get RFP Past Event
- [`rfpAdditionalDetailsListRFPPastEvents`](docs/sdks/rfpadditionaldetails/README.md#listrfppastevents) - List RFP Past Events
- [`rfpAdditionalDetailsUpdateRFPPastEvent`](docs/sdks/rfpadditionaldetails/README.md#updaterfppastevent) - Update RFP Past Event
- [`rfpManagementCreateRFP`](docs/sdks/rfpmanagement/README.md#createrfp) - Create RFP
- [`rfpManagementGetRFP`](docs/sdks/rfpmanagement/README.md#getrfp) - Get RFP
- [`rfpManagementGetRFPLeadSource`](docs/sdks/rfpmanagement/README.md#getrfpleadsource) - Get RFP Lead Source
- [`rfpManagementGetRFPLeadSourceSection`](docs/sdks/rfpmanagement/README.md#getrfpleadsourcesection) - Get RFP Lead Source Section
- [`rfpManagementSubmitRFP`](docs/sdks/rfpmanagement/README.md#submitrfp) - Submit RFP
- [`rfpManagementUpdateRFP`](docs/sdks/rfpmanagement/README.md#updaterfp) - Update RFP
- [`rfpRequirementsAssociateRFPInternalDocument`](docs/sdks/rfprequirements/README.md#associaterfpinternaldocument) - Associate Internal Document
- [`rfpRequirementsCreateRFPAgendaItem`](docs/sdks/rfprequirements/README.md#createrfpagendaitem) - Create RFP Agenda Item
- [`rfpRequirementsCreateRFPAttachment`](docs/sdks/rfprequirements/README.md#createrfpattachment) - Create RFP Attachment
- [`rfpRequirementsCreateRFPQuestion`](docs/sdks/rfprequirements/README.md#createrfpquestion) - Create RFP Question
- [`rfpRequirementsDeleteRFPAgendaItem`](docs/sdks/rfprequirements/README.md#deleterfpagendaitem) - Delete RFP Agenda Item
- [`rfpRequirementsDeleteRFPAttachment`](docs/sdks/rfprequirements/README.md#deleterfpattachment) - Delete RFP Attachment
- [`rfpRequirementsDeleteRFPQuestion`](docs/sdks/rfprequirements/README.md#deleterfpquestion) - Delete RFP Question
- [`rfpRequirementsDisassociateRFPInternalDocument`](docs/sdks/rfprequirements/README.md#disassociaterfpinternaldocument) - Disassociate Internal Document
- [`rfpRequirementsGetRFPAgendaItem`](docs/sdks/rfprequirements/README.md#getrfpagendaitem) - Get RFP Agenda Item
- [`rfpRequirementsGetRFPAttachment`](docs/sdks/rfprequirements/README.md#getrfpattachment) - Get RFP Attachment
- [`rfpRequirementsGetRFPCustomFieldAnswers`](docs/sdks/rfprequirements/README.md#getrfpcustomfieldanswers) - Get RFP Custom Field Answers
- [`rfpRequirementsGetRFPGuestRooms`](docs/sdks/rfprequirements/README.md#getrfpguestrooms) - Get RFP Guest Rooms
- [`rfpRequirementsGetRFPInternalDocument`](docs/sdks/rfprequirements/README.md#getrfpinternaldocument) - Get RFP Internal Document
- [`rfpRequirementsGetRFPQuestion`](docs/sdks/rfprequirements/README.md#getrfpquestion) - Get RFP Question
- [`rfpRequirementsListRFPAgendaItems`](docs/sdks/rfprequirements/README.md#listrfpagendaitems) - List RFP Agenda Items
- [`rfpRequirementsListRFPAgendaItemSchedules`](docs/sdks/rfprequirements/README.md#listrfpagendaitemschedules) - List RFP Agenda Item Schedules
- [`rfpRequirementsListRFPAttachments`](docs/sdks/rfprequirements/README.md#listrfpattachments) - List RFP Attachments
- [`rfpRequirementsListRFPCustomFields`](docs/sdks/rfprequirements/README.md#listrfpcustomfields) - List RFP Custom Field Answers
- [`rfpRequirementsListRFPInternalDocuments`](docs/sdks/rfprequirements/README.md#listrfpinternaldocuments) - List RFP Internal Documents
- [`rfpRequirementsListRFPQuestions`](docs/sdks/rfprequirements/README.md#listrfpquestions) - List RFP Questions
- [`rfpRequirementsUpdateRFPAgendaItem`](docs/sdks/rfprequirements/README.md#updaterfpagendaitem) - Update RFP Agenda Item
- [`rfpRequirementsUpdateRFPCustomFieldAnswers`](docs/sdks/rfprequirements/README.md#updaterfpcustomfieldanswers) - Update Custom Field Answers
- [`rfpRequirementsUpdateRFPGuestRooms`](docs/sdks/rfprequirements/README.md#updaterfpguestrooms) - Update RFP Guest Rooms
- [`rfpRequirementsUpdateRFPQuestion`](docs/sdks/rfprequirements/README.md#updaterfpquestion) - Update RFP Question
- [`rfpSuppliersAssociateRFPSupplier`](docs/sdks/rfpsuppliers/README.md#associaterfpsupplier) - Associate Supplier to RFP
- [`rfpSuppliersDisassociateRFPSupplier`](docs/sdks/rfpsuppliers/README.md#disassociaterfpsupplier) - Disassociate RFP Supplier
- [`rfpSuppliersGetRFPSupplier`](docs/sdks/rfpsuppliers/README.md#getrfpsupplier) - Get RFP Supplier
- [`rfpSuppliersGetRFPSuppliers`](docs/sdks/rfpsuppliers/README.md#getrfpsuppliers) - List RFP Suppliers
- [`rfpSuppliersListRFPRecipientsHistory`](docs/sdks/rfpsuppliers/README.md#listrfprecipientshistory) - List RFP Recipients History
- [`seatingGetEventTableAssignments`](docs/sdks/seating/README.md#geteventtableassignments) - List All Seating Assignments
- [`seatingGetSeat`](docs/sdks/seating/README.md#getseat) - Get Seat
- [`seatingGetSeating`](docs/sdks/seating/README.md#getseating) - Get Seating
- [`seatingGetTable`](docs/sdks/seating/README.md#gettable) - Get Table
- [`seatingGetTableAssignment`](docs/sdks/seating/README.md#gettableassignment) - List Seating Assignments
- [`seatingListSeating`](docs/sdks/seating/README.md#listseating) - List Seating
- [`seatingListSeats`](docs/sdks/seating/README.md#listseats) - List Seats
- [`seatingListTables`](docs/sdks/seating/README.md#listtables) - List Tables
- [`sessionsAddSessionDoc`](docs/sdks/sessions/README.md#addsessiondoc) - Add Document To Session
- [`sessionsAddSessionLocation`](docs/sdks/sessions/README.md#addsessionlocation) - Add Session Location
- [`sessionsAddSpeakerToSession`](docs/sdks/sessions/README.md#addspeakertosession) - Assign Speaker to Session
- [`sessionsCreateProgramItem`](docs/sdks/sessions/README.md#createprogramitem) - Create Program Item
- [`sessionsCreateSession`](docs/sdks/sessions/README.md#createsession) - Create Session
- [`sessionsCreateSessionCategory`](docs/sdks/sessions/README.md#createsessioncategory) - Create Session Category
- [`sessionsDeleteProgramItem`](docs/sdks/sessions/README.md#deleteprogramitem) - Delete Session Program Item
- [`sessionsDeleteProgramItemSessionDocument`](docs/sdks/sessions/README.md#deleteprogramitemsessiondocument) - Delete Program Item Document
- [`sessionsDeleteSession`](docs/sdks/sessions/README.md#deletesession) - Delete Session
- [`sessionsDeleteSessionDocument`](docs/sdks/sessions/README.md#deletesessiondocument) - Delete Document from Session
- [`sessionsFilterProgramItemDocuments`](docs/sdks/sessions/README.md#filterprogramitemdocuments) - Filter Program Item Documents
- [`sessionsGetProgramItemSessionDocument`](docs/sdks/sessions/README.md#getprogramitemsessiondocument) - Get Program Item Document
- [`sessionsGetSessionById`](docs/sdks/sessions/README.md#getsessionbyid) - Get Session
- [`sessionsGetSessionDoc`](docs/sdks/sessions/README.md#getsessiondoc) - Get Session Document
- [`sessionsGetSessionLocation`](docs/sdks/sessions/README.md#getsessionlocation) - List Session Locations
- [`sessionsGetSessionSegments`](docs/sdks/sessions/README.md#getsessionsegments) - Get Session Segments
- [`sessionsListProgramItems`](docs/sdks/sessions/README.md#listprogramitems) - List Program Items
- [`sessionsListProgramItemsPostFilters`](docs/sdks/sessions/README.md#listprogramitemspostfilters) - List Program Items
- [`sessionsListSessionDocs`](docs/sdks/sessions/README.md#listsessiondocs) - List Session Documents
- [`sessionsListSessions`](docs/sdks/sessions/README.md#listsessions) - List Sessions
- [`sessionsListSessionsCategories`](docs/sdks/sessions/README.md#listsessionscategories) - List Session Categories
- [`sessionsListSessionSpeakers`](docs/sdks/sessions/README.md#listsessionspeakers) - List Session's Speakers
- [`sessionsListSessionsPostFilters`](docs/sdks/sessions/README.md#listsessionspostfilters) - List Sessions
- [`sessionsRelateProgramItemToSessionDocument`](docs/sdks/sessions/README.md#relateprogramitemtosessiondocument) - Add Program Item Document
- [`sessionsRemoveSpeakerFromSession`](docs/sdks/sessions/README.md#removespeakerfromsession) - Delete Speaker From Session
- [`sessionsUpdateProgramItem`](docs/sdks/sessions/README.md#updateprogramitem) - Update Program Item
- [`sessionsUpdateSession`](docs/sdks/sessions/README.md#updatesession) - Update Session
- [`sessionsUpdateSessionCustomFieldAnswers`](docs/sdks/sessions/README.md#updatesessioncustomfieldanswers) - Update Custom Field Answers
- [`signaturesGetSignatures`](docs/sdks/signatures/README.md#getsignatures) - List Signatures
- [`speakersAddSpeakerCategory`](docs/sdks/speakers/README.md#addspeakercategory) - Create Speaker Category
- [`speakersAddSpeakerDoc`](docs/sdks/speakers/README.md#addspeakerdoc) - Add Document To Speaker
- [`speakersAssignSpeakerProfileImage`](docs/sdks/speakers/README.md#assignspeakerprofileimage) - Assign Speaker Profile Picture
- [`speakersCreateSessionProgramSpeaker`](docs/sdks/speakers/README.md#createsessionprogramspeaker) - Add Session Program Speaker
- [`speakersCreateSpeaker`](docs/sdks/speakers/README.md#createspeaker) - Create Speaker
- [`speakersDeleteSessionProgramSpeaker`](docs/sdks/speakers/README.md#deletesessionprogramspeaker) - Delete Session Program Speaker
- [`speakersDeleteSpeaker`](docs/sdks/speakers/README.md#deletespeaker) - Delete Speaker
- [`speakersDeleteSpeakerDocument`](docs/sdks/speakers/README.md#deletespeakerdocument) - Delete Document From Speaker
- [`speakersDeleteSpeakerProfileImage`](docs/sdks/speakers/README.md#deletespeakerprofileimage) - Delete Speaker Profile Picture
- [`speakersGetSessionProgramSpeaker`](docs/sdks/speakers/README.md#getsessionprogramspeaker) - Get Session Program Speaker
- [`speakersGetSessionProgramSpeakers`](docs/sdks/speakers/README.md#getsessionprogramspeakers) - Get Session Program Speakers
- [`speakersGetSpeakerDoc`](docs/sdks/speakers/README.md#getspeakerdoc) - Get a document for a speaker
- [`speakersListSessionProgramSpeakersPostFilters`](docs/sdks/speakers/README.md#listsessionprogramspeakerspostfilters) - List Session Program Speakers
- [`speakersListSpeakerDocs`](docs/sdks/speakers/README.md#listspeakerdocs) - List Speaker's Documents
- [`speakersListSpeakers`](docs/sdks/speakers/README.md#listspeakers) - List Speakers
- [`speakersListSpeakersCategories`](docs/sdks/speakers/README.md#listspeakerscategories) - List Speakers Categories
- [`speakersListSpeakerSessions`](docs/sdks/speakers/README.md#listspeakersessions) - List Speaker's Sessions
- [`speakersListSpeakersPostFilter`](docs/sdks/speakers/README.md#listspeakerspostfilter) - List Speakers
- [`speakersUpdateSpeaker`](docs/sdks/speakers/README.md#updatespeaker) - Update Speaker
- [`surveysCreateEventSurveyRespondent`](docs/sdks/surveys/README.md#createeventsurveyrespondent) - Create Event Survey Respondent
- [`surveysCreateEventSurveyResponses`](docs/sdks/surveys/README.md#createeventsurveyresponses) - Create Event Survey Responses
- [`surveysCreateStandardSurveyRespondent`](docs/sdks/surveys/README.md#createstandardsurveyrespondent) - Create Stdl. Survey Respondent
- [`surveysCreateStandardSurveyResponses`](docs/sdks/surveys/README.md#createstandardsurveyresponses) - Create Stdl. Survey Responses
- [`surveysGetAllEventSurveyResponses`](docs/sdks/surveys/README.md#getalleventsurveyresponses) - List All Event Responses
- [`surveysGetEventSurveyQuestions`](docs/sdks/surveys/README.md#geteventsurveyquestions) - List Event Survey Questions
- [`surveysGetEventSurveyRespondents`](docs/sdks/surveys/README.md#geteventsurveyrespondents) - List Event Survey Respondents
- [`surveysGetEventSurveyResponses`](docs/sdks/surveys/README.md#geteventsurveyresponses) - List Event Survey Responses
- [`surveysGetEventSurveys`](docs/sdks/surveys/README.md#geteventsurveys) - List Event Surveys
- [`surveysGetLargeChoices`](docs/sdks/surveys/README.md#getlargechoices) - List Large Choices
- [`surveysGetQuestions`](docs/sdks/surveys/README.md#getquestions) - List Questions
- [`surveysGetRespondents`](docs/sdks/surveys/README.md#getrespondents) - List Respondents
- [`surveysGetResponses`](docs/sdks/surveys/README.md#getresponses) - List Responses
- [`surveysGetStandardSurveyEmailTemplates`](docs/sdks/surveys/README.md#getstandardsurveyemailtemplates) - List Stdl. Survey Email Templ.
- [`surveysGetStandardSurveyQuestions`](docs/sdks/surveys/README.md#getstandardsurveyquestions) - List Stdl. Survey Questions
- [`surveysGetStandardSurveyRespondents`](docs/sdks/surveys/README.md#getstandardsurveyrespondents) - List Stdl. Survey Respondents
- [`surveysGetStandardSurveyResponses`](docs/sdks/surveys/README.md#getstandardsurveyresponses) - List Stdl. Survey Responses
- [`surveysGetStandardSurveys`](docs/sdks/surveys/README.md#getstandardsurveys) - List Standalone Surveys
- [`surveysGetSurvey`](docs/sdks/surveys/README.md#getsurvey) - List Surveys
- [`surveysSendStandardSurveyEmail`](docs/sdks/surveys/README.md#sendstandardsurveyemail) - Send Standalone Survey Email
- [`surveysUpdateEventSurveyRespondent`](docs/sdks/surveys/README.md#updateeventsurveyrespondent) - Update Event Survey Respondent
- [`surveysUpdateStandardSurveyRespondent`](docs/sdks/surveys/README.md#updatestandardsurveyrespondent) - Update Stdl. Survey Respondent
- [`surveysUpdateStandardSurveyResponses`](docs/sdks/surveys/README.md#updatestandardsurveyresponses) - Update Stdl. Survey Responses
- [`transactionsGetAccountTransactionItem`](docs/sdks/transactions/README.md#getaccounttransactionitem) - Get Transaction Item
- [`transactionsGetAccountTransactionItems`](docs/sdks/transactions/README.md#getaccounttransactionitems) - List Account Transaction Items
- [`transactionsGetAccountTransactions`](docs/sdks/transactions/README.md#getaccounttransactions) - List Account Transactions
- [`transactionsGetTransaction`](docs/sdks/transactions/README.md#gettransaction) - Get Transaction
- [`travelAccountsGetSupplierAccount`](docs/sdks/travelaccounts/README.md#getsupplieraccount) - Get Supplier Account
- [`travelAccountsGetTravelAccount`](docs/sdks/travelaccounts/README.md#gettravelaccount) - Get Travel Account
- [`travelAccountsListSupplierAccounts`](docs/sdks/travelaccounts/README.md#listsupplieraccounts) - List Supplier Accounts
- [`travelAccountsListTravelAccounts`](docs/sdks/travelaccounts/README.md#listtravelaccounts) - List Travel Accounts
- [`travelRFPsGetTravelBuyerProposalBid`](docs/sdks/travelrfps/README.md#gettravelbuyerproposalbid) - Get Buyer Proposal Bid
- [`travelRFPsGetTravelProgram`](docs/sdks/travelrfps/README.md#gettravelprogram) - Get Travel Program
- [`travelRFPsGetTravelProgramQuestion`](docs/sdks/travelrfps/README.md#gettravelprogramquestion) - Get Travel Program Question
- [`travelRFPsGetTravelProposal`](docs/sdks/travelrfps/README.md#gettravelproposal) - Get Travel Proposal
- [`travelRFPsGetTravelProposalBid`](docs/sdks/travelrfps/README.md#gettravelproposalbid) - Get Travel Proposal Bid
- [`travelRFPsGetTravelProposalStaticContent`](docs/sdks/travelrfps/README.md#gettravelproposalstaticcontent) - Get Static Content
- [`travelRFPsListTravelBuyerProposalBids`](docs/sdks/travelrfps/README.md#listtravelbuyerproposalbids) - List Buyer Proposal Bids
- [`travelRFPsListTravelProgramQuestions`](docs/sdks/travelrfps/README.md#listtravelprogramquestions) - List Travel Program Questions
- [`travelRFPsListTravelPrograms`](docs/sdks/travelrfps/README.md#listtravelprograms) - List Travel Programs
- [`travelRFPsListTravelProgramsQuestions`](docs/sdks/travelrfps/README.md#listtravelprogramsquestions) - List Travel Programs Questions
- [`travelRFPsListTravelProposalBids`](docs/sdks/travelrfps/README.md#listtravelproposalbids) - List Travel Proposal Bids
- [`travelRFPsListTravelProposals`](docs/sdks/travelrfps/README.md#listtravelproposals) - List Travel Proposals
- [`travelRFPsListTravelProposalStaticContent`](docs/sdks/travelrfps/README.md#listtravelproposalstaticcontent) - List Static Contents
- [`travelSuppliersBtApiGetPropertyRooms`](docs/sdks/travelsuppliers/README.md#btapigetpropertyrooms) - List Supplier Property Rooms
- [`travelSuppliersPropertyApiGetBrand`](docs/sdks/travelsuppliers/README.md#propertyapigetbrand) - Get Supplier Brand
- [`travelSuppliersPropertyApiGetChain`](docs/sdks/travelsuppliers/README.md#propertyapigetchain) - Get Supplier Chain
- [`travelSuppliersPropertyApiGetProperty`](docs/sdks/travelsuppliers/README.md#propertyapigetproperty) - Get Supplier Property
- [`travelSuppliersPropertyApiGetPropertyRoom`](docs/sdks/travelsuppliers/README.md#propertyapigetpropertyroom) - Get Supplier Property Room
- [`travelSuppliersPropertyApiListBrands`](docs/sdks/travelsuppliers/README.md#propertyapilistbrands) - List Supplier Brands
- [`travelSuppliersPropertyApiListChains`](docs/sdks/travelsuppliers/README.md#propertyapilistchains) - List Supplier Chains
- [`travelSuppliersPropertyApiListProperties`](docs/sdks/travelsuppliers/README.md#propertyapilistproperties) - List Supplier Properties
- [`usageGetUsage`](docs/sdks/usage/README.md#getusage) - Get Current Usage
- [`usageGetUsageTier`](docs/sdks/usage/README.md#getusagetier) - Get Current Usage Tier
- [`usersAddUserToAccountUserGroup`](docs/sdks/users/README.md#addusertoaccountusergroup) - Associate User to Group
- [`userSCIMCreateUser`](docs/sdks/userscim/README.md#createuser) - Create User
- [`userSCIMDeleteUser`](docs/sdks/userscim/README.md#deleteuser) - Delete User
- [`userSCIMGetResourceType`](docs/sdks/userscim/README.md#getresourcetype) - Get Resource Type
- [`userSCIMGetResourceTypes`](docs/sdks/userscim/README.md#getresourcetypes) - List Resource Types
- [`userSCIMGetSchema`](docs/sdks/userscim/README.md#getschema) - Get Schema
- [`userSCIMGetSchemas`](docs/sdks/userscim/README.md#getschemas) - List Schemas
- [`userSCIMGetServiceProviderConfig`](docs/sdks/userscim/README.md#getserviceproviderconfig) - Get Service Provider Config
- [`userSCIMGetUser`](docs/sdks/userscim/README.md#getuser) - Get User
- [`userSCIMGetUserGroups`](docs/sdks/userscim/README.md#getusergroups) - Get SCIM Groups
- [`userSCIMListUsers`](docs/sdks/userscim/README.md#listusers) - List Users
- [`userSCIMUpdateUser`](docs/sdks/userscim/README.md#updateuser) - Update User
- [`usersCreateAccountUserGroup`](docs/sdks/users/README.md#createaccountusergroup) - Create Account User Group
- [`usersDeleteAccountUserGroup`](docs/sdks/users/README.md#deleteaccountusergroup) - Delete Account User Group
- [`usersDeleteUserFromAccountUserGroup`](docs/sdks/users/README.md#deleteuserfromaccountusergroup) - Delete User from Group
- [`usersGetAccountUser`](docs/sdks/users/README.md#getaccountuser) - Get Account User
- [`usersGetAccountUserGroup`](docs/sdks/users/README.md#getaccountusergroup) - Get Account User Group
- [`usersGetAccountUserGroups`](docs/sdks/users/README.md#getaccountusergroups) - List Account User Groups
- [`usersListAccountUsers`](docs/sdks/users/README.md#listaccountusers) - List Account Users
- [`usersListAccountUsersFilter`](docs/sdks/users/README.md#listaccountusersfilter) - List Account Users
- [`usersUpdateAccountUserCustomFieldAnswer`](docs/sdks/users/README.md#updateaccountusercustomfieldanswer) - Update Custom Field Answer
- [`usersUpdateAccountUserGroup`](docs/sdks/users/README.md#updateaccountusergroup) - Update Account User Group
- [`venueAvailabilityCreateVenueNeedDate`](docs/sdks/venueavailability/README.md#createvenueneeddate) - Create Venue Need Date
- [`venueAvailabilityDeleteVenueNeedDate`](docs/sdks/venueavailability/README.md#deletevenueneeddate) - Delete Venue Need Date
- [`venueAvailabilityGetVenueAvailabilitySettings`](docs/sdks/venueavailability/README.md#getvenueavailabilitysettings) - Get Availability Settings
- [`venueAvailabilityGetVenueNeedDate`](docs/sdks/venueavailability/README.md#getvenueneeddate) - Get Venue Need Date
- [`venueAvailabilityListVenueNeedDates`](docs/sdks/venueavailability/README.md#listvenueneeddates) - List Venue Need Dates
- [`venueAvailabilityUpdateVenueAvailabilitySettings`](docs/sdks/venueavailability/README.md#updatevenueavailabilitysettings) - Update Availability Settings
- [`venueAvailabilityUpdateVenueNeedDate`](docs/sdks/venueavailability/README.md#updatevenueneeddate) - Update Venue Need Date
- [`venueContentAssociateAttractionImage`](docs/sdks/venuecontent/README.md#associateattractionimage) - Associate Attraction Image
- [`venueContentAssociateVenueImage`](docs/sdks/venuecontent/README.md#associatevenueimage) - Associate Venue Image
- [`venueContentCreateVenueAttraction`](docs/sdks/venuecontent/README.md#createvenueattraction) - Create Venue Attraction
- [`venueContentCreateVenueImageMetadata`](docs/sdks/venuecontent/README.md#createvenueimagemetadata) - Create Venue Image Metadata
- [`venueContentDeleteVenueAttraction`](docs/sdks/venuecontent/README.md#deletevenueattraction) - Delete Venue Attraction
- [`venueContentDisassociateAttractionImage`](docs/sdks/venuecontent/README.md#disassociateattractionimage) - Remove Attraction Image
- [`venueContentDisassociateVenueImage`](docs/sdks/venuecontent/README.md#disassociatevenueimage) - Remove Venue Image
- [`venueContentGetAttractionImages`](docs/sdks/venuecontent/README.md#getattractionimages) - Get Attraction Images
- [`venueContentGetVenueAmenities`](docs/sdks/venuecontent/README.md#getvenueamenities) - Get Venue Amenities
- [`venueContentGetVenueAttraction`](docs/sdks/venuecontent/README.md#getvenueattraction) - Get Venue Attraction
- [`venueContentGetVenueImageMetadata`](docs/sdks/venuecontent/README.md#getvenueimagemetadata) - Get Venue Image Metadata
- [`venueContentListVenueAttractions`](docs/sdks/venuecontent/README.md#listvenueattractions) - List Venue Attractions
- [`venueContentListVenueImagesMetadata`](docs/sdks/venuecontent/README.md#listvenueimagesmetadata) - List Venue Images Metadata
- [`venueContentUpdateVenueAmenities`](docs/sdks/venuecontent/README.md#updatevenueamenities) - Update Venue Amenities
- [`venueContentUpdateVenueAttraction`](docs/sdks/venuecontent/README.md#updatevenueattraction) - Update Venue Attraction
- [`venueContentUpdateVenueImageMetadata`](docs/sdks/venuecontent/README.md#updatevenueimagemetadata) - Update Venue Image Metadata
- [`venueLeadCatchersCreateLeadCatcher`](docs/sdks/venueleadcatchers/README.md#createleadcatcher) - Create Lead Catcher
- [`venueLeadCatchersDeleteLeadCatcher`](docs/sdks/venueleadcatchers/README.md#deleteleadcatcher) - Delete Lead Catcher
- [`venueLeadCatchersGetLeadCatcherOverview`](docs/sdks/venueleadcatchers/README.md#getleadcatcheroverview) - Get Lead Catcher Overview
- [`venueLeadCatchersListLeadCatchersOverview`](docs/sdks/venueleadcatchers/README.md#listleadcatchersoverview) - List Lead Catchers Overview
- [`venueLeadCatchersPatchLeadCatcher`](docs/sdks/venueleadcatchers/README.md#patchleadcatcher) - Patch Lead Catcher
- [`venueLeadCatchersUpdateLeadCatcher`](docs/sdks/venueleadcatchers/README.md#updateleadcatcher) - Update Lead Catcher
- [`venueMeetingRoomsAssociateMeetingRoomImage`](docs/sdks/venuemeetingrooms/README.md#associatemeetingroomimage) - Associate Meeting Room Image
- [`venueMeetingRoomsCreateMeetingRoom`](docs/sdks/venuemeetingrooms/README.md#createmeetingroom) - Create Meeting Room
- [`venueMeetingRoomsDisassociateMeetingRoomImage`](docs/sdks/venuemeetingrooms/README.md#disassociatemeetingroomimage) - Remove Meeting Room Image
- [`venueMeetingRoomsGetMeetingRoomOverview`](docs/sdks/venuemeetingrooms/README.md#getmeetingroomoverview) - Get Meeting Room Overview
- [`venueMeetingRoomsListMeetingRoomImages`](docs/sdks/venuemeetingrooms/README.md#listmeetingroomimages) - List Meeting Room Images
- [`venueMeetingRoomsListMeetingRoomsOverviews`](docs/sdks/venuemeetingrooms/README.md#listmeetingroomsoverviews) - List Meeting Rooms Overviews
- [`venueMeetingRoomsPatchMeetingRoom`](docs/sdks/venuemeetingrooms/README.md#patchmeetingroom) - Patch Meeting Room
- [`venueMeetingRoomsUpdateMeetingRoom`](docs/sdks/venuemeetingrooms/README.md#updatemeetingroom) - Update Meeting Room
- [`venueProfilesGetVenueDetailsOverview`](docs/sdks/venueprofiles/README.md#getvenuedetailsoverview) - Get Venue Details Overview
- [`venueProfilesGetVenueRatings`](docs/sdks/venueprofiles/README.md#getvenueratings) - Get Venue Ratings
- [`venueProfilesPatchVenueDetails`](docs/sdks/venueprofiles/README.md#patchvenuedetails) - Patch Venue Details
- [`venueProfilesPatchVenueFacility`](docs/sdks/venueprofiles/README.md#patchvenuefacility) - Patch Venue Facility
- [`venueProfilesUpdateVenueDetails`](docs/sdks/venueprofiles/README.md#updatevenuedetails) - Update Venue Details
- [`venueProfilesUpdateVenueFacility`](docs/sdks/venueprofiles/README.md#updatevenuefacility) - Update Venue Facility
- [`venueProfilesUpdateVenueRatings`](docs/sdks/venueprofiles/README.md#updatevenueratings) - Update Venue Ratings
- [`videoCreateTextTrack`](docs/sdks/video/README.md#createtexttrack) - Create Text Track
- [`videoGetVideoViews`](docs/sdks/video/README.md#getvideoviews) - List Video Views
- [`videoListAudioTracks`](docs/sdks/video/README.md#listaudiotracks) - List Audio Tracks
- [`videoListVideoRenditions`](docs/sdks/video/README.md#listvideorenditions) - List Video Renditions
- [`videoListVideos`](docs/sdks/video/README.md#listvideos) - List Videos
- [`videoListVideoTextTracks`](docs/sdks/video/README.md#listvideotexttracks) - List Text Tracks
- [`videoUpdateTextTrack`](docs/sdks/video/README.md#updatetexttrack) - Update Text Track
- [`webcastsCreateAttendeeLinks`](docs/sdks/webcasts/README.md#createattendeelinks) - Create Attendee Links
- [`webcastsCreateWebcast`](docs/sdks/webcasts/README.md#createwebcast) - Create Webcast
- [`webcastsDeleteAttendeeLink`](docs/sdks/webcasts/README.md#deleteattendeelink) - Delete Attendee Link
- [`webcastsDeleteWebcast`](docs/sdks/webcasts/README.md#deletewebcast) - Delete Webcast
- [`webcastsGetWebcastById`](docs/sdks/webcasts/README.md#getwebcastbyid) - Get Webcast
- [`webcastsListAttendeeLinks`](docs/sdks/webcasts/README.md#listattendeelinks) - List Attendee Links
- [`webcastsListPlayers`](docs/sdks/webcasts/README.md#listplayers) - List Players
- [`webcastsListWebcasts`](docs/sdks/webcasts/README.md#listwebcasts) - List Webcasts
- [`webcastsUpdateAttendeeLinks`](docs/sdks/webcasts/README.md#updateattendeelinks) - Update Attendee Links
- [`webcastsUpdateWebcast`](docs/sdks/webcasts/README.md#updatewebcast) - Update Webcast
- ~~[`emailsGetEmailStatus`](docs/sdks/emails/README.md#getemailstatus)~~ - List Email Status :warning: **Deprecated**
- ~~[`leadsGetEliteratureRequests`](docs/sdks/leads/README.md#geteliteraturerequests)~~ - List E-literature Requests :warning: **Deprecated**
- ~~[`sessionsGetProgramItemDocuments`](docs/sdks/sessions/README.md#getprogramitemdocuments)~~ - Get Program Item Documents :warning: **Deprecated**
- ~~[`webcastsListWebcastAttendeeLinks`](docs/sdks/webcasts/README.md#listwebcastattendeelinks)~~ - List Attendee Links :warning: **Deprecated**

</details>
<!-- End Standalone functions [standalone-funcs] -->

<!-- Start Pagination [pagination] -->
## Pagination

Some of the endpoints in this SDK support pagination. To use pagination, you
make your SDK calls as usual, but the returned response object will also be an
async iterable that can be consumed using the [`for await...of`][for-await-of]
syntax.

[for-await-of]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/for-await...of

Here's an example of one such pagination call:

```typescript
import { CventSDK } from "@cvent/sdk";

const cventSDK = new CventSDK({
  security: {
    oAuth2ClientCredentials: {
      clientID: process.env["CVENTSDK_CLIENT_ID"] ?? "",
      clientSecret: process.env["CVENTSDK_CLIENT_SECRET"] ?? "",
      tokenURL: process.env["CVENTSDK_TOKEN_URL"] ?? "",
      scopes: process.env["CVENTSDK_SCOPES"] ?? "",
    },
  },
});

async function run() {
  const result = await cventSDK.users.getAccountUserGroups({
    token: "1a2b3c4d5e6f7g8h9i10j11k",
    filter: "name eq 'My User Group'",
  });

  for await (const page of result) {
    console.log(page);
  }
}

run();

```
<!-- End Pagination [pagination] -->

<!-- Start File uploads [file-upload] -->
## File uploads

Certain SDK methods accept files as part of a multi-part request. It is possible and typically recommended to upload files as a stream rather than reading the entire contents into memory. This avoids excessive memory consumption and potentially crashing with out-of-memory errors when working with very large files. The following example demonstrates how to attach a file stream to a request.

> [!TIP]
>
> Depending on your JavaScript runtime, there are convenient utilities that return a handle to a file without reading the entire contents into memory:
>
> - **Node.js v20+:** Since v20, Node.js comes with a native `openAsBlob` function in [`node:fs`](https://nodejs.org/docs/latest-v20.x/api/fs.html#fsopenasblobpath-options).
> - **Bun:** The native [`Bun.file`](https://bun.sh/docs/api/file-io#reading-files-bun-file) function produces a file handle that can be used for streaming file uploads.
> - **Browsers:** All supported browsers return an instance to a [`File`](https://developer.mozilla.org/en-US/docs/Web/API/File) when reading the value from an `<input type="file">` element.
> - **Node.js v18:** A file stream can be created using the `fileFrom` helper from [`fetch-blob/from.js`](https://www.npmjs.com/package/fetch-blob).

```typescript
import { CventSDK } from "@cvent/sdk";
import { openAsBlob } from "node:fs";

const cventSDK = new CventSDK({
  security: {
    oAuth2ClientCredentials: {
      clientID: process.env["CVENTSDK_CLIENT_ID"] ?? "",
      clientSecret: process.env["CVENTSDK_CLIENT_SECRET"] ?? "",
      tokenURL: process.env["CVENTSDK_TOKEN_URL"] ?? "",
      scopes: process.env["CVENTSDK_SCOPES"] ?? "",
    },
  },
});

async function run() {
  const result = await cventSDK.file.uploadFile({
    file: await openAsBlob("example.file"),
  });

  console.log(result);
}

run();

```
<!-- End File uploads [file-upload] -->

<!-- Start Retries [retries] -->
## Retries

Some of the endpoints in this SDK support retries.  If you use the SDK without any configuration, it will fall back to the default retry strategy provided by the API.  However, the default retry strategy can be overridden on a per-operation basis, or across the entire SDK.

To change the default retry strategy for a single API call, simply provide a retryConfig object to the call:
```typescript
import { CventSDK } from "@cvent/sdk";

const cventSDK = new CventSDK({
  security: {
    oAuth2ClientCredentials: {
      clientID: process.env["CVENTSDK_CLIENT_ID"] ?? "",
      clientSecret: process.env["CVENTSDK_CLIENT_SECRET"] ?? "",
      tokenURL: process.env["CVENTSDK_TOKEN_URL"] ?? "",
      scopes: process.env["CVENTSDK_SCOPES"] ?? "",
    },
  },
});

async function run() {
  const result = await cventSDK.users.getAccountUserGroups({
    token: "1a2b3c4d5e6f7g8h9i10j11k",
    filter: "name eq 'My User Group'",
  }, {
    retries: {
      strategy: "backoff",
      backoff: {
        initialInterval: 1,
        maxInterval: 50,
        exponent: 1.1,
        maxElapsedTime: 100,
      },
      retryConnectionErrors: false,
    },
  });

  for await (const page of result) {
    console.log(page);
  }
}

run();

```

If you'd like to override the default retry strategy for all operations that support retries, you can provide a retryConfig at SDK initialization:
```typescript
import { CventSDK } from "@cvent/sdk";

const cventSDK = new CventSDK({
  retryConfig: {
    strategy: "backoff",
    backoff: {
      initialInterval: 1,
      maxInterval: 50,
      exponent: 1.1,
      maxElapsedTime: 100,
    },
    retryConnectionErrors: false,
  },
  security: {
    oAuth2ClientCredentials: {
      clientID: process.env["CVENTSDK_CLIENT_ID"] ?? "",
      clientSecret: process.env["CVENTSDK_CLIENT_SECRET"] ?? "",
      tokenURL: process.env["CVENTSDK_TOKEN_URL"] ?? "",
      scopes: process.env["CVENTSDK_SCOPES"] ?? "",
    },
  },
});

async function run() {
  const result = await cventSDK.users.getAccountUserGroups({
    token: "1a2b3c4d5e6f7g8h9i10j11k",
    filter: "name eq 'My User Group'",
  });

  for await (const page of result) {
    console.log(page);
  }
}

run();

```
<!-- End Retries [retries] -->

<!-- Start Error Handling [errors] -->
## Error Handling

[`CventSDKError`](./src/models/errors/cventsdkerror.ts) is the base class for all HTTP error responses. It has the following properties:

| Property            | Type       | Description                                                                             |
| ------------------- | ---------- | --------------------------------------------------------------------------------------- |
| `error.message`     | `string`   | Error message                                                                           |
| `error.statusCode`  | `number`   | HTTP response status code eg `404`                                                      |
| `error.headers`     | `Headers`  | HTTP response headers                                                                   |
| `error.body`        | `string`   | HTTP body. Can be empty string if no body is returned.                                  |
| `error.rawResponse` | `Response` | Raw HTTP response                                                                       |
| `error.data$`       |            | Optional. Some errors may contain structured data. [See Error Classes](#error-classes). |

### Example
```typescript
import { CventSDK } from "@cvent/sdk";
import * as errors from "@cvent/sdk/models/errors";

const cventSDK = new CventSDK({
  security: {
    oAuth2ClientCredentials: {
      clientID: process.env["CVENTSDK_CLIENT_ID"] ?? "",
      clientSecret: process.env["CVENTSDK_CLIENT_SECRET"] ?? "",
      tokenURL: process.env["CVENTSDK_TOKEN_URL"] ?? "",
      scopes: process.env["CVENTSDK_SCOPES"] ?? "",
    },
  },
});

async function run() {
  try {
    const result = await cventSDK.users.getAccountUserGroups({
      token: "1a2b3c4d5e6f7g8h9i10j11k",
      filter: "name eq 'My User Group'",
    });

    for await (const page of result) {
      console.log(page);
    }
  } catch (error) {
    // The base class for HTTP error responses
    if (error instanceof errors.CventSDKError) {
      console.log(error.message);
      console.log(error.statusCode);
      console.log(error.body);
      console.log(error.headers);

      // Depending on the method different errors may be thrown
      if (error instanceof errors.ErrorResponse12) {
        console.log(error.data$.code); // number
        console.log(error.data$.message); // string
        console.log(error.data$.target); // string
        console.log(error.data$.details); // ErrorResponseBase11[]
      }
    }
  }
}

run();

```

### Error Classes
**Primary errors:**
* [`CventSDKError`](./src/models/errors/cventsdkerror.ts): The base class for HTTP error responses.
  * [`ErrorResponse12`](./src/models/errors/errorresponse12.ts): Represents an error response with additional details of cascading error messages. *

<details><summary>Less common errors (11)</summary>

<br />

**Network errors:**
* [`ConnectionError`](./src/models/errors/httpclienterrors.ts): HTTP client was unable to make a request to a server.
* [`RequestTimeoutError`](./src/models/errors/httpclienterrors.ts): HTTP request timed out due to an AbortSignal signal.
* [`RequestAbortedError`](./src/models/errors/httpclienterrors.ts): HTTP request was aborted by the client.
* [`InvalidRequestError`](./src/models/errors/httpclienterrors.ts): Any input used to create a request is invalid.
* [`UnexpectedClientError`](./src/models/errors/httpclienterrors.ts): Unrecognised or unexpected error.


**Inherit from [`CventSDKError`](./src/models/errors/cventsdkerror.ts)**:
* [`ErrorResponse`](./src/models/errors/errorresponse.ts): Represents an error response with additional details of cascading error messages. Applicable to 18 of 538 methods.*
* [`ErrorResponse18`](./src/models/errors/errorresponse18.ts): The error response. Applicable to 11 of 538 methods.*
* [`SegmentsErrorResponse`](./src/models/errors/segmentserrorresponse.ts): Segments error response details. Status code `400`. Applicable to 2 of 538 methods.*
* [`Oauth2TokenPostResponse0Error`](./src/models/errors/oauth2tokenpostresponse0error.ts): A bad token response. Status code `400`. Applicable to 1 of 538 methods.*
* [`EventRoleAssignmentNotificationFailureResponseError`](./src/models/errors/eventroleassignmentnotificationfailureresponseerror.ts): Standard error response for a notification failure while creating an event-role assignment. The top-level code and details[].code are the integer HTTP status code (503). Status code `503`. Applicable to 1 of 538 methods.*
* [`ResponseValidationError`](./src/models/errors/responsevalidationerror.ts): Type mismatch between the data returned from the server and the structure expected by the SDK. See `error.rawValue` for the raw value and `error.pretty()` for a nicely formatted multi-line string.

</details>

\* Check [the method documentation](#available-resources-and-operations) to see if the error is applicable.
<!-- End Error Handling [errors] -->

<!-- Start Server Selection [server] -->
## Server Selection

### Select Server by Index

You can override the default server globally by passing a server index to the `serverIdx: number` optional parameter when initializing the SDK client instance. The selected server will then be used as the default on the operations that use it. This table lists the indexes associated with the available servers:

| #   | Server                                  | Description |
| --- | --------------------------------------- | ----------- |
| 0   | `https://api-platform.cvent.com/ea`     |             |
| 1   | `https://api-platform-eur.cvent.com/ea` |             |

#### Example

```typescript
import { CventSDK } from "@cvent/sdk";

const cventSDK = new CventSDK({
  serverIdx: 0,
  security: {
    oAuth2ClientCredentials: {
      clientID: process.env["CVENTSDK_CLIENT_ID"] ?? "",
      clientSecret: process.env["CVENTSDK_CLIENT_SECRET"] ?? "",
      tokenURL: process.env["CVENTSDK_TOKEN_URL"] ?? "",
      scopes: process.env["CVENTSDK_SCOPES"] ?? "",
    },
  },
});

async function run() {
  const result = await cventSDK.users.getAccountUserGroups({
    token: "1a2b3c4d5e6f7g8h9i10j11k",
    filter: "name eq 'My User Group'",
  });

  for await (const page of result) {
    console.log(page);
  }
}

run();

```

### Override Server URL Per-Client

The default server can also be overridden globally by passing a URL to the `serverURL: string` optional parameter when initializing the SDK client instance. For example:
```typescript
import { CventSDK } from "@cvent/sdk";

const cventSDK = new CventSDK({
  serverURL: "https://api-platform-eur.cvent.com/ea",
  security: {
    oAuth2ClientCredentials: {
      clientID: process.env["CVENTSDK_CLIENT_ID"] ?? "",
      clientSecret: process.env["CVENTSDK_CLIENT_SECRET"] ?? "",
      tokenURL: process.env["CVENTSDK_TOKEN_URL"] ?? "",
      scopes: process.env["CVENTSDK_SCOPES"] ?? "",
    },
  },
});

async function run() {
  const result = await cventSDK.users.getAccountUserGroups({
    token: "1a2b3c4d5e6f7g8h9i10j11k",
    filter: "name eq 'My User Group'",
  });

  for await (const page of result) {
    console.log(page);
  }
}

run();

```

### Override Server URL Per-Operation

The server URL can also be overridden on a per-operation basis, provided a server list was specified for the operation. For example:
```typescript
import { CventSDK } from "@cvent/sdk";

const cventSDK = new CventSDK({
  security: {
    oAuth2ClientCredentials: {
      clientID: process.env["CVENTSDK_CLIENT_ID"] ?? "",
      clientSecret: process.env["CVENTSDK_CLIENT_SECRET"] ?? "",
      tokenURL: process.env["CVENTSDK_TOKEN_URL"] ?? "",
      scopes: process.env["CVENTSDK_SCOPES"] ?? "",
    },
  },
});

async function run() {
  const result = await cventSDK.cardTokens.createCardTokens({
    creditCard: {
      accountHolderName: "John Doe",
      expMonth: 11,
      expYear: 2026,
      cvv: "123",
      addressLine1: "123 Main Street",
      addressLine2: "First Floor",
      addressLine3: "Apt 101",
      addressCity: "McLean",
      addressStateProvince: "VA",
      addressPostalCode: "12345",
      addressCountry: "USA",
      addressCountryAlpha2: "US",
      contactPhone: "910-999-9999",
      email: "jdoe@example.com",
      number: "4111111111111111",
    },
  }, {
    serverURL: "https://secure-ecommerce.api-platform.cvent.com/ea",
  });

  console.log(result);
}

run();

```
<!-- End Server Selection [server] -->

<!-- Start Custom HTTP Client [http-client] -->
## Custom HTTP Client

The TypeScript SDK makes API calls using an `HTTPClient` that wraps the native
[Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API). This
client is a thin wrapper around `fetch` and provides the ability to attach hooks
around the request lifecycle that can be used to modify the request or handle
errors and response.

The `HTTPClient` constructor takes an optional `fetcher` argument that can be
used to integrate a third-party HTTP client or when writing tests to mock out
the HTTP client and feed in fixtures.

The following example shows how to:
- route requests through a proxy server using [undici](https://www.npmjs.com/package/undici)'s ProxyAgent
- use the `"beforeRequest"` hook to add a custom header and a timeout to requests
- use the `"requestError"` hook to log errors

```typescript
import { CventSDK } from "@cvent/sdk";
import { ProxyAgent } from "undici";
import { HTTPClient } from "@cvent/sdk/lib/http";

const dispatcher = new ProxyAgent("http://proxy.example.com:8080");

const httpClient = new HTTPClient({
  // 'fetcher' takes a function that has the same signature as native 'fetch'.
  fetcher: (input, init) =>
    // 'dispatcher' is specific to undici and not part of the standard Fetch API.
    fetch(input, { ...init, dispatcher } as RequestInit),
});

httpClient.addHook("beforeRequest", (request) => {
  const nextRequest = new Request(request, {
    signal: request.signal || AbortSignal.timeout(5000)
  });

  nextRequest.headers.set("x-custom-header", "custom value");

  return nextRequest;
});

httpClient.addHook("requestError", (error, request) => {
  console.group("Request Error");
  console.log("Reason:", `${error}`);
  console.log("Endpoint:", `${request.method} ${request.url}`);
  console.groupEnd();
});

const sdk = new CventSDK({ httpClient: httpClient });
```
<!-- End Custom HTTP Client [http-client] -->

<!-- Start Debugging [debug] -->
## Debugging

You can setup your SDK to emit debug logs for SDK requests and responses.

You can pass a logger that matches `console`'s interface as an SDK option.

> [!WARNING]
> Beware that debug logging will reveal secrets, like API tokens in headers, in log messages printed to a console or files. It's recommended to use this feature only during local development and not in production.

```typescript
import { CventSDK } from "@cvent/sdk";

const sdk = new CventSDK({ debugLogger: console });
```

You can also enable a default debug logger by setting an environment variable `CVENTSDK_DEBUG` to true.
<!-- End Debugging [debug] -->

<!-- Start License [license] -->
## License

This SDK is licensed under the MIT License. See [LICENSE.txt](LICENSE.txt) for the full license text.

For information about third-party dependencies and their licenses, see [THIRD_PARTY_NOTICES](THIRD_PARTY_NOTICES).

Use of this SDK is subject to [Cvent's Product Terms of Use](https://www.cvent.com/en/product-terms-of-use).
<!-- End License [license] -->

<!-- Placeholder for Future Speakeasy SDK Sections -->
