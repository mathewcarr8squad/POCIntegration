# ABN Check Salesforce Integration Solution Design

Version: 1.0  
Date: 2026-04-29  
Repository: `POCIntegration`  
Target platform: Salesforce Lightning Experience, source API version 66.0

## 1. Purpose

Build an Account page action in Salesforce that lets a user verify an Account against ABN Lookup, compare returned Australian Business Register data with Account data, choose whether to continue, and update selected Account fields after confirmation.

The experience is intended to match the uploaded screen concept:

1. User opens an Account record.
2. User clicks an Account action such as `Check ABN`.
3. Salesforce reads Account fields such as ABN, ACN, Account Name, Billing State, and Billing Postcode.
4. Salesforce calls the public ABN Lookup web service.
5. A modal displays Account values beside ABR values and highlights matches or mismatches.
6. User selects whether to continue with the ABR information.
7. If user continues, Salesforce updates the configured Account fields and shows a confirmation screen.

## 2. Important Assumptions

- The uploaded PDF at `Documentation/Dev Diagrams - Page 3.pdf` is one page, but local rendering through Chrome and Apache PDFBox produced a blank page and PDFBox reported stream warnings. This design therefore uses the written workflow description as the source of truth.
- The repo currently contains the standard Salesforce DX structure, but no existing Account metadata, Apex classes, Lightning Web Components, or permission sets were found under `force-app/main/default`.
- Exact final Account field API names are not yet known. This document proposes a field model and separates the API parsing layer from the Account update mapping so final fields can be changed with low code impact.
- ABN Lookup returns public ABR data only. It is not a source for non-public ABR data.
- This design uses Salesforce Apex for the callout. The LWC must not call ABN Lookup directly because that would expose the ABN Lookup authentication GUID to the browser.

## 3. Source Research Summary

Primary public sources reviewed:

- ABN Lookup web services registration: https://abr.business.gov.au/Documentation/WebServiceRegistration
- ABN Lookup web service methods: https://abr.business.gov.au/Documentation/WebServiceMethods
- ABN Lookup web service response: https://abr.business.gov.au/Documentation/WebServiceResponse
- ABN Lookup data dictionary: https://abr.business.gov.au/Documentation/DataDictionary
- ABN Lookup service endpoint/test pages: https://abr.business.gov.au/abrxmlsearch/AbrXmlSearch.asmx
- ABN Lookup JSON service page: https://www.abr.business.gov.au/json/
- ABN Lookup tools agreement: https://abr.business.gov.au/Tools/LookupToolAgreement
- Salesforce LWC quick actions: https://developer.salesforce.com/docs/platform/lwc/guide/use-config-for-quick-actions.html
- Salesforce screen quick actions: https://developer.salesforce.com/docs/platform/lwc/guide/use-quick-actions-screen.html
- Salesforce named credential callouts: https://developer.salesforce.com/docs/platform/named-credentials/guide/nc-use-oauth-cred-in-callout.html

Key findings:

- ABN Lookup web services are free to use, but require registration. After registration, ABN Lookup emails an authentication GUID required for web service access.
- The latest ABN search method is `SearchByABNv202001`.
- `SearchByABNv202001` can be called using SOAP 1.1, SOAP 1.2, HTTP GET, or HTTP POST.
- The request fields are `searchString`, `includeHistoricalDetails`, and `authenticationGuid`.
- For a new integration, ABN Lookup recommends using the latest web method.
- ABN Lookup states that all Business Entity attributes are optional except ABN and ABN status, because details can be suppressed.
- ABN Lookup recommends avoiding trading names because they have not been updated since 2012.
- ABN Lookup data is not guaranteed to be accurate, current, or complete. The UI should avoid presenting a successful match as absolute proof of business validity.
- A Lightning Web Component quick action is configured with `lightning__RecordAction` and `actionType` of `ScreenAction`; it opens in a modal and can be added to Account page layouts/actions.

## 4. API Choice

Use the XML web service rather than the JSONP service.

Recommended endpoint:

```text
Named Credential base URL:
https://abr.business.gov.au/abrxmlsearch/AbrXmlSearch.asmx

ABN lookup path:
/SearchByABNv202001

HTTP method:
POST

Content-Type:
application/x-www-form-urlencoded
```

Recommended request body:

