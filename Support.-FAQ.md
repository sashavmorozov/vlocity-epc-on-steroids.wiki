>
>   * [Q1. What are the practical limits for EPC on Steroids when uploading records in bulk?](#q1-what-are-the-practical-limits-for-epc-on-steroids-when-uploading-records-in-bulk)
>   * [Q2. Why my products show "Attempt to de-reference null" error in Vlocity Product Console?](#q2-why-my-products-show-attempt-to-de-reference-null-error-in-vlocity-product-console)
>   * [Q3. I started the process but the progress bar does not move a bit](#q3-i-started-the-process-but-the-progress-bar-does-not-move-a-bit-for-future-use)
>   * [Q4. Should I enable V8 runtime for EPC on Steroids?](#q4-should-i-enable-v8-runtime-for-epc-on-steroids)
>

#### Q1. What are the practical limits for EPC on Steroids when uploading records in bulk?
At this moment, the maximum number of records that can be uploaded to a Salesforce organization is around 1500.
The Google App framework allows a single script (automation process) to be executed for a maximum of 6 minutes (https://developers.google.com/apps-script/guides/services/quotas). So, everything that fits a 6-minutes window is uploaded successfully. Beyond that - unfortunately, the script is going to be terminated.

If you need to upload more than 1500 records, you can always use the process to upload only selected (checked) records. 

Long-term, we plan to research this constrain in more details and increase practical limitations

#### Q2. Why my products show "Attempt to de-reference null" error in Vlocity Product Console?
If you try to view a product record created by the _EOS_ and it says "Attempt to de-reference null", then it likely comes from a not-fully-configure object type. If an object type does not have a configured _layout_, that typically leads to that large red banner in Vlocity Product Console.

<kbd><img src="https://user-images.githubusercontent.com/46906391/70662511-421e3180-1c5e-11ea-8b88-171df7dde299.png" width=512px/><kbd>


You can either configure the layout manually (nobody likes this option) or regenerate a layout for your object type from the _EOS_ user interface. But first, you need to take [this](https://github.com/sashavmorozov/vlocity-utilities/blob/master/salesforce_sfdx/main/default/classes/OtterEPCUtils.cls) and [this](https://github.com/sashavmorozov/vlocity-utilities/blob/master/salesforce_sfdx/main/default/classes/OtterEPCUtilsService.cls) classes and deploy them to your org (there is an ongoing work to have these artifacts included automatically). You can even deploy them with Vlocity DX from [this repository](https://github.com/sashavmorozov/vlocity-utilities).

Once done:
1. Return to the _EOS_ user interface (the spreadsheet)
2. Navigate to the `Object Types` tab
3. Check the object types to regenerate layouts for 
4. From the taskbar, choose _Catalog Scripts_ > _EPC Jobs_ > _Regenerate Object Types Layouts_  

This is somewhat a time-consuming operation (executed asynchronously), so allow some time to see results in the Vlocity  Product Console

#### Q3. I started the process but the progress bar does not move a bit [FOR FUTURE USE]
Google Apps Script is now supported by the V8 runtime that powers Chrome and Node.js (https://developers.google.com/apps-script/guides/v8-runtime). The _EPC on Steroids_ project was recently migrated to the new runtime and some side-effects may pop up here an there (we try to spot and fix them as soon as possible). One particular problem was that some scripts were failing with the _PERMISSION_DENIED_ error code. That is why the progress bar is not moving - it can't retrieve the progress state.

The solution that worked for a good number of users is to log out from your Google account and log in back.

#### Q4. Should I enable V8 runtime for EPC on Steroids?

No, not yet. Although Google Apps Script is now supported by the V8 runtime that powers Chrome and Node.js (https://developers.google.com/apps-script/guides/v8-runtime), we observed a number of issues that significantly impact the application functionality. The V8 definitely enables cool new features but it breaks some of the app functions, so, until further notice - do not enable V8 for the application.

Here is a couple of affected places:
1. The application generates an invalid callback URL, so you won't be able to easily connect the app to your Salesforce organization
2. You may see the loading process started but the progress bar does not move a bit
3. Connection configuration settings are not updated

For the current version (0.7 and earlier), simply dismiss the notification banner suggesting you to switch to V8. If you happened to enable V8, open _Tools_ > _Script editor_ and disable it in _Run_ > _Disable new App Script runtime powered by Chrome V8_. Refreshing the tab with the EPC on Steroids spreadsheet would be a little final touch

#### Q5. Picklist values show up properly in EPC but an empty dropdown is shown when I configure a quote/order
<kbd><img src="https://user-images.githubusercontent.com/46906391/85793946-16642400-b736-11ea-9f9d-2acf5ca7722b.png" width=512px/></kbd>  


(Currently internal)
This is not an issue of EPC on Steroids but rather comes from Vlocity EPC. Here is a fix: https://vlocity.atlassian.net/wiki/spaces/COM/pages/581927755/FixPicklistValuesUpdateJSON+Utility
Once you get the necessary classes from the link above, run the following script as anonymous Apex:

```js
Boolean refreshProdsJSONAttr = true;
List<Id> productIds = new List<Id>();
List<String> productCodes = new List<String> {
    'VEPC_OFFERING_PRODUCT_CODE_YOU_NEED_TO_FIX_1',
    'VEPC_OFFERING_PRODUCT_CODE_YOU_NEED_TO_FIX_2',
    'VEPC_OFFERING_PRODUCT_CODE_YOU_NEED_TO_FIX_3'
};

for (Product2 prod : [select Id from Product2 where vlocity_cmt__ObjectTypeId__c != null and ProductCode in :productCodes]) {
    productIds.add(prod.Id);
}
Database.executeBatch(new FixPicklistValuesUpdateJSON(productIds, refreshProdsJSONAttr));
```  