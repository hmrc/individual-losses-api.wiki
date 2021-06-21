## 21st June 2021
**:wrench: Adjusted Documentation for Endpoints**
  * Removed duplication of Regex in **businessId** field description

## 7th June 2021

🔧 Dependency updates & Play 28 migration - No functional changes.

## 19th April 2021
🎉 **v2.0 endpoints released into Production** - [v2.0 Documentation](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/individual-losses-api/2.0)
<br>Includes support for foreign property

## 9th April 2020
**:wrench: Modified List Loss Claims Endpoint** `v1.0` `Testable in Sandbox`
 * Added new Query Parameter claimType
 * Added new Error FORMAT_CLAIM_TYPE
 * Added new Field sequence to Response

## 16th December 2019
**🎉 Released v1.0 to Production** `v1.0` `Deployed to Production`

## 10th October 2019
**:wrench: Modified RULE_TAX_YEAR error** `v1.0` `Testable in Sandbox`
 * Error RULE_TAX_YEAR_EXCEEDED updated to RULE_TAX_YEAR_INVALID to better explain the scenario
 * Affected endpoints:
   * List Brought Forward Loss
   * Create Brought Forward Loss
   * List Loss Claims
   * Create Loss Claims

## 24th October 2019
**🎣 Alignment - Create a Loss Claim** `v1.0` `Testable in Sandbox`
 * Error RULE_TYPE_OF_CLAIM_INVALID used when `carry-forward` claims are made against `uk-property-non-fhl` losses

## 16th October 2019
**📦 Internal updates to:**
* Create, Delete, Amend Brought Forward Loss: add auditing 
* Create, Delete, Amend Loss Claim: add auditing 

## 14th October 2019
**📦Updates to all endpoints** `v1.0` `Documentation and Testable in Sandbox`
 * Implemented HATEOAS links on responses from all endpoints (except Delete) for Brought Forward Losses and Loss Claims

## 19th September 2019
**🎣 Alignment - Create a Loss Claim** `v1.0` `Testable in Sandbox`
 * Error RULE_NO_ACTIVE_ACCOUNTING_PERIOD changed to RULE_ NO_ACCOUNTING_PERIOD

## 15th August 2019
**📦 Internal updates to:**
* All endpoints.

**🎣 Alignment - all endpoints** `v1.0` `Testable in Sandbox`
 * Reword MATCHING_RESOURCE_NOT_FOUND error documentation 

**🎣 Alignment - Delete a Brought Forward Loss** `v1.0` `Testable in Sandbox`
 * Reword RULE_DELETE_AFTER_CRYSTALLISATION error documentation for Delete

## 31st July 2019
**🎉 Released 1 endpoint to Sandbox** `v1.0` `Testable in Sandbox`
  * List Loss Claims

**🎣 Alignment - Create a Loss Claim** `v1.0` `Testable in Sandbox`
 * Reword RULE_TYPE_OF_CLAIM_INVALID error message.
 * Reword FORMAT_TAX_YEAR error documentation.
 * Added new rule 'RULE_PERIOD_NOT_ENDED'.

## 30th July 2019
**🎉 Released 1 endpoint to Sandbox** `v1.0` `Testable in Sandbox`
  * Amend a Loss Claim

**🎣 Alignment - Amend a Brought Forward Loss** `v1.0` `Testable in Sandbox`
  * Increased minimum tax year to 2018-19, change is reflected in the documentation.
  * 'lastModified' is now surfaced in the response.
  * Added new rule 'RULE_NO_CHANGE'.


## 26th July 2019
**🎣 Alignment - Create a Brought Forward Loss** `v1.0` `Testable in Sandbox`
  * Increased minimum tax year to 2018-19, change is reflected in the documentation.

## 

## 22nd July 2019
**🎉 Released 1 endpoint to Sandbox** `v1.0` `Testable in Sandbox`
  * Delete a Loss Claim

**🎣 Alignment**
  * List Brought Forward Losses

## 

## 16th July 2019
**🎉 Released 1 endpoint to Sandbox** `v1.0` `Testable in Sandbox`
  * Retrieve a Loss Claim

## 

## 12th July 2019
**🎉 Released 1 endpoint to Sandbox** `v1.0` `Testable in Sandbox`
  * Create a Loss Claim

## 

## 10th July 2019
**🎉 Released 1 endpoint to Sandbox** `v1.0` `Testable in Sandbox`
  * List All Brought Forward Losses

## 

## 9th July 2019
**🎉 Released 1 endpoint to Sandbox** `v1.0` `Testable in Sandbox`
  * Retrieve a Brought Forward Loss

## 

## 4th July 2019 :us: 
**🎉 Released 3 endpoints to Sandbox** `v1.0` `Testable in Sandbox`
  * Create a Brought Forward Loss
  * Amend a Brought Forward Loss
  * Delete a Brought Forward Loss

## June 2019 

**:book: Published early Documentation for Losses endpoints** `v1.0` 
  * Create a Brought Forward Loss
  * Amend a Brought Forward Loss
  * Delete a Brought Forward 
  * Retrieve a Brought Forward Loss
  * List all Brought Forward Losses  
  * Create a Loss Claim
  * Amend a Loss Claim
  * Delete a Loss Claim
  * Retrieve a Loss Claim
  * List all Loss Claims