```text
searchString=51835430479&includeHistoricalDetails=N&authenticationGuid={!$Credential.ABN_Lookup_EC.ABN_GUID}
```

Reasons:

- The XML service has the current web service versions and schema.
- HTTP POST is supported by the ABN Lookup test page.
- Sending the GUID in the POST body avoids putting it in the URL.
- Salesforce Named Credential formula substitution can keep the GUID out of Apex source code.

Fallback endpoint if the Account has an ACN but no ABN:

```text
/SearchByASICv201408
```

Fallback name search is not recommended for the first release because name searches can return multiple records and need a richer selection experience. If required later, use `ABRSearchByNameAdvancedSimpleProtocol2017` with active ABNs only, max results, and a user selection screen.

## 5. ABN Lookup Keys and Secrets

Only one ABN Lookup secret/key is required.

| Key | Source | Purpose | Storage |
| --- | --- | --- | --- |
| ABN Lookup authentication GUID | Register through ABN Lookup web services registration | Authenticates calls to ABN Lookup web services | Salesforce External Credential named principal authentication parameter |

No OAuth client ID, client secret, certificate, username, or password is required for ABN Lookup.

Registration steps:

1. Open https://abr.business.gov.au/Documentation/WebServiceRegistration.
2. Read the web services limitations.
3. Accept the web services agreement.
4. Complete the registration form.
5. Store the emailed authentication GUID in the Salesforce credential setup described below.
6. Do not commit the GUID into the repo, Apex, LWC JavaScript, custom labels, unprotected custom metadata, or deployment scripts.

Rotation procedure:

1. Request or obtain the replacement GUID from ABN Lookup.
2. Update the `ABN_GUID` authentication parameter on the External Credential principal in each org.
3. Run a smoke test from an Account using a known valid ABN.
4. Remove the old GUID from any secure password vault used by the implementation team.

## 6. Target User Experience

### 6.1 Account action

Add an Account quick action:

- Label: `Check ABN`
- API name: `Check_ABN`
- Type: Lightning Web Component screen action
- Component: `abnCheckAction`
- Placement: Account Lightning highlights panel or Dynamic Actions, and Salesforce Mobile and Lightning Experience Actions where used

### 6.2 Modal states

The LWC should use `lightning-quick-action-panel`.

State 1: Loading

- Shows spinner and compact text such as `Checking ABN details`.
- Calls Apex with `recordId`.

State 2: Unable to check

- Shown if Account has no ABN or ACN, ABN fails checksum validation, the ABN Lookup callout fails, no record is found, or ABR returns an exception.
- Buttons: `Close`.

State 3: Review match

- Shows Account value, ABR value, and match status.
- Default selected updates are controlled by mapping rules.
- Buttons: `Cancel`, `Continue`.

Recommended review rows:

| Row | Account value | ABR value | Match logic |
| --- | --- | --- | --- |
| ABN | Account ABN field | `ABN.identifierValue` | Strip spaces and compare 11 digits |
| ACN | Account ACN field | `ASICNumber` | Strip spaces and compare 9 digits |
| Entity name | `Account.Name` | Current `mainName.organisationName` or `legalName.fullName` | Normalized case, punctuation, whitespace |
| ABN status | Account ABN status field | Current `entityStatus.entityStatusCode` | Exact code match |
| Entity type | Account entity type field | `entityType.entityDescription` | Exact normalized text |
| GST registration | Account GST field | Current `goodsAndServicesTax` period | Date/status comparison |
| State | `BillingState` | Current `mainBusinessPhysicalAddress.stateCode` | Normalize Australian state codes |
| Postcode | `BillingPostalCode` | Current `mainBusinessPhysicalAddress.postcode` | Exact normalized text |
| Business names | Account business names field | Current `businessName.organisationName` list | List contains / exact list comparison |

State 4: Confirmation

- Shown after update succeeds.
- Shows fields updated, timestamp, and a simple success message.
- Button: `Done`.
- Closing the modal should refresh the Account view with `RefreshEvent` or equivalent record refresh.

## 7. Salesforce Architecture

```text
Account Record Page
  -> LWC Screen Quick Action: abnCheckAction
      -> Apex: AbrLookupController.getCheck(recordId)
          -> Account query
          -> AbrLookupService callout through Named Credential
          -> AbrLookupParser XML parser
          -> Match engine returns comparison DTO
      -> User reviews and clicks Continue
      -> Apex: AbrLookupController.applyResult(recordId, selectedUpdate)
          -> Re-check authorization and data freshness
          -> Account update service
          -> Audit fields update
      -> LWC confirmation screen
```

