## Purpose
The _EPC on Steroids_ allows you to import the catalog configuration (per sheet) directly from a connected Salesforce organization, so that you don't have to start from scratch. This significantly helps to speed up the catalog management processes as well as the application adoption process in general. 

For a quick capability demonstration, watch this recording: `ADD_RECORDING_HERE`

>  
> **Note**: With the _EPC on Steroids_ application you can import only up to 500 records from a connected Salesforce organization for a given sheet. This is a hard limit at this time and we are working on overcoming this limitation. On the bright side, 500 records for a particular entity (sheet) is a fairly solid limit that won't constrain you in the majority of cases 
>

## How To
1. Navigate to the tab for which you want to import records from a connected Salesforce organization (e.g. if you want to import offerings records, navigate to the `Offerings` tab)   

<kbd><a href="https://github.com/sashavmorozov/github-content/blob/master/vlocity-epc-on-steroids/user-guide/data-import/step_1.png?raw=true"><img src="https://github.com/sashavmorozov/github-content/blob/master/vlocity-epc-on-steroids/user-guide/data-import/step_1.png?raw=true" width="512"></a></kbd>

2. From the taskbar, choose _Catalog Scripts_ > _Data import_ > _Import entity for the current sheet from Catalog_  

<kbd><a href="https://github.com/sashavmorozov/github-content/blob/master/vlocity-epc-on-steroids/user-guide/data-import/step_2.png?raw=true"><img src="https://github.com/sashavmorozov/github-content/blob/master/vlocity-epc-on-steroids/user-guide/data-import/step_2.png?raw=true" width="512"></a></kbd> 

3. The application copies the sheet structure (columns and formatting) and initiates the data import process (the process may also be referred to as _data pull_)

4. Once the process is completed, the imported data will be available in the _Data Import Sandbox_ sheet

<kbd><a href="https://github.com/sashavmorozov/github-content/blob/master/vlocity-epc-on-steroids/user-guide/data-import/step_3.png?raw=true"><img src="https://github.com/sashavmorozov/github-content/blob/master/vlocity-epc-on-steroids/user-guide/data-import/step_3.png?raw=true" width="512"></a></kbd>

>
> 1. The application will import the first 500 records retrieved from the connected Salesforce organization (arbitrary, not sorted, 500 records). If there are more than 500 records available in your organization, only 500 of them will be retrieved and pasted into the _Data Import Sandbox_ sheet  
> 2. The application retreives data from a connected Salesforce organization and pastes them into the sheet as **values** only. The application does not use formulas that are typically available in EoS sheets (e.g. an automatically generated product code). Keep this in mind when copying data from the _Data Import Sandbox_ sheet to your EoS sheet (e.g. the `Offerings` tab)