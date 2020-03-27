## Purpose
This article covers typical issues you may face during the installation process. 

>  
> **Note**: This page is an addendum to the installation instructions available in [Installation Instructions](https://github.com/sashavmorozov/vlocity-epc-on-steroids/wiki/Installation.-Installation-Instructions) article
>

## Installation Issues

### Too Many Applications or Fields Already Created

The application creates a set of new fields and other Salesforce configuration elements. Make sure that your organization have sufficient "space" for these new artifacts.

### Invalid Callback URL

You may see issues with the authorization process if you try to authorize the application during those 2-10 minutes that are needed by Salesforce to apply changes for your connected app. A message may include words like "invalid callback URL". Take another cup of coffee ☕ and repeat

### Invalid Client ID

You may see issues with the authorization process with a message including words like "invalid client id". You need to verify that you properly configured consumer key and secret during connection configuration. Refer to [User Guide. Configure Connection to a Salesforce Organization](https://github.com/sashavmorozov/vlocity-epc-on-steroids/wiki/User-Guide.-Configure-Connection-to-a-Salesforce-Organization) for more details

### IP Filtering and Other Network Settings

We also saw some situations when the connection could not be established due to IP filtering and other networking/firewall settings. Verify that you properly configured connected application policy. Refer to [Installation Instructions](https://github.com/sashavmorozov/vlocity-epc-on-steroids/wiki/Installation.-Installation-Instructions#connected-application-configuration) for more details  

### Anything Else

For all other unusual exceptions - post a question in **#epc-on-steroids** channel in slack or shoot an email to epc-on-steroids@vlocity.com. Share your case and we will help to get through