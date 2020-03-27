
>  
> [Purpose](#purpose)  
> [Spreadsheet Configuration](#spreadsheet-configuration)  
> [Mapping Configuration](#mapping-configuration)  
>


## Purpose  

The _EPC on Steroids_ supports creating and updating **offering** records in Vlocity EPC. Data definitions are stored on the **Offerings** tab of the spreadsheet. A single record from this tab is translated into a single record of **Product2** object in Salesforce.

## Spreadsheet Configuration  

|No|Field|Source|Notes|Loading Remarks|
|-----|-------|-------|-----|-----|
|1|Offering Name|Text|Customer-facing offering name||
|2|Offering Code|Text (Formula)|Unique offering code, automatically generated but can be overriden by a designer||
|3|Description|Text|Customer-facing offering description||
|4|Object Type|Dynamic List|Offer object type (used for characteristic assignment). Selectable from the list of object types defined on the "Object Types tab"||
|5|Specification Type|List|Specification type (Offer, Product, Service, Resource)||
|6|Orderable|List|Indicates if an offer can be purchased standalone||
|7|Assetizable|List|Indicates if an asset is created for an offer||
|8|Family|Text|Product family for classification purposes||
|9|Type|Text|Product type for classification purposes||
|10|Sub-Type|Text|Product sub-type for classification purposes||
|11|Scope|List|Product scope for fulfillment (order management) purposes||
|12|Parent Class|List|Product parent class for fulfillment (order management) purposes||
|13|Requires|Text|Lists other offers that are required by an offer|Not used in the loading process at this moment|
|14|Excludes|Text|Lists conflictig offers|Not used in the loading process at this moment|
|15|Market|Text|Specifies eligible markets|Not used in the loading process at this moment|
|16|Customer Category|Text|Specifies eligible customer categories|Not used in the loading process at this moment|
|17|Distribution Channel|Text|Specifies eligible distribution channels|Not used in the loading process at this moment|
|18|Status|List|Offer lifecycle status||
|19|Selling Start Date|Date|Lifecycle date||
|20|Selling End Date|Date|Lifecycle date||
|21|Fulfillment Start Date|Date|Lifecycle date||
|22|End of Life Date|Date|Lifecycle date||


## Mapping Configuration  

A single record from this tab is translated into a single record of **Product2** object in Salesforce.  

### Product2
|No|Field|Source|Notes|
|-----|-------|-------|-----|
|1|vlocity_cmt__IsNotAssetizable__c|Assetizable||
|2|Description|Description||
|3|vlocity_cmt__EndOfLifeDate__c|End of Life Date||
|4|Family|Family||
|5|vlocity_cmt__FulfilmentStartDate__c|Fulfillment Start Date||
|6|vlocity_cmt__ObjectTypeId__c|Object Type||
|7|ProductCode|Offering Code|`Matching Key`|
|8|Name|Offering Name||
|9|vlocity_cmt__IsOrderable__c|Orderable||
|10|vlocity_cmt__ParentClassId__c|Parent Class||
|11|vlocity_cmt__Scope__c|Scope||
|12|vlocity_cmt__EndDate__c|Selling End Date||
|13|vlocity_cmt__SellingEndDate__c|Selling End Date||
|14|vlocity_cmt__EffectiveDate__c|Selling Start Date||
|15|vlocity_cmt__SellingStartDate__c|Selling Start Date||
|16|vlocity_cmt__SpecificationType__c|Specification Type||
|17|IsActive|Status||
|18|vlocity_cmt__Status__c|Status||
|19|vlocity_cmt__SubType__c|Sub-Type||
|20|vlocity_cmt__Type__c|Type||

>  
> Mapping rows are sorted alphabetically in this table  
>  



