> 
> - [Purpose](#purpose)
> - [Installation Issues](#installation-issues)
>   * [Too Many Applications or Fields Already Created](#too-many-applications-or-fields-already-created)
>   * [Invalid Callback URL](#invalid-callback-url)
>   * [Invalid Client ID](#invalid-client-id)
>   * [IP Filtering and Other Network Settings](#ip-filtering-and-other-network-settings)
>   * [Deployment Process in Vlocity DX Fails with the "Expected file at path: ..." Error](#deployment-process-in-vlocity-dx-fails-with-the-expected-file-at-path--error)
>   * [Anything Else](#anything-else)
> 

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

You may see issues with the authorization process with a message including words like "invalid client id". You need to verify that you properly configured the consumer key and secret during connection configuration. Refer to [User Guide. Configure Connection to a Salesforce Organization](https://github.com/sashavmorozov/vlocity-epc-on-steroids/wiki/User-Guide.-Configure-Connection-to-a-Salesforce-Organization) for more details

### IP Filtering and Other Network Settings

We also saw some situations when the connection could not be established due to IP filtering and other networking/firewall settings. Verify that you properly configured a connected application policy. Refer to [Installation Instructions](https://github.com/sashavmorozov/vlocity-epc-on-steroids/wiki/Installation.-Installation-Instructions#connected-application-configuration) for more details  

### Deployment Process in Vlocity DX Fails with the "Expected file at path: ..." Error

We saw a deployment process in Vlocity DX sometimes fails with an error like 
```
**Expected file at path**: <some-long-path-string>\salesforce_sfdx\main\default\classes\<some-class-name>
```

![image](https://user-images.githubusercontent.com/46906391/88181876-c0e53f00-cc2f-11ea-8e8b-caae3d38e19f.png)

More often than not, this is observed when deploying the application from the Windows operating system. Often the file does exist in the mentioned path. It seems like Vlocity DX sometimes misinterprets the root-cause.

Try the following:
1. Reinstall Salesforce CLI on your machine using the following command in a terminal
```
sfdx plugins:install salesforcedx@latest
```
2. Re-execute `Refresh All` operation in Vlocity DX
3. Re-run the deployment process

If, after these operations, the deployment process is still failing:
1. In a terminal, navigate to the root of the downloaded distributive (package)
2. Run the following command in the terminal (where `target_org_name` is the name of the target org as you configured in Vlocity DX)
```
sfdx force:source:deploy -u target_org_name --sourcepath salesforce_sfdx/main/default/classes/
```


3. Collect the outcome from the terminal and share to **#epc-on-steroids** channel in slack or shoot an email to epc-on-steroids@vlocity.com. This may looks something like
```
MissingMessageError: Missing message mdapi_deploy:mdDeployCommandCliCheckOnly for locale en_US.
  at Messages.getMessageWithMap (C:/Program Files/Salesforce CLI/client/node_modules/@salesforce/core/lib/messages.js:277:19)
  at Messages.getMessage (C:/Program Files/Salesforce CLI/client/node_modules/@salesforce/core/lib/messages.js:261:21)
  at Object.<anonymous> (C:/Program Files/Salesforce CLI/client/node_modules/salesforce-alm/dist/commands/force/source/deploy.js:38:36)
  at Module._compile ...
```

### Strange error about the length of the GlobalKey

An error may look like this `Global Key: data value too large`:
```
DataRaptor/EPC on Steroids_Load Specs Attribute Assignments Definitions -- DataPack >> EPC on Steroids_Load Specs Attribute Assignments Definitions -- Error Message -- Global Key: data value too large: EPC on Steroids_Load Specs Attribute Assignments DefinitionsCustoma0h4J000001APGSQA4Item3 (max length=80)
``` 

This error occurs due to some internal change in the Vlocity managed package and the only way to avoid it is to rename all the dataraptors in EPC on Steroids. This was done in EPC on Steroids v1.3. If you are still experiencing this issue - reach out to epc-on-steroids@vlocity.com


### Anything Else

For all other unusual exceptions - post a question in **#epc-on-steroids** channel in slack or shoot an email to epc-on-steroids@vlocity.com. Share your case and we will help to get through