# INPROGRESS

>  
> This article may need adjustment after the improvements in the authentication approach
>  

## Purpose
The _EPC on Steroids spreadsheet_ where you define catalog structure is technically an external application for a Salesforce CRM application. To enable the loading process from the spreadsheet to a Salesforce organization (where Vlocity Communication is installed), you need to "connect" the spreadsheet and a target Salesforce application. 

At this moment, an EPC on Steroids spreadsheet can be connected to a single Salesforce organization at a time. If you need to be able to push configurations to different Salesforce organizations, you will need to switch between the organizations.

## Pre-requisites
1. EPC on Steroids is deployed to the target Salesforce organization
2. EPC on Steroids _connected application_ is configured on the target Salesforce organization  

![](https://github.com/sashavmorozov/github-content/blob/master/stub-content/good-afternoon-placeholder.png?raw=true)

## Generate Access Token  

To grant access to the Salesforce organization, we will use [OAuth 2.0 Username-Password Flow](https://help.salesforce.com/articleView?id=remoteaccess_oauth_username_password_flow.htm&type=5) approach. This pattern requires to generate a unique access key (token) for a client (i.e. our spreadsheet). The process is a little cumbersome but once it is done once - everything will work perfectly.  

1. To generate a token, a user will need the following key bits of information  
  * _username_ - the login you use to access your Salesforce organization
  * _password_ - the password for the account above
  * _customerKey_ - Consumer Key value from the _EPC on Steroids_ connected application 
  * _customerSecret_ - Consumer Secret value from the _EPC on Steroids_ connected application
  * url - use
    * 'https://test.salesforce.com/services/oauth2/token' for a sandbox organization 
    * 'https://login.salesforce.com/services/oauth2/token' for a production organization  
 
2. Using the values listed above, issue a HTTP POST request to the **url**. The payload should follow the following pattern:  
``js

``

Here is an example of a payload that can be submitted to Salesforce's authentication endpoint (*url*):
>
> grant_type=password&client_id=3MVG9lKcPoNINVBIPJjdw1J9LLM82HnFVVX19KY1uA5mu0QqEWhqKpoW3svG3XHrXDiCQjK1mdgAvhCscA9GE&client_secret=1955279925675241571&username=testuser%40salesforce.com&password=mypassword
>



***

## Generate Access Token Directly from the Spreadsheet  

Alternatively, you can generate a token directly from the spreadsheet. This is an easier but less recommended approach.


1. Open the _EPC on Steroids_ spreadsheet
2. Open the Google Scripts project attached to the spreadsheet following _Tools > Script editor_ in the menu
3. In the _generateAccessToken_ function, provide the following properties:
  * _username_ - the login you use to access your Salesforce organization
  * _password_ - the password for the account above
  * _customerKey_ - Consumer Key value from the _EPC on Steroids_ connected application 
  * _customerSecret_ - Consumer Secret value from the _EPC on Steroids_ connected application
  * url - use
    * 'https://test.salesforce.com/services/oauth2/token' for a sandbox organization 
    * 'https://login.salesforce.com/services/oauth2/token' for a production organization

Here is an example of a configuration to generate access token to a Sandbox environment:  

```js
function generateAccessToken() {
    var customerKey = 'yyyyyyyy';
    var customerSecret = 'xxxxxxx';
    var username = 'lorem-ipsum@vlocity.demo.tefsandbox';
    var password = 'dolor@sit-amet';
    var url = 'https://test.salesforce.com/services/oauth2/token';
    ...
}
```
  
4. Execute the _generateAccessToken_ function

## Verify Connection Configuration

Once the configuration is completed, you can verify that everything is set up correctly and the connection is enabled.

1. Run the _generateAccessToken_ method from the script project attached to the spreadsheet
2. Open the console log (follow _View > Logs_ in the taskbar) and check the response from your Salesforce organization. A successful response looks similar to an example below
```json
{
    "access_token": "00D2f0000000MQs!XQYAQLOWjsq9d3WD.8oTDYsAQsdB1rSrExbGZSXJqTJM188rg7prgRAKCfntpzk9EEGJFWlCefuW0ICXF9K7p5xqky4B.Bxo",
    "instance_url": "https://vlocityrocks--tefsandbox.my.salesforce.com",
    "id": "https://test.salesforce.com/id/00D2f0000000MQsEAM/0052E00000IIn5uQAD",
    "token_type": "Bearer",
    "issued_at": "1569418364407",
    "signature": "qApDowFQy6+9T9SXRlxkkV5dUyET5HwYmGcdqfZ138o="
}
```

The key is to verify that the _access_token_ value is populated with some non-error value.

For reference, an unsuccessful authentication response looks similar to an example below:
```json
{
    "error": "invalid_client_id",
    "error_description": "client identifier invalid"
}
```

## Troubleshooting
If you are unable to get the successful output from the verification process, consider the following options:
1. Wait for 10 minutes. Sometimes, the Salesforce platform needs some time to propagate all changes related to the configuration of a new connected application. Take a walk or a coffee and try again in 10 minutes
2. Verify values of credential properties (check spaces and typos; perhaps you recently changed user password?)
