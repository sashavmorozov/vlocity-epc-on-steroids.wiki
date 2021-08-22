> 1. [Prerequisites](#prerequisites)
> 2. [Pre-Deployment Steps](#pre-deployment-steps)
> 3. [Business Logic Deployment](#business-logic-deployment)
> 4. [Making a Copy of the _EPC on Steroids_ Spreadsheet](#making-a-copy-of-the--epc-on-steroids--spreadsheet)
> 5. [Connecting the EPC on Steroids Spreadsheet and the Target Salesforce Organization](#connecting-the-epc-on-steroids-spreadsheet-and-the-target-salesforce-organization)
> 6. [Connected Application Configuration](#connected-application-configuration)
> 7. [Authorization Test Run](#authorization-test-run)
> 8. [Data Loading Test Run](#data-loading-test-run)
> 9. [Other Notes](#other-notes)
> 10. [Potential Deployment Issues](#potential-deployment-issues)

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

![image](https://user-images.githubusercontent.com/46906391/87883711-73878880-ca09-11ea-91b0-949d2645175c.png)

>  
> Note: The structure and automation scripts in the EPC on Steroids Google spreadsheet may change, so older versions of the spreadsheet may not support certain functions introduced in newer versions EPC on Steroids. Make sure you use compatible versions of the Salesforce-side artifacts (the backend) and the Google Spreadsheet-side artifacts (the frontend)
>  

## Business Logic Deployment
1. Unpack the downloaded application package to a preferred location on your local machine (e.g. desktop)
2. Configure _Vlocity DX_ to use the selected location as `Source` and your Salesforce organization as `Target`  

![image](https://user-images.githubusercontent.com/46906391/87883888-d2013680-ca0a-11ea-8212-ae0b88b9300c.png)


2. Configure Vlocity DX project to process 
 - Vlocity types:
    - DataRaptor
    - IntegrationProcedure
 - Salesforce types:
    - ApexClass
    - ConnectedApp
    - CustomField
    - Profile

![image](https://user-images.githubusercontent.com/46906391/87883934-20aed080-ca0b-11ea-87d3-aabc28004858.png)


3. Wait while Vlocity DX compares configurations of the source (the repository) and the target (the organization)  

4. Choose all artifacts in the source and click the `Migrate with Dependencies` button

> **Important Note**: If you already have a previous version of _EPC on Steroids_ on you Salesforce org, make sure you uncheck the connected application _EPC on Steroids_ in Vlocity DX. If the connected application is still checked and you are trying to redeploy it, the installation process will fail. No worries - no damage done. Just uncheck the connected app _EPC on Steroids_ and try one more time
  
![image](https://user-images.githubusercontent.com/46906391/87884022-a6328080-ca0b-11ea-8978-f56fc26b4219.png)
 

5. Wait while Vlocity DX deploys source artifacts to the target environment. This can take some time  

![image](https://user-images.githubusercontent.com/46906391/87884048-ce21e400-ca0b-11ea-8fcc-b3ec553e74eb.png)


6. Check that all source artifacts are tagged as `Migrated`  

> **Important Note**: If you already have a previous version of _EPC on Steroids_ on you Salesforce org, make sure you uncheck the connected application _EPC on Steroids_ in Vlocity DX. If the connected application is still checked and you are trying to redeploy it, the installation process will fail. No worries - no damage done. Just uncheck the connected app _EPC on Steroids_ and try one more time

Refer to [Typical Installation Issues](https://github.com/sashavmorozov/vlocity-epc-on-steroids/wiki/Installation.-Typical-Installation-Issues) if you have issues with this step


![image](https://user-images.githubusercontent.com/46906391/87884080-ff021900-ca0b-11ea-830f-70efd4214b2c.png)


6. This part of the installation is considered complete. If you observed some deployment errors, please refer to the FAQ for typical installation issues

## Making a Copy of the _EPC on Steroids_ Spreadsheet
1. Open the latest compatible version of the _EPC on Steroids_ spreadsheet using a preferred browser. Every _EPC on Steroids_ release has a reference to a corresponding spreadsheet artifact. Look for a link in the [Release History](https://github.com/sashavmorozov/vlocity-epc-on-steroids/releases) of the GitHub project   

![image](https://user-images.githubusercontent.com/46906391/87883711-73878880-ca09-11ea-91b0-949d2645175c.png)   


2. Copy the template spreadsheet following _File_ > _Make a Copy_ in the menu bar  

![image](https://user-images.githubusercontent.com/46906391/87884129-7f287e80-ca0c-11ea-81de-6432b783510a.png)
  

3. Specify the target name and location for your spreadsheet  

![image](https://user-images.githubusercontent.com/46906391/87884173-d2023600-ca0c-11ea-8328-14428b15a341.png)
  

Almost set. The spreadsheet is copied over together with an associated script project, a little touch will be required closer to the end of the process.

## Connecting the EPC on Steroids Spreadsheet and the Target Salesforce Organization
The _EPC on Steroids_ application uses the OAuth2.0 authorization protocol to allow to securely access and manipulate (push and pull) data stored in the Salesforce organization (e.g. products, attributes, pricing configuration, etc.). 

**In Salesforce organization:**
1. Go to _Setup_ > _Apps_ > _App Manager_
2. Chose the **View** operation for the _EPC on Steroids_ connected application  

![image](https://user-images.githubusercontent.com/46906391/87884454-92d4e480-ca0e-11ea-9b0d-59675c2ed444.png)
   

4. Copy the `Consumer Key` and `Consumer Secret` values and paste them into a text editor. We will need to provide them to the spreadsheet a bit later. Make sure you do not accidentally copy any space or newline symbols. Keep the tab open, we will come back to it shortly  

![image](https://user-images.githubusercontent.com/46906391/87883824-53a49480-ca0a-11ea-86e2-de29ffc64e73.png)  

**In the Spreadsheet**:  
For this step, we will need `Consumer Key` and `Customer Secret` values you previously copied to a text editor when configuring a connected application in your Salesforce organization

1. In the menu bar, choose _Tools_ > _Script editor_
>
> If you are suggested to enable the new Apps Script runtime powered by Chrome V8, dismiss this pop-up. There is a couple of functions that do not run as expected in the new runtime.
>  

![image](https://user-images.githubusercontent.com/46906391/130354537-10ae29d0-210f-4b53-87f0-914cc9c6cd89.png)  


2. Make sure you are using the new Google Script editor. If not - click the _Use new editor_ button in the toolbar. The new editor will look similar to this illustration  

![image](https://user-images.githubusercontent.com/46906391/130354081-81120287-4052-4f05-b957-99fe80003715.png)

3. In the script editor tool bar, choose _Deploy_ > _Test Deployments_  

![image](https://user-images.githubusercontent.com/46906391/130354106-24847864-10fd-4e60-87b6-b3c1ed99b4e0.png)

4. Copy the URL of the test deployment and paste it into a notepad. We will need it shortly. You can close the editor now  

![image](https://user-images.githubusercontent.com/46906391/130354169-ef622d2c-e408-4de0-99a1-8aebfa04c8ed.png)

5. Return back to the spreadsheet, then in the menu bar, choose _Catalog Scripts_ > _Security_ > _Configure connection to Salesforce_

>
> If you are running a script for the first time, you may be asked to authorize the script to run. Follow the wizard's instructions  
>

![image](https://user-images.githubusercontent.com/46906391/87884217-32917300-ca0d-11ea-8fd7-8ab8dd995610.png)
   
6. Use the previously generated `Consumer Key` and `Customer Secret` values and `URL` of the test deployment to fill the form, choose the type of your Salesforce organization (Production or Sandbox)

![image](https://user-images.githubusercontent.com/46906391/130354336-a6fa318f-dbd5-49c7-8577-0a054f8db3e3.png)


7. In the menu bar, choose _Catalog Scripts_ > _Security_ > _Get Callback URL_  

![image](https://user-images.githubusercontent.com/46906391/87884330-3c67a600-ca0e-11ea-8cea-8a0fb093b43b.png)
  

8. Copy the returned URL and paste it into a text editor. We will need it a bit later when setting up security settings in Salesforce

> The callback URL may look like https://script.google.com/a/macros/salesforce.com/s/AKfycbzdtP8UEBbrbLWVimq1JC6w1L6KMgXFV5a8hYTLyFXJ/dev/auth/callback
> 
> If requested, authorize the script to execute, follow the provided instructions

## Connected Application Configuration
A _connected application_ artefact is required to enable communication between the _EPC on Steroids_ spreadsheet (an application running on Google Apps Script) and a Salesforce organization. A connected application is included in the repository, so it will be created as a part of the deployment by Vlocity DX. You will need to just add a final touch to the configuration to make sure the connected application is aware of your spreadsheet.

**In Salesforce organization:**
1. Go to _Setup_ > _Apps_ > _App Manager_
2. Chose the **View** operation for the _EPC on Steroids_ connected application  

![image](https://user-images.githubusercontent.com/46906391/87884454-92d4e480-ca0e-11ea-9b0d-59675c2ed444.png)
   

3. Put the Callback URL from the previous step into the `Callback URL` field of the connected application. This is required to set up the authorization process  

![image](https://user-images.githubusercontent.com/46906391/87884733-c9abfa00-ca10-11ea-9caf-790682513f8a.png)
     
4. In the _EPC on Steroids_ connected application, click the _Manage_ button
5. Verify that the following fields are set up as listed below   

| #  | Property                   | Value                            |
| -- | -------------------------- | -------------------------------- |
| 1  | Permitted Users            | All users may self-authorize     |
| 2  | IP Relaxation              | Relax IP restrictions            |
| 3  | Refresh Token Policy       | Refresh token is valid until revoked    |

![image](https://user-images.githubusercontent.com/46906391/87883847-80f14280-ca0a-11ea-8967-b52dece44856.png)
 

7. If not, click the _Edit Policies_ button and update the fields accordingly   

>  
> If you find these settings going against the policies used for your organization - feel free to leave the settings as-is but be prepared to manually vet users and incoming IP addresses.
>

>
> The changes to a connected app may take 2-10 minutes to settle. A good moment to have a coffee ☕
>


All set. The spreadsheet business logic is up and running and the authorization process should flow smoothly.


## Authorization Test Run
1. Open the _EPC on Steroids_ spreadsheet
2. In the menu bar, choose _Catalog Scripts_ > _Security_ > _Connect to Salesforce_
3. In the opened dialog, click the `Authorize` button  

![image](https://user-images.githubusercontent.com/46906391/87884809-25768300-ca11-11ea-8456-71a7478dcd6f.png)
   

4. You will be redirected to a page requesting you to authorize access to Salesforce data from the Spreadsheet application. The process will automatically pick up the Salesforce organization you are currently working at (the one you are logged in if any)  

<kbd><img src="https://github.com/sashavmorozov/github-content/blob/master/vlocity-epc-on-steroids/installation-instructions/authorization-test/step_2.png?raw=true" width="256"></kbd>   

5. Once authorized, you will be redirected to the authorization confirmation page  

![image](https://user-images.githubusercontent.com/46906391/87884967-6f139d80-ca12-11ea-8191-5a04bf69e3ae.png)

6. If the authorization process is unsuccessful, you will be redirected to the authorization diagnostic page. If you need assistance, share your diagnostic information at #industries-epc-on-steroids  

![image](https://user-images.githubusercontent.com/46906391/130354761-3c7a6e43-de81-4e97-b674-6ca6b18bfb01.png)  

7.  If you see a message like this, you need to wait a little. The changes to the connected app on the Salesforce side didn't take effect yet. 

> 
> error=invalid_client_id&error_description=client%20identifier%20invalid  
> error=redirect_uri_mismatch&error_description=redirect_uri%20must%20match%20configuration  
>  
  

## Data Loading Test Run
1. Open the _EPC on Steroids_ spreadsheet
2. Check (tick) one of the rows in the Offerings tab  
  
![image](https://user-images.githubusercontent.com/46906391/87884955-4a1f2a80-ca12-11ea-9f07-88d8ce48e8d3.png)
     

4. From the menu bar, choose _Catalog Scripts_ > _Load only checked rows to Vlocity EPC_  
  
![image](https://user-images.githubusercontent.com/46906391/87884937-20fe9a00-ca12-11ea-9376-348e314b0fbc.png)
     

5. Once the process is completed, look up the created record in the target Salesforce organization  
  
![image](https://user-images.githubusercontent.com/46906391/87885028-f06b3000-ca12-11ea-97dc-d3210ef1db8f.png)
    



## Other Notes

## Potential Deployment Issues
Refer to the [Typical Installation Issues](https://github.com/sashavmorozov/vlocity-epc-on-steroids/wiki/Installation.-Typical-Installation-Issues) article if you face issues during the installation process

Happy catalog configuration!