### 7.1 Components

| Layer | Metadata | Responsibility |
| --- | --- | --- |
| UI | `force-app/main/default/lwc/abnCheckAction` | Screen quick action, review UI, confirmation UI |
| Controller | `force-app/main/default/classes/AbrLookupController.cls` | Apex methods exposed to LWC |
| Service | `AbrLookupService.cls` | Callout construction, Named Credential usage, callout error handling |
| Parser | `AbrLookupParser.cls` | Parse ABN Lookup XML into Apex DTOs |
| Models | `AbrLookupModels.cls` | DTOs for ABR result, comparison rows, update request |
| Account update | `AbrAccountUpdateService.cls` | Field mapping, FLS checks, DML |
| Tests | `*Test.cls` and LWC Jest tests | Callout mocks, parser samples, UI state tests |

### 7.2 Why Apex, not Flow-only

A Flow HTTP Callout could call an external API, but this use case benefits from Apex because:

- The XML response contains optional, repeating, versioned fields.
- Matching logic needs normalization and ABN checksum validation.
- The GUID must be protected from browser exposure.
- Unit tests can cover parser and field mapping edge cases with callout mocks.
- A modal LWC gives the closest fit to the requested review and confirmation screens.

## 8. Proposed Account Fields

Final field names can be changed, but the implementation needs a clear target mapping.

### 8.1 Source fields read before callout

| Field | API name | Type | Required for first release |
| --- | --- | --- | --- |
| Account Name | `Name` | Standard | Yes |
| ABN | `ABN__c` | Text(11) | Yes, unless ACN fallback is allowed |
| ACN | `ACN__c` | Text(9) | Optional fallback |
| Billing State | `BillingState` | Standard | Optional compare |
| Billing Postcode | `BillingPostalCode` | Standard | Optional compare |

### 8.2 Fields updated after user continues

| Field label | API name | Type | Source |
| --- | --- | --- | --- |
| ABN | `ABN__c` | Text(11) | `ABN.identifierValue` |
| ACN | `ACN__c` | Text(9) | `ASICNumber` |
| ABN Status | `ABN_Status__c` | Picklist or Text(20) | Current `entityStatus.entityStatusCode` |
| ABN Status From | `ABN_Status_From__c` | Date | Current `entityStatus.effectiveFrom` |
| ABN Status To | `ABN_Status_To__c` | Date | Current `entityStatus.effectiveTo` if present/current |
| ABR Entity Name | `ABR_Entity_Name__c` | Text(255) | `mainName.organisationName` or legal name |
| ABR Entity Type Code | `ABR_Entity_Type_Code__c` | Text(4) | `entityType.entityTypeCode` |
| ABR Entity Type | `ABR_Entity_Type__c` | Text(100) | `entityType.entityDescription` |
| GST Registered From | `GST_Registered_From__c` | Date | Current `goodsAndServicesTax.effectiveFrom` |
| GST Registered To | `GST_Registered_To__c` | Date | Current `goodsAndServicesTax.effectiveTo` |
| Main Business State | `ABR_State__c` | Text(3) | Current `mainBusinessPhysicalAddress.stateCode` |
| Main Business Postcode | `ABR_Postcode__c` | Text(12) | Current `mainBusinessPhysicalAddress.postcode` |
| Registered Business Names | `ABR_Business_Names__c` | Long Text Area | Current `businessName.organisationName` values joined by newline |
| ABR Record Last Updated | `ABR_Record_Last_Updated__c` | Date | `recordLastUpdatedDate` |
| ABR Register Last Updated | `ABR_Register_Last_Updated__c` | Date | `dateRegisterLastUpdated` |
| ABR Last Checked | `ABR_Last_Checked__c` | Date/Time | Salesforce `System.now()` |
| ABR Last Check Result | `ABR_Last_Check_Result__c` | Picklist | `Matched`, `Mismatch`, `Not Found`, `Error`, `Updated` |
| ABR Last Error | `ABR_Last_Error__c` | Long Text Area | Exception description, if any |

