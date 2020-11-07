## Purpose
As the application evolves, we introduce new features, capabilities, and also fix defects. Sometimes the improvements are done to the server-part of the application (and you can easily deploy them with Vlocity DX). But sometimes we make changes to the spreadsheet-part of the application:
* A new column is added
* A formula may be corrected
* New menus and buttons 

This function allows you to import content from your existing (e.g. older) spreadsheet to a new template with just a couple of clicks. You are not upgrading your existing spreadsheet but rather migrating all the data to the new template (with improved structure and functions). You have a choice to migrate data in a controlled tab-by-tab manner or migrate all tabs in one go.

>  
> **Note**: Since this will be effectively a **new** spreadsheet, you will still need to reconnect it to your org (and reshare with your collaborators if necessary).  
>

## How To
1. Open the `source` spreadsheet (the one **from** which you are migrating data) and copy the spreadsheet identifier to a notepad. This identifier is the value between the "/d/" and the "/edit" in the URL of your spreadsheet. For example, consider the following URL that references a Google Sheets spreadsheet (spreadsheet ID is `1e3Om-8ePjN63z6wlnaZxZpbdDZIeyuFN4Zf0B9vx6xc` in this case):\
```https://docs.google.com/spreadsheets/d/1e3Om-8ePjN63z6wlnaZxZpbdDZIeyuFN4Zf0B9vx6xc/edit#gid=0```

2. Open the `target` spreadsheet (the one **to** which you are migrating data)   

3. Navigate to the tab to which you want to migrate records from the `source` spreadsheet (e.g. if you want to migrate offerings records, navigate to the `Offerings` tab)   

![image](https://user-images.githubusercontent.com/46906391/98446907-50502880-2121-11eb-8164-efe470bd131e.png)  

3. From the taskbar, choose _Catalog Scripts_ > _Miscellaneous_ > _Import configuration from another file_ to initiate the process  

![image](https://user-images.githubusercontent.com/46906391/98446918-6958d980-2121-11eb-9a10-f368c9439005.png)   

4. Paste the `source` spreadsheet ID into the process dialog  

![image](https://user-images.githubusercontent.com/46906391/98446977-c94f8000-2121-11eb-9f12-f5bcbf3ccd8a.png)

4. If you want to migrate data only for the current (active) tab, click the _Import Active Tab Only_ button. Alternatively, if you want to migrate data for all tabs, click the _Import All Tabs_ button.  

![image](https://user-images.githubusercontent.com/46906391/98447020-103d7580-2122-11eb-8fab-bc03eccc2641.png)

4. The application initiates the data migration process from the `source` spreadsheet. You will see the progress of the operation as it is being executed

5. Once the process is completed, you can review key process steps and supporting details (i.e. process logs). This comes handy especially if some errors were detected throughout the process

![](https://github.com/sashavmorozov/github-content/blob/master/vlocity-epc-on-steroids/user-guide/data-upload-selected-only/step_4.png?raw=true)   

6. Finally, the migrated data is now available in your `target` spreadsheet. The migrated data is highlighted so you can easily see what was imported. You now can review the results, apply some final data cleaning and formatting and, finally, get access to all latest features of the application  

![image](https://user-images.githubusercontent.com/46906391/98447109-96f25280-2122-11eb-8c7c-30fed2419059.png)

>  
> **Note**: Since this will be effectively a **new** spreadsheet, you will still need to reconnect it to your org (and reshare with your collaborators if necessary).  
>
