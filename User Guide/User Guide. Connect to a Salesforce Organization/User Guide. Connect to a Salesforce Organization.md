## Purpose
This article covers the process of connecting the _EPC on Steroids_ spreadsheet to your Salesforce organization where the _EPC on Steroids_ app is installed. This is typically a part of the initial application installation process. Alternatively, you may want to connect to another organization

>
> The _EPC on Steroids_ spreadsheet can be connected to one Salesforce organization only at a time
>

>  
> We assume that you already configured the connection to your Salesforce organization. If not, refer to this article: ![User Guide. Configure Connection to a Salesforce Organization](https://github.com/sashavmorozov/vlocity-epc-on-steroids/wiki/User-Guide.-Configure-Connection-to-a-Salesforce-Organization)  
>

## How To

### In the Spreadsheet

1. From the taskbar, choose _Catalog Scripts_ > _Security_ > _Connect to Salesforce_ to open the connection dialog 

![](https://dummyimage.com/600x400/fff/aaa.png&text=Lorem+ipsum)     

2. Confirm the request to connect to the organization (i.e. to allow access)

![](https://dummyimage.com/600x400/fff/aaa.png&text=Lorem+ipsum)      

3. The application redirects to Salesforce's authorization page

![](https://dummyimage.com/600x400/fff/aaa.png&text=Lorem+ipsum)      

4. Once the process is completed, you will receive a confirmation page. The page can be closed now

![](https://dummyimage.com/600x400/fff/aaa.png&text=Lorem+ipsum)      

>
> If you are configuring the connection the first time, you may want to redeploy the application to be on a safe side. Please refer to the installation instructions for more information on redeploying the application
>

## Typical Connection Issue

1. If you see an error related to the callback URL, the configuration of the connected application in Salesforce either was not done completely or the configuration didn't take effect yet (changes can take up to 10 minutes to propagate). You may need to wait a little. Have a cup of coffee ☕

2. If you see an error related to the invalid client identifier, there is a chance that consumer key and secret likely differ in the spreadsheet and in the connected application on your Salesforce organization. You will need to double-check the configuration