Do not update `Account.Name`, `BillingState`, or `BillingPostalCode` automatically in the first release unless the business explicitly approves overwriting user-maintained Account data. Prefer storing ABR values in dedicated fields and showing mismatches for manual review.

## 9. ABN Lookup Response Fields to Support

For `SearchByABNv202001`, the relevant response branch is `response.businessEntity202001`.

Top-level payload:

| Path | Notes |
| --- | --- |
| `request` | Echo of request |
| `response.usageStatement` | Usage statement |
| `response.dateRegisterLastUpdated` | ABR register last updated date |
| `response.dateTimeRetrieved` | Retrieval date/time |
| `response.businessEntity202001` | Successful ABN result |
| `response.exception` | Failed result |

Business entity fields from the ABN Lookup schema/data dictionary:

| Field path | Type | Cardinality | Notes |
| --- | --- | --- | --- |
| `recordLastUpdatedDate` | Date | 1 | ABR entity record update date |
| `ABN.identifierValue` | String numeric, 11 | 0..many | ABN |
| `ABN.isCurrentIndicator` | String(1) | 0..many | Current flag |
| `ABN.replacedIdentifierValue` | String numeric, 11 | 0..many | Replaced ABN |
| `ABN.replacedFrom` | Date | 0..many | Replacement date |
| `entityStatus.entityStatusCode` | String(9) | 0..many | Example: active or cancelled status code |
| `entityStatus.effectiveFrom` | Date | 0..many | Status start |
| `entityStatus.effectiveTo` | Date | 0..many | Status end |
| `ASICNumber` | String numeric, 9 | 0..1 | ACN/ASIC identifier |
| `entityType.entityTypeCode` | String(4) | 1 | Entity type code |
| `entityType.entityDescription` | String(100) | 1 | Entity type description |
| `goodsAndServicesTax.effectiveFrom` | Date | 0..many | GST registration start |
| `goodsAndServicesTax.effectiveTo` | Date | 0..many | GST registration end |
| `mainName.organisationName` | String(200) | 0..1 current for non-individuals | Preferred entity name for companies/organisations |
| `legalName.givenName` | String(40) | 0..1 current for individuals | Suppressed for some ABNs |
| `legalName.otherGivenName` | String(100) | 0..1 | Individual only |
| `legalName.familyName` | String(40) | 0..1 | Individual only |
| `mainBusinessPhysicalAddress.stateCode` | String(3) | 0..many | Public state only |
| `mainBusinessPhysicalAddress.postcode` | String(12) | 0..many | Public postcode only |
| `businessName.organisationName` | String(200) | 0..many | Registered business names |
| `dgrEndorsement.itemNumber` | String(15) | 0..many | DGR data where present |
| `ACNCRegistration.status` | String(10) | 0..many | ACNC data where present |
| `superannuationStatus.*` | Various | 0..1 | Superannuation data where present |
| `mainPostalPhysicalAddress.*` | Various | 0..1 | Postal address where present |
| `awefEntity.*` | Dates/current flag | 0..many | Approved Worker Entitlement Fund entity |
| `awefOperator.*` | Dates/current flag | 0..many | Approved Worker Entitlement Fund operator |

Parsing rule:

- Pick current records where `effectiveTo` is blank, omitted, in the future, or equal to the ABN Lookup open-ended date pattern returned by the service.
- If multiple current values exist, keep all for review but choose the first current ABN/status/address as the default field update.
- If data is suppressed, expect only ABN, ABN status, GST, and charity tax concession registration information.

## 10. Matching and Update Rules

### 10.1 ABN validation

Before making the callout:

1. Remove spaces and non-digits.
2. Require exactly 11 digits.
3. Validate checksum:
   - Subtract 1 from the first digit.
   - Multiply digits by weights `10, 1, 3, 5, 7, 9, 11, 13, 15, 17, 19`.
   - Sum results.
   - Valid if sum modulo 89 equals 0.

If ABN is invalid and ACN is present, use ACN fallback. Otherwise show a validation error.

### 10.2 Match statuses

Use these UI statuses:

| Status | Meaning |
| --- | --- |
| `Match` | Normalized Account value equals ABR value |
| `Different` | Both values exist but differ |
| `Missing in Salesforce` | Account value is blank and ABR value exists |
| `Missing in ABR` | Account value exists but ABR value not returned |
| `Not checked` | Field is outside configured comparison |

### 10.3 Default update selection

Default selected:

