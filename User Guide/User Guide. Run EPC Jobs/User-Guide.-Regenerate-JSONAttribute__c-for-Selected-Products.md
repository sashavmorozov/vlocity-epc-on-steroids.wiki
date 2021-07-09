## Purpose
For application performance purposes, Vlocity compiles product attribute configuration into a single Salesforce field `JSONAttribute__c`. Effectively, Vlocity CPQ, OM, and other modules often do not use product configuration as it is defined in the product catalog. Instead, the pre-compiled `JSONAttribute__c` field is used. Fast and furious. 

Once you change the configuration of your products using the _EPC on Steroids_ upload process, you will need to regenerate the field on the product records, so that the configuration becomes available for CPQ, OM, and other applications. `JSONAttribute__c` is not generated automatically when you upload records (due to resource-consumption reasons)

For a quick capability demonstration, watch this recording: `ADD_RECORDING_HERE`

> **Note**: JSONAttribute__c field regeneration is a resource and time-consuming operation and is implemented in the form of a job (using out of the box Vlocity API). The operation from the spreadsheet _initiates_ the process but does not wait for the process to complete.  

## How To
1. Navigate to the `Offerings` tab   

![](https://github.com/sashavmorozov/github-content/blob/master/stub-content/good-afternoon-sasha-small.png?raw=true)  

2. Select the rows corresponding to products for which you want to regenerate the `JSONAttribute__c` field

![](https://github.com/sashavmorozov/github-content/blob/master/stub-content/good-afternoon-sasha-small.png?raw=true)  

3. From the taskbar, choose _Catalog Scripts_ > _EPC jobs_ > _Fix picklist values for selected products_  

![](https://github.com/sashavmorozov/github-content/blob/master/stub-content/good-afternoon-sasha-small.png?raw=true)  

4. Once the process is started, you will see a confirmation message. Allow some time before checking the configuration in Vlocity EPC

![](https://github.com/sashavmorozov/github-content/blob/master/stub-content/good-afternoon-sasha-small.png?raw=true) 

> While a product record is being processed, the `JSONAttribute__c` field will contain the following value: `JSONAttribute refresh job successfully started. Please allow some processing time to see the results in user interface`

![](https://github.com/sashavmorozov/github-content/blob/master/stub-content/good-afternoon-sasha-small.png?raw=true)
