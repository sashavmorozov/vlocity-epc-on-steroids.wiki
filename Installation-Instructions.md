The _EPC on Steroids_ includes two key components:
1. A Google Spreadsheet where the catalog configuration is defined
2. Business logic residing in Salesforce/Vlocity that allows to create and update Vlocity records

The installation process consists of the following activities:
1. Installation of artifacts supporting the business logic in Salesforce/Vlocity
2. Making a copy of the _EPC on Steroids_ spreadsheet
3. Connecting the _EPC on Steroids_ spreadsheet to the Salesforce organization


## Prerequisites
1. Target Salesforce organization is available 
2. Vlocity Communication application is installed and appropriately configured 
3. Admin-level access is available for the person deploying the _EPC on Steroids_
4. Vlocity DX is installed on the machine from which the installation process is executed

> The _EPC on Steroids_ tool technically can be used with other Vlocity applications as well (e.g. Energy, Insurance), however, it was verified with Vlocity Communications only. Feel free to try out the tool with other Vlocity applications and share your experience
>
> If you never used Vlocity DX yet, this is a great opportunity to get familiar with the tool 


## Pre-Deployment Steps
1. Install _Vlocity DX_ on your local machine. You can use [this link](http://vlocity.s3-website-us-east-1.amazonaws.com/electron/index.html) to get the latest Vlocity DX release distributive
2. Download the latest available version of the application (zip) from the [Release History](https://github.com/sashavmorozov/vlocity-epc-on-steroids/releases) of the GitHub project. The description of each release includes a link to a corresponding _EPC on Steroids_ Google spreadsheet   

<kbd><img src="https://github.com/sashavmorozov/github-content/blob/master/vlocity-epc-on-steroids/installation-instructions/download-assets/step_1.png?raw=true" width="512"></kbd>

>  
> Note: The structure and automation scripts in the EPC on Steroids Google spreadsheet may change, so older versions of the spreadsheet may not support certain functions introduced in newer versions EPC on Steroids. Make sure you use compatible versions of the Salesforce-side artifacts (the backend) and the Google Spreadsheet-side artifacts (the frontend)
>  


## Connected Application Configuration
A _connected application_ artifact is required to enable communication between the _EPC on Steroids_ spreadsheet (an application running on Google Apps Script) and a Salesforce organization. Use the following instructions to create a new connected application. If you already created a connected application (e.g. as a part of the previous installation), please verify that the application configuration matches the configuration listed below.   

>
> Starting with EPC on Steroids v0.5, the creation of a connected application artifact will become a manual step in the installation process. This was done to address an issue with automated deployment where application redeployment (or application upgrade) was failing because of the way how Salesforce manages uniquely generated keys for (consumer key and secret) for connected applications. 
> On the bright side, the connected application for EPC on Steroids is very unlikely to change in the future, so this is likely going to be a one-time operation.
>   

**In Salesforce organization:**
1. Go to _Setup_ > _Apps_ > _App Manager_
2. Click the _New Connected App_ button
3. Use the following values to fill the form. If a particular field is not explicitly mentioned in the table below - leave a default value

| #  | Property                   | Value                            |
| -- | -------------------------- | -------------------------------- |
| 1  | Connected App Name         | Vlocity EPC on Steroids          |
| 2  | API Name                   | Vlocity_EPC_on_Steroids          |
| 3  | Contact Email              | _your email address_             |
| 4  | Logo Image URL             | https://github.com/sashavmorozov/vlocity-epc-on-steroids/blob/master/resources/icons/icons8-pill-100.png?raw=true |
| 5  | Enable OAuth Settings      | True (checked)                   |
| 6  | Callback URL               | https://stub.dub                 |
| 7  | Selected OAuth Scopes      | Full access (full), Perform requests on your behalf at any time (refresh_token, offline_access)     |

<kbd><img src="https://github.com/sashavmorozov/github-content/blob/master/vlocity-epc-on-steroids/installation-instructions/create-connected-app/step_1.png?raw=true" width="512"></kbd>   

4. Copy the `Consumer Key` and `Consumer Secret` values and paste them into a text editor. We will need to provide them to the spreadsheet a bit later. Make sure you do not accidentally copy any space or newline symbols  

<kbd><img src="https://github.com/sashavmorozov/github-content/blob/master/vlocity-epc-on-steroids/installation-instructions/create-connected-app/step_2.png?raw=true" width="512"></kbd>   

5. In the _EPS on Steroids_ connected application, click the _Manage_ button
6. Verify that the following fields are set up as listed below   

| #  | Property                   | Value                            |
| -- | -------------------------- | -------------------------------- |
| 1  | Permitted Users            | All users may self-authorize     |
| 2  | IP Relaxation              | Relax IP restrictions            |
| 3  | Refresh Token Policy       | Refresh token is valid until revoked    |

   
<kbd><img src="https://github.com/sashavmorozov/github-content/blob/master/vlocity-epc-on-steroids/installation-instructions/create-connected-app/step_3.png?raw=true" width="512"></kbd> 

7. If not, click the _Edit Policies_ button and update the fields accordingly   

>  
> If you find these settings going against the policies used for your organization - feel free to leave the settings as-is but be prepared to manually vet users and incoming IP addresses.
>  

8. We will need to make a little touch to the connected application a little later, so keep the tab in your browser open   

## Business Logic Deployment
1. Unpack the downloaded application package to a preferred location on your local machine
2. Configure _Vlocity DX_ to use the selected location as `Source` and your Salesforce organization as `Target`  

<kbd><img src="https://github.com/sashavmorozov/github-content/blob/master/vlocity-epc-on-steroids/installation-instructions/deploy-eos/step_1.png?raw=true" width="512"></kbd>

2. Configure Vlocity DX project to process 
 - Vlocity types:
    - DataRaptor
    - IntegrationProcedure
 - Salesforce types:
    - ApexClass
    - CustomField
    - Profile

<kbd><img src="https://github.com/sashavmorozov/github-content/blob/master/vlocity-epc-on-steroids/installation-instructions/deploy-eos/step_2.png?raw=true" width="512"></kbd>

3. Wait while Vlocity DX compares configurations of the source (the repository) and the target (the organization)  

4. Choose all artifacts in the source and click the `Migrate with Dependencies` button  
  
<kbd><img src="https://github.com/sashavmorozov/github-content/blob/master/vlocity-epc-on-steroids/installation-instructions/deploy-eos/step_3.png?raw=true" width="512"></kbd> 

5. Wait while Vlocity DX deploys source artifacts to the target environment. This can take some time  

<kbd><img src="https://github.com/sashavmorozov/github-content/blob/master/vlocity-epc-on-steroids/installation-instructions/deploy-eos/step_4.png?raw=true" width="512"></kbd>

6. Check that all source artifacts are tagged as `Migrated`  

<kbd><img src="https://github.com/sashavmorozov/github-content/blob/master/vlocity-epc-on-steroids/installation-instructions/deploy-eos/step_5.png?raw=true" width="512"></kbd>

6. This part of the installation is considered complete

## Making a Copy of the _EPC on Steroids_ Spreadsheet
1. Open the latest compatible version of the _EPC on Steroids_ spreadsheet using a preferred browser. Every _EPC on Steroids_ release has a reference to a corresponding spreadsheet artifact. Look for a link in the [Release History](https://github.com/sashavmorozov/vlocity-epc-on-steroids/releases) of the GitHub project   

<kbd><img src="https://github.com/sashavmorozov/github-content/blob/master/vlocity-epc-on-steroids/installation-instructions/download-assets/step_1.png?raw=true" width="512"></kbd>   


2. Copy the template spreadsheet following _File_ > _Make a Copy_ in the menu bar  

<kbd><img src="https://github.com/sashavmorozov/github-content/blob/master/vlocity-epc-on-steroids/installation-instructions/copy-spreadsheet/step_1.png?raw=true" width="512"></kbd>  

3. Specify the target name and location for your spreadsheet  

<kbd><img src="https://github.com/sashavmorozov/github-content/blob/master/vlocity-epc-on-steroids/installation-instructions/copy-spreadsheet/step_2.png?raw=true" width="512"></kbd>  

Almost set. The spreadsheet is copied over together with an associated script project, a little touch will be required closer to the end of the process.

## Connecting the EPC on Steroids Spreadsheet and the Target Salesforce Organization
The _EPC on Steroids_ application uses the OAuth2.0 authorization protocol to allow to securely access and manipulate (push and pull) data stored in the Salesforce organization (e.g. products, attributes, pricing configuration, etc.). 

**In the Spreadsheet**:
For this step, we will need `Consumer Key` and `Customer Secret` values you previously copied to a text editor when configuring a connected application in your Salesforce organization

1. In the menu bar, choose _Catalog Scripts_ > _Security_ > _Configure connection to Salesforce_

>
> If you are running a script for the first time, you may be asked to authorize the script to run. Follow the wizard's instructions  
>

<kbd><img src="https://github.com/sashavmorozov/github-content/blob/master/vlocity-epc-on-steroids/installation-instructions/connect-spreadsheet-sfdc/step_1.png?raw=true" width="512"></kbd>   


2. Use the previously generated `Consumer Key` and `Customer Secret` values to fill the form, choose the type of your Salesforce organization (Production or Sandbox)

<kbd><img src="https://github.com/sashavmorozov/github-content/blob/master/vlocity-epc-on-steroids/installation-instructions/connect-spreadsheet-sfdc/step_2.png?raw=true" width="512"></kbd>

3. In the menu bar, choose _Tools_ > _Script editor_
4. In the script editor menu bar, choose _Publish_ > _Deploy as webapp..._ 
5. Click the `Update` button  

<kbd><img src="https://github.com/sashavmorozov/github-content/blob/master/vlocity-epc-on-steroids/installation-instructions/connect-spreadsheet-sfdc/step_3.png?raw=true" width="512"></kbd> 

6. Return to the spreadsheet. You may close the Script editor, we will not need it anymore
7. In the menu bar, choose _Catalog Scripts_ > _Security_ > _Get Callback URL_  

<kbd><img src="https://github.com/sashavmorozov/github-content/blob/master/vlocity-epc-on-steroids/installation-instructions/connect-spreadsheet-sfdc/step_4.png?raw=true" width="512"></kbd>  

8. Copy the returned URL and paste it into a text editor. We will need it a bit later when setting up security settings in Salesforce

> The callback URL may look like https://script.google.com/a/vlocity.com/macros/s/AKfycbwnbqsaGyAm08Z9YR635SZvrrGZw4tps38kvtXwIdPo-CJysTp9o/exec/auth/callback
> 
> If requested, authorize the script to execute, follow the provided instructions

**In Salesforce organization:**
1. Go to _Setup_ > _Apps_ > _App Manager_
2. Chose the **View** operation for the _EPC on Steroids_ connected application  

<kbd><img src="https://github.com/sashavmorozov/github-content/blob/master/vlocity-epc-on-steroids/installation-instructions/connect-spreadsheet-sfdc/step_5.png?raw=true" width="512"></kbd>   

3. Put the Callback URL from the previous step into the `Callback URL` field of the connected application. This is required to set up the authorization process  

<kbd><img src="https://github.com/sashavmorozov/github-content/blob/master/vlocity-epc-on-steroids/installation-instructions/connect-spreadsheet-sfdc/step_6.png?raw=true" width="512"></kbd>     

>
> The changes to a connected app may take 2-10 minutes to settle. A good moment to have a coffee ☕
>


All set. The spreadsheet business logic is up and running and the authorization process should flow smoothly.

> 
> This installation instruction step will be improved soon
>

## Authorization Test Run
1. Open the _EPC on Steroids_ spreadsheet
2. In the menu bar, choose _Catalog Scripts_ > _Security_ > _Connect to Salesforce_
3. In the opened dialog, click the `Authorize` button  

<kbd><img src="https://github.com/sashavmorozov/github-content/blob/master/vlocity-epc-on-steroids/installation-instructions/authorization-test/step_1.png?raw=true" width="512"></kbd>   

4. You will be redirected to a page requesting you to authorize access to Salesforce data from the Spreadsheet application. The process will automatically pick up the Salesforce organization you are currently working at (the one you are logged in if any)  

<kbd><img src="https://github.com/sashavmorozov/github-content/blob/master/vlocity-epc-on-steroids/installation-instructions/authorization-test/step_2.png?raw=true" width="512"></kbd>   

5. Once authorized, you will be redirected to the authorization confirmation page  

<kbd><img src="https://github.com/sashavmorozov/github-content/blob/master/vlocity-epc-on-steroids/installation-instructions/authorization-test/step_3.png?raw=true" width="512"></kbd>   

## Data Loading Test Run
1. Open the _EPC on Steroids_ spreadsheet
2. Check (tick) one of the rows in the Offerings tab  
  
`UPDATE PIC`   

<kbd><img src="https://github.com/sashavmorozov/github-content/blob/master/vlocity-epc-on-steroids/installation-instructions/data-load-test/step_1.png?raw=true" width="512"></kbd>     

4. From the menu bar, choose _Catalog Scripts_ > Load only checked rows to Vlocity EPC_  

`UPDATE PIC`   

<kbd><img src="https://github.com/sashavmorozov/github-content/blob/master/vlocity-epc-on-steroids/installation-instructions/data-load-test/step_2.png?raw=true" width="512"></kbd>     

5. Once the process is completed, look up the created record in the target Salesforce organization  
  
<kbd><img src="https://github.com/sashavmorozov/github-content/blob/master/vlocity-epc-on-steroids/installation-instructions/data-load-test/step_3.png?raw=true" width="512"></kbd>     



## Other Notes

## Dependencies
The _EPC on Steroids_ application includes a set of generic functions to manipulate with Vlocity catalog data structures (including maintenance functions). As an example, one can regenerate the infamous `JSON_Attribute__c` field for a given product record; or regenerate UI layouts for a given object type. These functions are not specific for the _EPC on Steroids_ toolkit and are defined in a separate repository, Vlocity Utilities, with other common useful functions.

To use all automation capabilities, you need to install Vlocity Utilities as well (https://github.com/sashavmorozov/vlocity-utilities)

## Potential Deployment Issues
1. Sandbox Salesforce organizations may reach limits in the number of created applications. Make sure that you can create at least one additional application within the target Salesforce organization
2. You may see issues with the authorization process if you try to authorize the application during those 2-10 minutes that are needed by Salesforce to apply changes for your connected app. A message may include words like "invalid callback URL". Take another cup of coffee ☕ and repeat
3. We also saw some situations when the connection could not be established due to IP filtering and other networking/firewall settings. Share your case and we will help to get through
4. For all other unusual exceptions - post a question in **#epc-on-steroids** channel in slack or shoot an email to epc-on-steroids@vlocity.com   

Happy catalog configuration!