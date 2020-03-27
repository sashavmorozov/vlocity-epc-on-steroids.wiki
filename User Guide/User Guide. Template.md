## Purpose
Describe the operation/page purpose. What a user can do and what value he gets.

>  
> **Note**: Add any notes, if necessary  
>

## How To
1. Navigate to the tab from which you want to upload records into a connected Salesforce organization (e.g. if you want to upload offerings records, navigate to the `Offerings` tab)   

![](https://github.com/sashavmorozov/github-content/blob/master/vlocity-epc-on-steroids/user-guide/data-upload-selected-only/step_1.png?raw=true)  

2. Using the checkboxes in the column _A_, check the records to upload. This can be both existing (changed) and brand new (created) rows in the sheet

>  
> Instead of ticking each row to upload, you can also copy/paste the checkbox to mark the rows of interest. Spreadsheets are great! Also, consider using the operations available in the _Select Rows_ taskbar menu item
> 

![](https://github.com/sashavmorozov/github-content/blob/master/vlocity-epc-on-steroids/user-guide/data-upload-selected-only/step_2.png?raw=true)  

3. From the taskbar, choose _Catalog Scripts_ > _Load only checked rows to Vlocity EPC_ to upload the selected set of records 

![](https://github.com/sashavmorozov/github-content/blob/master/vlocity-epc-on-steroids/user-guide/data-upload-selected-only/step_3.png?raw=true)   

4. The application initiates the data upload process (the process may also be referred to as _data push_). You will see the progress of the operation as it is being executed

5. Once the process is completed, you can review key process steps and supporting details (i.e. process logs). This comes handy especially if some errors were detected throughout the process

![](https://github.com/sashavmorozov/github-content/blob/master/vlocity-epc-on-steroids/user-guide/data-upload-selected-only/step_4.png?raw=true)   

6. Finally, the uploaded data is available in the Vlocity EPC. You now can view the records in your Salesforce organization


>  
> You may need to run some EPC data maintenance jobs to make sure the configurations are properly cached for the Vlocity CPQ applications (regenerate JSON attributes, reset platform cache, etc.)  
>  
