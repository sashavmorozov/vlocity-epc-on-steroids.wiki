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
2. Download the latest available release from the [Release History](https://github.com/sashavmorozov/vlocity-epc-on-steroids/releases)

> Alternatively, you can clone the [EPC on Steroids repository](https://github.com/sashavmorozov/vlocity-epc-on-steroids) to your local machine using a preferred set of tools. This will be the latest state of the application artifacts, however, some experimental (work in progress) features may be included

## Business Logic Deployment
1. Configure _Vlocity DX_ to use the cloned repository as `Source` and your Salesforce organization as `Target`  

<kbd><img src="https://github.com/sashavmorozov/github-content/blob/master/vlocity-epc-on-steroids/installation-instructions/deploy-eos/step_1.png?raw=true" width="512"></kbd>

2. Configure Vlocity DX project to consider 
 - Vlocity types:
    - DataRaptor
    - IntegrationProcedure
 - Salesforce types:
    - ApexClass
    - ConnectedApp  

<kbd><img src="https://github.com/sashavmorozov/github-content/blob/master/vlocity-epc-on-steroids/installation-instructions/deploy-eos/step_2.png?raw=true" width="512"></kbd>

3. Wait while Vlocity DX compares configurations of the source (the repository) and the target (the organization)  

4. Choose all artifacts in the source and click the `Migrate with Dependencies` button  
  
>
> ⚠ If you are deploying to a Salesforce organization where the EPC on Steroids is already installed (for example, you are updating a previously installed application), **uncheck the ConnectedApp artifact**. An attempt to redeploy a connected application will fail and make the installation unsuccessful
>  


<kbd><img src="https://github.com/sashavmorozov/github-content/blob/master/vlocity-epc-on-steroids/installation-instructions/deploy-eos/step_3.png?raw=true" width="512"></kbd> 

5. Wait while Vlocity DX deploys source artifacts to the target environment. This can take some time  

<kbd><img src="https://github.com/sashavmorozov/github-content/blob/master/vlocity-epc-on-steroids/installation-instructions/deploy-eos/step_4.png?raw=true" width="512"></kbd>

6. Check that all source artifacts are tagged as `Migrated`  

<kbd><img src="https://github.com/sashavmorozov/github-content/blob/master/vlocity-epc-on-steroids/installation-instructions/deploy-eos/step_5.png?raw=true" width="512"></kbd>

## Making a Copy of the _EPC on Steroids_ Spreadsheet
1. Open the latest version of the _EPC on Steroids_ spreadsheet. You can get the latest version at https://drive.google.com/drive/u/1/folders/1MRtvJw36zvEyvVKs-yIWdXZSV3TMjjrf
2. Copy the template spreadsheet following _File_ > _Make a Copy_ in the menu bar  

<kbd><img src="https://github.com/sashavmorozov/github-content/blob/master/vlocity-epc-on-steroids/installation-instructions/copy-spreadsheet/step_1.png?raw=true" width="512"></kbd>  

3. Specify the target name and location for your spreadsheet  

<kbd><img src="https://github.com/sashavmorozov/github-content/blob/master/vlocity-epc-on-steroids/installation-instructions/copy-spreadsheet/step_2.png?raw=true" width="512"></kbd>  

Almost set. The spreadsheet is copied over together with an associated script project, a little touch will be required closer to the end of the process.

## Connecting the _EPC on Steroids_ Spreadsheet and the Target Salesforce Organization
The _EPC on Steroids_ uses the OAuth2.0 authorization protocol to allow to securely access and manipulate data stored in the Salesforce organization (e.g. products, attributes, pricing configuration, etc.). 

**In the Spreadsheet**:
1. In the menu bar, choose _Catalog Scripts_ > _Security_ > _Get Callback URL_  

<kbd><img src="https://github.com/sashavmorozov/github-content/blob/master/vlocity-epc-on-steroids/installation-instructions/connect-spreadsheet-sfdc/step_1.png?raw=true" width="512"></kbd>   

2. Copy the returned URL and paste it into a text editor. We will need it a bit later when setting up security settings in Salesforce

> The callback URL may look like https://script.google.com/a/vlocity.com/macros/s/AKfycbwnbqsaGyAm08Z9YR635SZvrrGZw4tps38kvtXwIdPo-CJysTp9o/exec/auth/callback
> 
> If requested, authorize the script to execute, follow the provided instructions

**In Salesforce organization:**
1. Go to _Setup_ > _Apps_ > _App Manager_
2. Chose the **View** operation for the _EPC on Steroids_ connected application  

<kbd><img src="https://github.com/sashavmorozov/github-content/blob/master/vlocity-epc-on-steroids/installation-instructions/connect-spreadsheet-sfdc/step_2.png?raw=true" width="512"></kbd>   

3. Put the Callback URL from the previous step into the `Callback URL` field of the connected application. This is required to set up the authorization process  

<kbd><img src="https://github.com/sashavmorozov/github-content/blob/master/vlocity-epc-on-steroids/installation-instructions/connect-spreadsheet-sfdc/step_3.png?raw=true" width="512"></kbd>    

4. Copy the `Consumer Key` and `Consumer Secret` values and paste them into a text editor. We will need to provide them to the spreadsheet a bit later  

<kbd><img src="https://github.com/sashavmorozov/github-content/blob/master/vlocity-epc-on-steroids/installation-instructions/connect-spreadsheet-sfdc/step_4.png?raw=true" width="512"></kbd>  

>
> The changes to a connected app may take 2-10 minutes to settle. A good moment to have a coffee ☕
>

**Return to the Spreadsheet:**
1. In the menu bar, choose _Tools_ > _Script editor_
2. Open the `Configuration` module
3. Set the properties listed in the file according to values from your organization. Save the changes:
 * _organizationType_: `production` or `sandbox`
 * _customerKey_: `Consumer Key` you obtained in the previous section
 * _customerSecret_: `Consumer Secret` you obtained in the previous section  

<kbd><img src="https://github.com/sashavmorozov/github-content/blob/master/vlocity-epc-on-steroids/installation-instructions/connect-spreadsheet-sfdc/step_5.png?raw=true" width="512"></kbd>   

4. In the menu bar, choose _Tools_ > _Script editor_ 
5. In the script editor menu bar, choose _Publish_ > _Deploy as webapp..._ 
6. Click the `Update` button  

<kbd><img src="https://github.com/sashavmorozov/github-content/blob/master/vlocity-epc-on-steroids/installation-instructions/copy-spreadsheet/step_3.png?raw=true" width="512"></kbd>  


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
`TODO: ADD ILLUSTRATIONS HERE`
1. Open the _EPC on Steroids_ spreadsheet
2. Create a new entry in the `Offerings` tab of the spreadsheet
3. Select the entire row corresponding to the new offering  
  
<kbd><img src="https://github.com/sashavmorozov/github-content/blob/master/vlocity-epc-on-steroids/installation-instructions/data-load-test/step_1.png?raw=true" width="512"></kbd>     

4. From the menu bar, choose _Catalog Scripts_ > Load Selected Rows to Vlocity EPC_  
  
<kbd><img src="https://github.com/sashavmorozov/github-content/blob/master/vlocity-epc-on-steroids/installation-instructions/data-load-test/step_2.png?raw=true" width="512"></kbd>     

5. Once the process is completed, look up the created record in the target Salesforce organization  
  
<kbd><img src="https://github.com/sashavmorozov/github-content/blob/master/vlocity-epc-on-steroids/installation-instructions/data-load-test/step_3.png?raw=true" width="512"></kbd>     



## Other Notes

## Potential Deployment Issues
1. Sandbox Salesforce organizations may reach limits in the number of created applications. Make sure that you can create at least one additional application within the target Salesforce organization
2. You may see issues with the authorization process if you try to authorize the application during those 2-10 minutes that are needed by Salesforce to apply changes for your connected app. A message may include words like "invalid callback URL". Take another cup of coffee ☕ and repeat
3. For all other unusual exceptions - post a question in **epc-on-steroids** channel in slack