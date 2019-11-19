The _EPC on Steroids_ includes two key components:
1. A Google Spreadsheet where the catalog configuration is defined
2. Business logic residing in Salesforce/Vlocity that allows to create and update Vlocity records

Installation process consists of the following activities:
1. Installation of artifacts supporting the business logic in Salesforce/Vlocity
2. Making a copy of the _EPC on Steroids_ spreasheet
3. Connecting the _EPC on Steroids_ spreadsheet to the Salesforce organization

## Prerequisites
1. Target Salesforce organization is available 
2. Vlocity Communication application is installed and configured 
3. A user have access (user record with appropriate permissions, certain administration privileges are needed) to the target Salesforce organization
4. Vlocity DX is installed on the machine from which the installation process is executed

> The _EPC on Steroids_ tool technically can be used with other Vlocity applications as well (e.g. Energy, Insurance), however it was verified with Vlocity Communications only. Feel free to try out the tool with other Vlocity applications and share your experience

> If you never used Vlocity DX yet, this is a great opportunity to get familiar with the tool 


## Pre-Deployment Steps
1. Install _Vlocity DX_ on your local machine. You can use [this link](http://vlocity.s3-website-us-east-1.amazonaws.com/electron/index.html) to get the latest Vlocity DX release distributive
2. Clone the _EPC on Steroids_ repository (https://github.com/sashavmorozov/vlocity-epc-on-steroids) to your local machine using a preferred set of tools. You can even simply download the repository to your local machine from repository web interface

## Business Logic Deployment Steps
1. Configure _Vlocity DX_ to use the cloned repository as a source
![](https://raw.githubusercontent.com/sashavmorozov/github-content/master/ConfigureVDX_1.png)
2. Configure Vlocity DX to use the target Salesforce organization as the target
3. Wait while Vlocity DX compares configurations of the source (the repository) and the target (the organization)
4. Choose all artifacts in the source and click the `Migrate with Dependencies` button
5. Wait while Vlocity DX deploys source artifacts to the target environment. This can take some time
6. Check that all source artifacts are tagged as `Migrated`

## Making a Copy of the _EPC on Steroids_ Spreadsheet
1. `KKEKEKE > MAKE A COPY FROM EXISTING ARTICLE`

## Connecting the _EPC on Steroids_ Spreadsheet and the Target Salesforce Organization
The _EPC on Steroids_ uses OAuth2.0 authorization protocol to allow to securely access and manipulate with data stored in Salesforce organization (e.g. products, attributes, pricing configuration, etc.). 

In the Spreadsheet:
1. Go to Tools > Scripts
2. Open the Authorization module and run the `getCallbackUrl` functon. The result may look like `XXXXXX`.
3. Copy the returned value and paste it into a text editor. We will need it a bit later when setting up security settings in Salesforce

In Salesforce:
1. Go to Apps > EPC on Steroids > View
2. Put the `callback URL` from the previous step into the `callback URL` field of the connected application. This is required to set up the authorization process
3. Copy the `customerKey` value pand aste it into a text editor. We will need to provide it to the spreadsheet a bit later

Return to the Spreadsheet:
1. Go to Tools > Scripts
2. Open the `Configuration` module
3. Set the properties listed in the file according values from your organization:
 * organizationType: `production` or `sandbox`
 * customerKey: `customerKey` you obtained in the previous section
 * customerSecret: `Customer Secret` you obtained in the previous section
 * deploymentId: ID of the web app. You can get it from _Publish_ > _Deploy as web app..._ > `XOXOXOXO`

## Authorization Test Run
1. Open the _EPC on Steroids_ spreadsheet
2. From the Navigation Bar, choose _Catalog Scripts_ > _Security_ > _Connect to Salesforce_
3. In the opened side bar, click the `Authorize` button
4. You will be redirected to a page requesting you to authorize access to Salesforce data from the Spreadsheet application
5. Once authorized, you will be redirected to the authorization confirmation page. 

## Data Loading Test Run
1. Open the _EPC on Steroids_ spreadsheet
2. Create a new entry in the `Offerings` tab of the spreadsheet
3. Select the entire row corresponding to the new offering
4. From the Navigation Bar, choose _Catalog Scripts_ > _Security_ > Load Selected Rows to Vlocity EPC_
5. Once the process is completed, look up the created record in the target Salesforce organization



## Other Notes

## Potential Deployment Issues
1. Sandbox Salesforce organizations may reach limits in the number of created applications. Make sure that you can create at least one additional application within the target Salesforce organization. 