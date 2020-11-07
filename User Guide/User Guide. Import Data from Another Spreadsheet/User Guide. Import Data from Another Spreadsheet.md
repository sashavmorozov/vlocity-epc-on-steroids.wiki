## Purpose
As the application evolves, we introduce new features, capabilities, and also fix defects. Sometimes the improvements are done to the server-part of the application (and you can easily deploy them with Vlocity DX). But sometimes we make changes to the spreadsheet-part of the application:
* A new column is added
* A formula may be corrected
* New menus and buttons 

This function allows you to import content from your existing (e.g. older) spreadsheet to a new template with just a couple of clicks. You are not upgrading your existing spreadsheet but rather migrating all the data to the new template (with improved structure and functions). You have a choice to migrate data in a controlled tab-by-tab manner or migrate all tabs in one go

>  
> **Note**: Since this will be effectively a new spreadsheet, you will still need to reconnect it to your org (and reshare with your collaborators if necessary).  
>

## How To
1. Open the `source` spreadsheet (the one **from** which you are migrating data) and copy the spreadsheet identifier to a notepad. This identifier is the value between the "/d/" and the "/edit" in the URL of your spreadsheet. For example, consider the following URL that references a Google Sheets spreadsheet:

```https://docs.google.com/spreadsheets/d/1e3Om-8ePjN63z6wlnaZxZpbdDZIeyuFN4Zf0B9vx6xc/edit#gid=0```

The spreadsheet ID is a string containing letters, numbers, and some special characters (`1e3Om-8ePjN63z6wlnaZxZpbdDZIeyuFN4Zf0B9vx6xc` in this case)

2. Open the `target` spreadsheet (the one **to** which you are migrating data)   

3. Navigate to the tab to which you want to migrate records from the `source` spreadsheet (e.g. if you want to migrate offerings records, navigate to the `Offerings` tab)   

![](https://github.com/sashavmorozov/github-content/blob/master/vlocity-epc-on-steroids/user-guide/data-upload-selected-only/step_1.png?raw=true)  

3. From the taskbar, choose _Catalog Scripts_ > _Miscellaneous_ > _Import configuration from another spreadsheet_ to initiate the process 

![](https://github.com/sashavmorozov/github-content/blob/master/vlocity-epc-on-steroids/user-guide/data-upload-selected-only/step_3.png?raw=true)   

4. Paste the `source` spreadsheet ID into the process dialog

4. If you want to migrate data only for the current (active) tab, click the _Import Active Tab Only_ button. Alternatively, if you want to migrate data for all tabs, click the _Import All Tabs_ button. 

4. The application initiates the data migration process from the `source` spreadsheet. You will see the progress of the operation as it is being executed

5. Once the process is completed, you can review key process steps and supporting details (i.e. process logs). This comes handy especially if some errors were detected throughout the process

![](https://github.com/sashavmorozov/github-content/blob/master/vlocity-epc-on-steroids/user-guide/data-upload-selected-only/step_4.png?raw=true)   

6. Finally, the migrated data is now available in your `target` spreadsheet. You now can review the results, apply some final data cleaning and manipulations and, finally, get access to all latest features of the application


>  
> **Note**: Since this will be effectively a new spreadsheet, you will still need to reconnect it to your org (and reshare with your collaborators if necessary).  
>
