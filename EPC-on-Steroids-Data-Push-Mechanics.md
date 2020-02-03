The _EPC on Steroids_ application is designed to provide a quick and easy way to manipulate with Vlocity EPC configuration artifacts in bulk. This article explains the mechanics of how the application uploads a dataset from a particular spreadsheet tab (also referred to as sheet) into a Salesforce organization. After reading this article, you should be able to answer typical questions like:

* Does the EoS create new records for every upload request? 
* Can I update (re-upload) a previously uploaded entity? Won't it create duplicated records?
* Can I update a record that was created not with the EoS application (e.g. manually)?
* Can I change entity code (e.g. product code) with EoS?
* Can I add more fields to upload?
* Can I delete a previously uploaded entity?
* What will happen with a record in Vlocity EPC if I remove a record from the EoS spreadsheet?

### Data Push (Upload) Process Mechanics

The _EPC on Steroid_ application always uses the _upsert_ approach when processing a request to upload a set of records from the spreadsheet to Vlocity EPC (running in your Salesforce organization). Simply put:
1. Each record in a spreadsheet has a unique identifier (e.g. Product Code is used to uniquely identify product offerings in the EoS spreadsheet). This unique identifier is sometimes referred to as a _unique key_, _primary key_ or _matching key_
2. If the EoS application is unable to find a record with a particular unique identifier in the connected Salesforce organization - a new record with this key will be created
3. If the EoS application is able to find a record with a particular unique identifier in the connected Salesforce organization - that record will be updated using data from the spreadsheet

For more information on the upsert data management pattern, please refer to the [Merge (Upsert) in SQL](https://en.wikipedia.org/wiki/Merge_(SQL)) article on Wikipedia.

>
> **Note**: If, for some reason, the EoS application finds more than one record with the same (supposedly unique) key - the upload process will be terminated and a corresponding error will be logged for further analysis by the implementation team.
>

An important aspect of the upsert data management pattern is that the unique key of a record cannot be changed by the uploading process itself. If, at some point, you find yourself in the need to change the key for a particular record - this has to be done outside of the EoS loading process, e.g. manually in your Salesforce organization. 

### Data Push (Upload) Process Technical Perspective

The EPC on Steroids application uses the _Vlocity Dataraptor_ engine to upload data from the EoS spreadsheet into Vlocity EPC (running in your Salesforce organization). An individual load-dataraptor is defined for each spreadsheet tab used to define catalog configurations. Effectively, virtually all capabilities and limitations of the _EPC on Steroids_ application stem one way or another from the capabilities and limitations of the Vlocity Dataraptor engine. For example:
1. The EoS application always uses the upsert data management pattern (basic pattern used by the Vlocity Dataraptor engine)
2. The EoS application requires unique keys for data records (to be used as matching keys by the Vlocity Dataraptor engine)
3. The EoS application can be used to re-upload data records multiple times (as long as the unique key stays the same, a dataraptor will simply keep updating the records located by the keys)
4. If a matching key is changed for a data record, the EoS will treat it as another ("different") record
5. The EoS application can be used to work with records that were created manually or by tools other than EoS (as long as a record has a matching key, a dataraptor will gladly work with a record regardless of who, when and how created it)
6. The EoS application can support composite keys (a combination of one or more keys). This is a handy capability for relationship-entities like decomposition relationships, product child items, etc.
7. The EoS application cannot delete entities in Vlocity EPC (this is not supported by the Vlocity Dataraptor engine for a number of reasons)
8. If a record is removed from the spreadsheet, the EoS application will not make any changes in Vlocity EPC (a load-dataraptor with an empty payload will produce no results)
9. The EoS application can be extended to load more fields (a corresponding Vlocity dataraptor needs to be extended to include mappings for new fields)
10. The EoS application can be extended to load new entities (a new Vlocity dataraptor needs to be defined, including mappings from the EoS spreadsheet to Vlocity data model)
11. The EoS application will report an error if a dataraptor detects some error (e.g. non-unique matching keys, governor limits are violated, a trigger throws an exception, etc.)


You can see the list of Vlocity dataraptors corresponding to the EoS spreadsheet tabs on the _Setting_ tab of the spreadsheet.

### Matching Keys for Data Push (Upload) Process

As noted before, the EoS application requires unique keys for data records to be used as matching (upsert) keys by the _Vlocity Dataraptor_ engine. Practically, within each EoS spreadsheet tab, there is a column or a combination of columns that is treated as a unique key for the purpose of the uploading process. This matching (upsert) key is not the same as Salesforce Id, nor Vlocity Global Key (at least at this moment).

The following pattern is used:
* Vlocity entity code is used if available
* Entity name is used if Vlocity code is not available (e.g. for object types)
* For relationship-entities, a composite matching key is typically used (composed of matching keys of the related entities)

> 
> Matching keys are not marked in any way in the EoS spreadsheet at this moment. For time being, follow the rules above to relatively reliably guess which column (or a combination of column) plays the role of a matching key for a given sheet.
> 
> To be absolutely accurate, you always can navigate into a _load_ dataraptor for a given sheet and look for the upsert key. If you are brave enough, technically you can redefine the matching keys per spreadsheet tab if you find some cases that do not fit the default pattern.
