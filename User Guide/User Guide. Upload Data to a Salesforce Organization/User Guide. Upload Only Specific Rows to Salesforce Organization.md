## Purpose
The _EPC on Steroids_ allows you to push (upload) _specific parts (subsets)_ of the catalog configuration (per sheet) directly into a connected Salesforce organization, so that you don't have to upload the complete configuration into Vlocity EPC every time. This significantly helps to speed up implementation of small (point) changes like introducing a small number of new offers, changing pricing for a subset of offers, renaming specific attributes, etc.

>  
> **Note**: Business-as-usual (BAU) changes generally fall into this category. Faster BAU operations support is a significant competitive advantage for a service provider  
>

## How To
1. Navigate to the tab from which you want to upload records into a connected Salesforce organization (e.g. if you want to upload offerings records, navigate to the `Offerings` tab)   

![](https://github.com/sashavmorozov/github-content/blob/master/vlocity-epc-on-steroids/user-guide/User%20Guide.%20Upload%20EPC%20Configuration%20to%20Salesforce%20Organization_images/step_1.png?raw=true)  

2. Using the checkboxes in the column _A_, check the records to upload. This can be both existing (changed) and brand new (created) rows in the sheet

>  
> Instead of ticking each row to upload, you can also copy/paste the checkbox to mark the rows of interest. Spreadsheets are great! Also, consider using the operations available in the _Select Rows_ taskbar menu item
> 

![](https://github.com/sashavmorozov/github-content/blob/master/vlocity-epc-on-steroids/user-guide/User%20Guide.%20Upload%20EPC%20Configuration%20to%20Salesforce%20Organization_images/step_2.png?raw=true) 

3. From the taskbar, choose _Catalog Scripts_ > _Load only checked rows to Vlocity EPC_ to upload the selected set of records 

![](https://github.com/sashavmorozov/github-content/blob/master/vlocity-epc-on-steroids/user-guide/User%20Guide.%20Upload%20EPC%20Configuration%20to%20Salesforce%20Organization_images/step_3.png?raw=true)   

4. The application initiates the data upload process (the process may also be referred to as _data push_). You will see the progress of the operation as it is being executed

![](https://github.com/sashavmorozov/github-content/blob/master/vlocity-epc-on-steroids/user-guide/User%20Guide.%20Upload%20EPC%20Configuration%20to%20Salesforce%20Organization_images/step_4.png?raw=true)  

5. Once the process is completed, you can review key process steps and supporting details (i.e. process logs). This comes handy especially if some errors were detected throughout the process


6. Finally, the uploaded data is available in the Vlocity EPC. You now can view the records in your Salesforce organization

![](https://github.com/sashavmorozov/github-content/blob/master/vlocity-epc-on-steroids/user-guide/User%20Guide.%20Upload%20EPC%20Configuration%20to%20Salesforce%20Organization_images/step_5.png?raw=true)

>  
> You may need to run some EPC data maintenance jobs to make sure the configurations are properly cached for the Vlocity CPQ applications (regenerate JSON attributes, reset platform cache, etc.)  
>  
