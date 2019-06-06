## Prerequisites:
1. Setup vendor application on the [Developer Hub](https://developer.service.hmrc.gov.uk/api-documentation/docs/api) for the Sandbox environment

2. Subscribe the application to [Individual Losses (MTD)](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/individual-losses-api/1.0), [Create Test User](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/api-platform-test-user/1.0), [Agent Authorisation](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/agent-authorisation-api/1.0), [Agent Authorisation Test Support](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/agent-authorisation-test-support-api/1.0)

## Steps:
1. Create an agent using the `/agents` Create Test User endpoint ([Documentation](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/api-platform-test-user/1.0))

   Example response:
   ```
   {
    "userId": "502831550176",
    "password": "Qje4Ty4c2cid",
    "userFullName": "Dale Mansell",
    "emailAddress": "dale.mansell@example.com",
    "agentServicesAccountNumber": "ZARN0664264"
   }
   ```

***

2. Create a client using the `/individuals` Create Test User endpoint ([Documentation](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/api-platform-test-user/1.0))

   Example response
   ```
   {
    "userId": "629875255604",
    "password": "tjo3Snqzubre",
    "userFullName": "Parker Lee",
    "emailAddress": "parker.lee@example.com",
    "individualDetails": {
        "firstName": "Parker",
        "lastName": "Lee",
        "dateOfBirth": "2001-08-11",
        "address": {
            "line1": "33 Gloucester Place",
            "line2": "Glasgow",
            "postcode": "TS25 1PA"
        }
    },
    "nino": "CP497644D",
    "mtdItId": "XNIT00124733050"
   }
   ```

***

3. Grant authority for your vendor application to act on behalf of the agent ([Documentation](https://developer.service.hmrc.gov.uk/api-documentation/docs/authorisation/user-restricted-endpoints))

   Navigate to the grant authority URL

   * The scope `write:sent-invitations` is necessary to setup agent client relationships
   * Use your application `client_id`
   * Use your application `redirect_uri` <br><br>

   ```
   https://test-api.service.hmrc.gov.uk/
     oauth/authorize?response_type=code
       &client_id=
         &scope=read:self-assessment+write:self-assessment+write:sent-invitations
           &redirect_uri=
   ```

   Login with the agent's `userId` and `password` to grant authority

***

4. Retrieve access token with `/oauth/token` endpoint ([Documentation](https://developer.service.hmrc.gov.uk/api-documentation/docs/authorisation/user-restricted-endpoints))

   Example response:
   ```
   {
    "access_token": "661a961bacea332f852d397a2dafc83",
    "refresh_token": "dbebf893f08bcb18bb91311a6a952881",
    "expires_in": 14400,
    "scope": "read:self-assessment write:sent-invitations write:self-assessment",
    "token_type": "bearer"
   }
   ```

***

5. Create an agent client relationship invitation ([Documentation](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/agent-authorisation-api/1.0))

   Use the **Create a new authorisation** endpoint
   
   * Use the agent's arn `agentServicesAccountNumber` from step 1
   * Use the client's clientId `nino` and knownFact `postcode` from step 2
   * Use the agent's Authorization token `access_token` from step 4

   **POST** `/agents/{arn}/invitations`

   Example request for individual clients:
   ```
   {
     "service": ["MTD-IT"],
     "clientType":"personal",
     "clientIdType": "ni",
     "clientId": "JS964804B",
     "knownFact": "TS23 1PA"
   }
   ```

   Successful request will return a `Location` header containing the invitation `id`

***

6. Accept an agent client relationship invitation ([Documentation](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/agent-authorisation-test-support-api/1.0))

   Use the **Accept an invitation created** endpoint

   **PUT** `/agent-authorisation-test-support/invitations/{id}`

   * Use the relationship `id` returned in step 5

***

7. Using the individual-losses-api with an agent ([Documentation](https://developer.service.hmrc.gov.uk/api-documentation/docs/api/service/individual-losses-api/1.0))

   * Use agent's Authorization `access_token` returned in step 4
   * Use client's `nino` from step 2