- ABN if valid returned ABN exists.
- ACN if returned.
- ABN status and status dates.
- Entity type.
- GST dates.
- ABR-only storage fields.
- ABR last checked/result fields.

Default not selected:

- Overwrite `Account.Name`.
- Overwrite standard billing address fields.

### 10.4 Confirmation and DML

When the user clicks `Continue`:

1. Apex receives `recordId`, original retrieval timestamp, and selected field values.
2. Apex re-queries Account with `FOR UPDATE` if the org's locking policy requires it.
3. Apex checks CRUD/FLS using `Security.stripInaccessible` and/or explicit updateable checks.
4. Apex updates only selected and permitted fields.
5. Apex records audit fields.
6. Apex returns a confirmation DTO listing updated field labels.

## 11. Error Handling

| Scenario | User message | Technical action |
| --- | --- | --- |
| Missing ABN/ACN | `Add an ABN or ACN before running this check.` | No callout |
| Invalid ABN checksum | `The ABN format is invalid.` | No ABN callout; optionally ACN fallback |
| ABR exception: no records | `No ABR record was found for this identifier.` | Show exception description |
| ABR exception: invalid GUID | `ABN Lookup authentication is not configured correctly.` | Log, do not expose GUID |
| Timeout | `ABN Lookup did not respond in time. Try again later.` | Set timeout and catch callout exception |
| HTTP non-200 | `ABN Lookup returned an unexpected response.` | Log status code/body preview |
| XML parse failure | `ABN Lookup returned data Salesforce could not read.` | Log parser error |
| FLS prevents update | `You do not have permission to update one or more selected fields.` | Return field list where safe |
| Account changed before apply | `The Account changed while the check was open. Run the check again.` | Optional stale-data protection |

Do not show the authentication GUID, raw request body, Named Credential merge field, or full raw XML to end users.

## 12. Security Design

- Store the ABN Lookup GUID only in Salesforce External Credential principal authentication parameters.
- Use a Named Credential endpoint in Apex: `callout:ABN_Lookup`.
- Enable only the permission sets/profiles that need to run the ABN check to access the External Credential principal.
- Enforce Account object and field permissions before update.
- Keep raw XML out of persistent fields unless a compliance requirement exists. If retained, store only a truncated diagnostic response in a restricted field or a custom log object with limited access.
- Avoid client-side ABN Lookup calls from LWC.
- Avoid debug logging request bodies in production because the body contains a resolved GUID at callout time.

## 13. Salesforce Configuration Steps

### 13.1 Create custom fields

In Object Manager -> Account -> Fields & Relationships, create the fields listed in section 8.2, or adjust the implementation mapping to the org's existing fields.

Recommended field-level security:

- Users running the action: Read access to all comparison fields; Edit access to fields they are allowed to update.
- Integration/admin users: Edit access to all ABR fields.
- General users: Read-only access to audit fields if needed.

### 13.2 Create External Credential

Setup -> Named Credentials -> External Credentials -> New.

| Setting | Value |
| --- | --- |
| Label | `ABN Lookup External Credential` |
| Name | `ABN_Lookup_EC` |
| Authentication Protocol | `Custom` |

Create a principal:

| Setting | Value |
| --- | --- |
| Principal Name | `ABNLookup` |
| Identity Type | `Named Principal` |
| Sequence Number | `1` |

Create authentication parameter:

| Setting | Value |
| --- | --- |
| Parameter Name | `ABN_GUID` |
| Value | The GUID emailed by ABN Lookup |

### 13.3 Create Named Credential

Setup -> Named Credentials -> Named Credentials -> New.

| Setting | Value |
| --- | --- |
| Label | `ABN Lookup` |
| Name | `ABN_Lookup` |
| URL | `https://abr.business.gov.au/abrxmlsearch/AbrXmlSearch.asmx` |
| Enabled for Callouts | Checked |
| External Credential | `ABN_Lookup_EC` |
| Generate Authorization Header | Unchecked |
| Allow Formulas in HTTP Header | Unchecked |
| Allow Formulas in HTTP Body | Checked |

The Apex POST body should contain:

```text
authenticationGuid={!$Credential.ABN_Lookup_EC.ABN_GUID}
```

### 13.4 Create permission set

Create permission set:

| Setting | Value |
| --- | --- |
| Label | `ABN Check User` |
| API Name | `ABN_Check_User` |

