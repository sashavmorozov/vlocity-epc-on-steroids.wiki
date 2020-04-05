## Purpose
The _EPC on Steroids_ allows you to push catalog catalog configuration (per sheet) directly into a connected Salesforce organization, so that you don't have to make the configuration manually in Vlocity product console. This significantly helps to speed up implementation of changes like introducing a large number of new offers, changing pricing for a subset of offers, user-experience changes, etc.

>  
> **Note**: As a catalog configuration engineer, you will have to keep in mind the sequence in which sheets can be loaded (e.g. pricing configuration can be unploaded only after offerings are uploaded)  
>

## How To
1. Navigate to the tab from which you want to upload records into a connected Salesforce organization (e.g. if you want to upload offerings records, navigate to the `Offerings` tab)   

![](https://github.com/sashavmorozov/github-content/blob/master/vlocity-epc-on-steroids/user-guide/User%20Guide.%20Upload%20EPC%20Configuration%20to%20Salesforce%20Organization/step_1.png?raw=true)   

2. From the taskbar, choose _Catalog Scripts_ > _Load current tab to Vlocity EPC_ to upload content of the tab  

![](https://github.com/sashavmorozov/github-content/blob/master/vlocity-epc-on-steroids/user-guide/User%20Guide.%20Upload%20EPC%20Configuration%20to%20Salesforce%20Organization/step_2.png?raw=true)   

3. The application initiates the data upload process (the process may also be referred to as _data push_). You will see the progress of the operation as it is being executed

![](https://github.com/sashavmorozov/github-content/blob/master/vlocity-epc-on-steroids/user-guide/User%20Guide.%20Upload%20EPC%20Configuration%20to%20Salesforce%20Organization/step_3.png?raw=true)  

4. Once the process is completed, you can review key process steps and supporting details (i.e. process logs). This comes handy especially if some errors were detected throughout the process

![](https://github.com/sashavmorozov/github-content/blob/master/vlocity-epc-on-steroids/user-guide/User%20Guide.%20Upload%20EPC%20Configuration%20to%20Salesforce%20Organization/step_4.png?raw=true)  

5. Finally, the uploaded data is available in the Vlocity EPC. You now can view the records in your Salesforce organization

>  
> Although the uploaded records are immediately available in the Vlocity EPC console, you may need to run some EPC data maintenance jobs to make sure the configurations are properly cached for the Vlocity CPQ applications (regenerate JSON attributes, reset platform cache, etc.)  
>  
