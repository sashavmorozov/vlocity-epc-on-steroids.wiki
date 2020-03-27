## Purpose
One of the key benefits provided by the _EPC on Steroids_ is the ability to upload data to and download data from a Salesforce organizaton. This article covers the process of linking together the _EPC on Steroids_ spreadsheet and your Salesforce organization where the _EPC on Steroids_ app is installed. 

>  
> **Note**: We assume that you already completed the installation process. If not, refer to the installation instructions for directions  
>

## How To

### In Salesforce Organization

1. Log into your Salesforce organization

2. Go to _Setup_ > _Apps_ > _App Manager_

3. Choose the **View** operation for the _EPC on Steroids_ connected application  

![](https://dummyimage.com/600x400/fff/aaa.png&text=Lorem+ipsum)  

4. Copy the `Consumer Key` and `Customer Secret` values from the application details and paste them into a text editor. We will need them shortly

### In the Spreadsheet

1. From the taskbar, choose _Catalog Scripts_ > _Security_ > _Configure Connection to Salesforce_ to open the connection configuration dialog 

![](https://dummyimage.com/600x400/fff/aaa.png&text=Lorem+ipsum)     

2. Use the previously copied `Consumer Key` and `Customer Secret` values to fill the form, choose the type of your Salesforce organization (Production or Sandbox)

![](https://dummyimage.com/600x400/fff/aaa.png&text=Lorem+ipsum)      

3. Once the process is completed, you will receive a confirmation message

![](https://dummyimage.com/600x400/fff/aaa.png&text=Lorem+ipsum)      

>
> If you are configuring the connection the first time, you may want to redeploy the application to be on a safe side. Please refer to the installation instructions for more information on redeploying the application
>