Grant:

- Apex class access for the ABN check controller/service classes.
- LWC access is handled by component exposure and action placement.
- Account object read access.
- Account field read/update access for the configured fields.
- External Credential Principal Access: add `ABN_Lookup_EC - ABNLookup`.

Assign the permission set to pilot users.

### 13.5 Create LWC quick action

In `abnCheckAction.js-meta.xml`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<LightningComponentBundle xmlns="http://soap.sforce.com/2006/04/metadata">
    <apiVersion>66.0</apiVersion>
    <isExposed>true</isExposed>
    <targets>
        <target>lightning__RecordAction</target>
    </targets>
    <targetConfigs>
        <targetConfig targets="lightning__RecordAction">
            <actionType>ScreenAction</actionType>
        </targetConfig>
    </targetConfigs>
</LightningComponentBundle>
```

### 13.6 Create Account action

Object Manager -> Account -> Buttons, Links, and Actions -> New Action.

| Setting | Value |
| --- | --- |
| Action Type | Lightning Web Component |
| Lightning Web Component | `abnCheckAction` |
| Label | `Check ABN` |
| Name | `Check_ABN` |

Add the action:

- Page Layout -> Salesforce Mobile and Lightning Experience Actions, or
- Lightning App Builder -> Account Record Page -> Highlights Panel Dynamic Actions.

## 14. Build Steps

### 14.1 Metadata

1. Add Account field metadata under `force-app/main/default/objects/Account/fields`.
2. Add quick action metadata under `force-app/main/default/objects/Account/quickActions`.
3. Add or update Account page layout metadata if page layouts are source-controlled.
4. Add permission set metadata under `force-app/main/default/permissionsets`.

### 14.2 Apex classes

Create:

- `AbrLookupController.cls`
- `AbrLookupService.cls`
- `AbrLookupParser.cls`
- `AbrLookupModels.cls`
- `AbrAccountUpdateService.cls`
- `AbrLookupControllerTest.cls`
- `AbrLookupServiceTest.cls`
- `AbrLookupParserTest.cls`
- `AbrAccountUpdateServiceTest.cls`

Controller method shape:

```apex
public with sharing class AbrLookupController {
    @AuraEnabled(cacheable=false)
    public static AbrLookupModels.CheckResponse getCheck(Id recordId) {
        // Query Account, validate identifier, call service, compare values.
    }

    @AuraEnabled(cacheable=false)
    public static AbrLookupModels.ApplyResponse applyResult(
        Id recordId,
        AbrLookupModels.ApplyRequest request
    ) {
        // Enforce permissions and update selected Account fields.
    }
}
```

Service method shape:

```apex
HttpRequest req = new HttpRequest();
req.setEndpoint('callout:ABN_Lookup/SearchByABNv202001');
req.setMethod('POST');
req.setTimeout(10000);
req.setHeader('Content-Type', 'application/x-www-form-urlencoded');
req.setBody(
    'searchString=' + EncodingUtil.urlEncode(abn, 'UTF-8') +
    '&includeHistoricalDetails=N' +
    '&authenticationGuid={!$Credential.ABN_Lookup_EC.ABN_GUID}'
);
```

Parser guidance:

- Use `Dom.Document` to parse XML.
- Handle XML namespaces consistently.
- Treat every optional element as nullable.
- Parse dates defensively.
- Support repeating nodes for ABN, status, GST, address, business names.
- Prefer current values but retain all values for the review DTO.

### 14.3 LWC

Create:

- `abnCheckAction.html`
- `abnCheckAction.js`
- `abnCheckAction.css`
- `abnCheckAction.js-meta.xml`
- `__tests__/abnCheckAction.test.js`

Implementation guidance:

- Expose `@api recordId`.
- Call `getCheck({ recordId: this.recordId })` when `recordId` is available.
- Use `lightning-quick-action-panel`.
- Use `lightning-datatable` or compact SLDS rows for comparison.
- Provide clear match icons/badges without implying legal verification.
- Dispatch `CloseActionScreenEvent` on close.
- Refresh the record view after successful apply.

### 14.4 Tests

Apex tests:

- Valid ABN request body contains `SearchByABNv202001` path and does not hardcode a real GUID.
- ABN checksum validator accepts known valid ABNs and rejects invalid ABNs.
- XML parser handles:
  - active ABN
  - cancelled ABN
  - suppressed ABN
  - multiple GST statuses
  - multiple business names
  - exception response
- Account update service updates only selected fields.
- FLS/CRUD checks block unauthorized updates.

Useful ABN test cases published by ABN Lookup:

| Scenario | ABN |
| --- | --- |
| Suppressed ABN | `34241177887` |
| Replaced ABN | `30613501612` |
| Re-issued ABN | `40348075953` |
| Multiple addresses | `33531321789` |
| Multiple GST status | `76093555992` |
| Multiple ABN status | `53772093958` |
| Many name types | `97047258128` |
| Main DGR status | `56006580883` |
| Tax concession information | `48212321102` |
| Superannuation fund | `12586695715` |

LWC tests:

- Loading state renders.
- Error state renders.
- Review state renders returned comparison rows.
- Continue button sends only selected updates.
- Confirmation state renders updated field labels.

## 15. Deployment Steps

### 15.1 Development sandbox

1. Create a feature branch or work item branch.
2. Add metadata and code under `force-app`.
3. Run formatting:

```powershell
npm run prettier
```

4. Run LWC lint/tests:

```powershell
npm run lint
npm run test:unit
```

5. Run Apex tests in the target org:

```powershell
sf apex run test --target-org <devSandboxAlias> --test-level RunLocalTests --wait 30
```

6. Deploy source:

```powershell
sf project deploy start --target-org <devSandboxAlias> --source-dir force-app --test-level RunLocalTests --wait 30
```

7. Configure External Credential principal value manually with the sandbox/test GUID.
8. Assign `ABN Check User` permission set to test users.
9. Add `Check ABN` action to the Account Lightning page/layout if not deployed as metadata.
10. Smoke test with a known ABN.

### 15.2 UAT sandbox

1. Deploy validated metadata:

```powershell
sf project deploy start --target-org <uatAlias> --source-dir force-app --test-level RunLocalTests --wait 30
```

2. Populate the `ABN_GUID` authentication parameter in UAT.
3. Assign permission set to UAT users.
4. Confirm action visibility on Account pages.
5. Execute UAT scenarios:
   - Active ABN match.
   - Active ABN mismatch.
   - Cancelled ABN.
   - Invalid ABN.
   - Missing ABN.
   - Suppressed ABN.
   - User without field update permission.
   - ABN Lookup timeout/error.

### 15.3 Production

1. Confirm production ABN Lookup GUID is available in the secure implementation vault.
2. Deploy metadata with tests:

```powershell
sf project deploy start --target-org <prodAlias> --source-dir force-app --test-level RunLocalTests --wait 60
```

3. Populate production `ABN_GUID` in the External Credential principal.
4. Assign permission set to pilot users or groups.
5. Add/verify Account action placement.
6. Run smoke tests:
   - One Account with valid ABN.
   - One Account with invalid ABN.
   - One user without ABN permission cannot run or update.
7. Monitor debug logs or custom logs for callout failures during pilot.
8. Expand permission assignment after pilot sign-off.

## 16. Operational Considerations

- ABN Lookup can have maintenance windows and service interruptions. The UI must handle retries gracefully.
- The ABN Lookup agreement says the service is provided as-is and can be suspended or altered where there is reasonable cause.
- Treat the ABN check as a data quality aid, not a legal/commercial viability guarantee.
- Schedule a periodic review of the ABN Lookup web services method version. If ABN Lookup releases a newer ABN method, add parser support before switching.
- Do not rely on trading names for current business identity because ABN Lookup states they have not been updated since 2012.

## 17. Open Decisions

| Decision | Recommendation |
| --- | --- |
| Final Account field API names | Confirm before build; use section 8 as default |
| Whether to overwrite `Account.Name` | Do not overwrite in release 1; store ABR name separately |
| Whether to overwrite billing fields | Do not overwrite in release 1; store ABR state/postcode separately |
| ACN fallback | Include if `ACN__c` exists |
| Name search fallback | Defer to release 2 |
| Audit object | Use Account audit fields first; add custom log object only if compliance requires history |
| Raw response storage | Do not store raw XML by default |

## 18. Definition of Done

- `Check ABN` action is visible on Account records for authorized users.
- Users without the permission set cannot run the action.
- Valid ABN calls use the Named Credential and do not expose the GUID in source code.
- Review screen shows Account versus ABR values.
- Continue updates only selected and authorized fields.
- Confirmation screen lists successful updates.
- Error states are user-readable and do not leak secrets.
- Apex tests cover success, exception, parser, and update behavior.
- LWC tests cover modal states and user actions.
- Deployment runbook has been executed successfully in sandbox and production.

## 19. Build Task List

### 19.1 Prerequisites and dependencies

1. Confirm the target Salesforce org is available and authenticated with Salesforce CLI.
2. Confirm the ABN Lookup authentication GUID has been requested from ABN Lookup.
3. Confirm the Account field API names in section 8 are acceptable for the proof of concept.
4. Confirm users who will test the feature can be assigned a permission set.
5. Confirm deployment uses source API version 66.0 from `sfdx-project.json`.
6. Confirm the build can use Apex callouts through a Salesforce Named Credential.

### 19.2 Build steps in this repo

1. Create Account custom field metadata for ABN, ACN, ABR response values, and ABR audit fields.
2. Create Apex DTO/model classes.
3. Create Apex service for ABN normalization, checksum validation, callout construction, and XML parsing.
4. Create Apex Account update service with CRUD/FLS enforcement.
5. Create Apex controller exposed to LWC.
6. Create Apex unit tests and callout mocks.
7. Create the `abnCheckAction` Lightning Web Component screen quick action.
8. Create the Account quick action metadata.
9. Create the permission set with Account field permissions and Apex class access.
10. Run local formatting/linting where available.
11. Run Salesforce deployment validation against an authenticated org.
12. Add any build problems and fixes to section 21.

### 19.3 Manual Salesforce setup required by the user

The following setup contains org-specific or secret values and must be completed manually in Salesforce after metadata deployment.

1. Register for ABN Lookup web services at https://abr.business.gov.au/Documentation/WebServiceRegistration.
2. Store the emailed ABN Lookup authentication GUID in a secure password vault.
3. In Salesforce Setup, create External Credential `ABN_Lookup_EC`.
4. Add named principal `ABNLookup`.
5. Add authentication parameter `ABN_GUID` with the emailed GUID value.
6. Create Named Credential `ABN_Lookup` with URL `https://abr.business.gov.au/abrxmlsearch/AbrXmlSearch.asmx`.
7. Set the Named Credential to use External Credential `ABN_Lookup_EC`.
8. Enable `Allow Formulas in HTTP Body` on the Named Credential.
9. Do not enable `Generate Authorization Header`.
10. Grant External Credential principal access to the deployed `ABN Check User` permission set.
11. Assign `ABN Check User` to test users.
12. Add or confirm the `Check ABN` Account quick action appears on the relevant Account Lightning record page or page layout.
13. Run a smoke test from an Account with a known valid ABN.

