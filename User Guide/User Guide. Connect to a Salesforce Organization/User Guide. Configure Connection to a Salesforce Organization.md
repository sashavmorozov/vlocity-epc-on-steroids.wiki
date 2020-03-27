## Purpose
One of the key benefits provided by the _EPC on Steroids_ is the ability to upload data to and download data from a Salesforce organizaton. This article covers the process of linking together the _EPC on Steroids_ spreadsheet and your Salesforce organization where the _EPC on Steroids_ app is installed. 

>  
> **Note**: We assume that you already completed the installation process. If not, refer to the installation instructions for directions  
>

## How To

### In Salesforce Organization

1. Log into your Salesforce organization

1. Go to _Setup_ > _Apps_ > _App Manager_

1. Choose the **View** operation for the _EPC on Steroids_ connected application  

![](https://placeholder.com/wp-content/uploads/2019/06/lorem-ipsum.webp)  

1. Copy the `Consumer Key` and `Customer Secret` values from the application details and paste them into a text editor. We will need them shortly

### In the Spreadsheet

1. From the taskbar, choose _Catalog Scripts_ > _Security_ > _Configure Connection to Salesforce_ to open the connection configuration dialog 

![](https://placeholder.com/wp-content/uploads/2019/06/lorem-ipsum.webp)     

1. Use the previously copied `Consumer Key` and `Customer Secret` values to fill the form, choose the type of your Salesforce organization (Production or Sandbox)

![](https://placeholder.com/wp-content/uploads/2019/06/lorem-ipsum.webp)      

1. Once the process is completed, you will receive a confirmation message

![](https://placeholder.com/wp-content/uploads/2019/06/lorem-ipsum.webp)      

>
> If you are configuring the connection the first time, you may want to redeploy the application to be on a safe side. Please refer to the installation instructions for more information on redeploying the application
>