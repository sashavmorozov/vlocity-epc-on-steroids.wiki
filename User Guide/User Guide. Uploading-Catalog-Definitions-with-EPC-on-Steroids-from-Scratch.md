>
> * [Foundation Entities](#foundation-entities)
> * [Atomic Entities: Offerings and Other Specifications](#atomic-entities-offerings-and-other-specifications)
> * [Relationship Entities: Relationships for Offerings and Other Specifications](#relationship-entities-relationships-for-offerings-and-other-specifications)
> * [Atomic Entities: Promotions](#atomic-entities-promotions)
> * [Relationship Entities: Relationships for Promotions](#relationship-entities-relationships-for-promotions)
> * [Atomic Entities: Order Management (for future use)](#atomic-entities-order-management-for-future-use)
> * [Relationship Entities: Relationships for Order Management](#relationship-entities-relationships-for-order-management)
> * [Others](#others)
>

The _EPC on Steroids_ application allows catalog design and configuration teams to upload a number of different artifacts from the spreadsheet into the Vlocity EPC. Some of these artifacts are fundamental and can be loaded into the Vlocity EPC independently (e.g. definitions for object types, attributes, picklists, etc.), while others need some supporting entities uploaded as pre-requisites (e.g. definitions of promotion assignments require both promotions and offerings definitions uploaded first). 

This reasonably puts a question: if one starts from scratch, what is the right sequence to load records from EoS into the Vlocity EPC, so that the offers and other artifacts can be successfully used by Vlocity modules like EPC, CPQ, and OM?

>
> The dependencies are based on the Vlocity data model and are not specific to the _EPC on Steroids_ application. Simply put, if you use standard Vlocity EPC Console, you would have to respect exactly the same dependencies. For example, one needs to create an attribute and a product definition first and only then assign the attribute to a product definition regardless of a tool used for the configuration process.
>  
> If some pre-requisite entities are missing, the upload process can still (_technically_) be marked as successful even if no records have been created. Where possible, the _EPC on Steroids_ application detects that a particular loading process did not create an expected number of records and shows a warning to a user.
>

In this article, we share a _suggested_ sequence of steps to load artifacts from the _EPC on Steroids_ spreadsheet into Vlocity EPC. The steps are grouped into **stages** (steps within a particular stage can be executed in any order). Some steps of the process can be omitted if not applicable to your case.

The suggested process structure is schematically illustrated below. Use this diagram as a reference and tailor the process to your environment and requirements.

<kbd><a target="_blank" href="https://github.com/sashavmorozov/github-content/blob/master/vlocity-epc-on-steroids/user-guide/uploading-sequence/eos-uploading-sequence.png?raw=true"><img src="https://github.com/sashavmorozov/github-content/blob/master/vlocity-epc-on-steroids/user-guide/uploading-sequence/eos-uploading-sequence.png?raw=true" width="512"></a></kbd>

A similar process flow is also available in the _EPC on Steroids_ spreadsheet for your reference.

### Foundation Entities
**Foundation entities** are the entities that do not have any pre-requisites and can be uploaded into Vlocity EPC on their own (unless explicitly mentioned, e.g. picklist values require picklists to be defined first).

* Object Types

* Picklists
  * Picklist Values (requires picklists uploaded first)

* Attribute Categories
  * Attributes (requires attribute categories uploaded first; may require picklists uploaded first)

* Pricelists
  * Pricelist Elements-Charges (requires pricelists uploaded first)
  * Pricelist Elements-Adjustments (requires pricelists uploaded first)
  * Time Plans (requires pricelists uploaded first)
  * Time Policies (requires pricelists uploaded first)

### Atomic Entities: Offerings and Other Specifications

**Atomic entities** are the entities representing atomic business artifacts (things) in the Vlocity catalog. Such entities typically rely on foundation entities.

* Offerings

### Relationship Entities: Relationships for Offerings and Other Specifications

**Relationship entities** further enrich definitions of atomic entities by stitching together related entities. Such entities rely on atomic entities that should be uploaded first.

* Attribute-to-Object Type Assignments
* Offerings Structure
* Attribute Assignments
* Pricing-Pricelist Entries

### Atomic Entities: Promotions

**Atomic entities** are the entities representing atomic business artifacts (things) in the Vlocity catalog. Such entities typically rely on foundation entities.

* Promotions

### Relationship Entities: Relationships for Promotions

**Relationship entities** further enrich definitions of atomic entities by stitching together related entities. Such entities rely on atomic entities that should be uploaded first.

* Promotion Assignments

### Atomic Entities: Order Management (for future use)

**Atomic entities** are the entities representing atomic business artifacts (things) in the Vlocity catalog. Such entities typically rely on foundation entities.

* Product and Service Specifications
* Manual Queues
* Systems
  * System Interfaces

### Relationship Entities: Relationships for Order Management

**Relationship entities** further enrich the definition of atomic entities by stitching together related entities. Such entities rely on atomic entities that should be uploaded first.

* Decomposition Relationships

### Others

Once data is uploaded into the Vlocity EPC, you will need to execute catalog maintenance jobs and other tweaks that you have on your project