### 19.4 Deployment commands

Validate deployment:

```powershell
sf project deploy validate --target-org <orgAlias> --source-dir force-app --test-level RunLocalTests --wait 30
```

Deploy:

```powershell
sf project deploy start --target-org <orgAlias> --source-dir force-app --test-level RunLocalTests --wait 30
```

Run tests:

```powershell
sf apex run test --target-org <orgAlias> --test-level RunLocalTests --wait 30
```

## 20. Build Progress

| Task | Status | Notes |
| --- | --- | --- |
| Add build task list to design document | Complete | Added section 19 |
| Add Account field metadata | Pending |  |
| Add Apex services/controllers/models | Pending |  |
| Add Apex tests | Pending |  |
| Add LWC screen quick action | Pending |  |
| Add Account quick action metadata | Pending |  |
| Add permission set metadata | Pending |  |
| Run local validation | Pending |  |
| Run Salesforce deployment validation | Pending | Requires authenticated org and manual Named Credential setup |

## 21. Error and Fix

| Date | Area | Error / issue | Fix / decision | Status |
| --- | --- | --- | --- | --- |
| 2026-04-29 | Source context | Existing `force-app/main/default` folders were present but contained no source metadata files. | Proceeded with a clean metadata build using the field names proposed in this document. | Closed |
| 2026-04-29 | PDF reference | `Documentation/Dev Diagrams - Page 3.pdf` rendered as a blank one-page PDF locally and PDFBox reported stream warnings. | Used the written workflow request and this solution design as the source of truth. | Closed |
