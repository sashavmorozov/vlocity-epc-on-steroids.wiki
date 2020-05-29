>
> * [EOS Setup](#eos-setup)
> * [Foundation Entities](#foundation-entities)
> * [Offerings](#offerings)
> * [Promotions](#promotions)
> * [Digital Commerce](#digital-commerce)
> * [Order Management](#order-management)
> * [Final Touch and Ad-Hoc](#final-touch-and-ad-hoc)
>

The _EPC on Steroids_ application allows catalog design and configuration teams to upload a number of different artifacts from the spreadsheet into the Vlocity EPC. Some of these artifacts are fundamental and can be loaded into the Vlocity EPC independently (e.g. definitions for object types, attributes, picklists, etc.), while others need some supporting entities uploaded as pre-requisites (e.g. definitions of promotion assignments require both promotions and offerings definitions uploaded first). 

This reasonably puts a question: if one starts from scratch, what is the right sequence to load records from EoS into the Vlocity EPC, so that the offers and other artifacts can be successfully used by Vlocity modules like EPC, CPQ, and OM?

>
> The dependencies are based on the Vlocity data model and are not specific to the _EPC on Steroids_ application. Simply put, if you use standard Vlocity EPC Console, you would have to respect exactly the same dependencies. For example, one needs to create an attribute and a product definition first and only then assign the attribute to a product definition regardless of a tool used for the configuration process.
>  
> If some pre-requisite entities are missing, the upload process can still (_technically_) be marked as successful even if no records have been created. Where possible, the _EPC on Steroids_ application detects that a particular loading process did not create an expected number of records and shows a warning to a user.
>

In this article, we share a _suggested_ sequence of steps to load artifacts from the _EPC on Steroids_ spreadsheet into Vlocity EPC. The steps are grouped into **stages** (steps within a particular stage can be executed in any order). We, nevertheless, provided some recommended sequence. Some steps of the process can be omitted if not applicable to your case.

The suggested process structure is schematically illustrated below. Use this diagram as a reference and tailor the process to your environment and requirements.

<a target="_blank" href="https://github.com/sashavmorozov/github-content/blob/master/vlocity-epc-on-steroids/user-guide/uploading-sequence/eos-uploading-sequence.png?raw=true"><img src="https://github.com/sashavmorozov/github-content/blob/master/vlocity-epc-on-steroids/user-guide/uploading-sequence/eos-uploading-sequence.png?raw=true"></a>

A similar process flow is also available in the _EPC on Steroids_ spreadsheet for your reference. You can use this diagram to follow the process and tick off the boxes which are completed.

### EOS Setup
First and foremost, the application should be properly installed and configured. For the details on the application installation and configuration, please refer to the <a target="_blank" href="https://github.com/sashavmorozov/vlocity-epc-on-steroids/wiki/Installation.-Installation-Instructions">Installation Instructions</a>

### Foundation Entities
**Foundation entities** are the entities that do not have any pre-requisites and can be uploaded into Vlocity EPC on their own (unless explicitly mentioned, e.g. picklist values require picklists to be defined first). These entities, among others, include:
 - Object types
 - Attribute categories
 - Attributes
 - Picklists
 - Picklist values
 - etc.

For non-foundational entities, the loading process can be thought of as:
 1. Loading **atomic entities** that represent atomic business artifacts (things) in the Vlocity catalog. Such entities typically rely on foundation entities.

 2. Loading **relationship entities** that further enrich definitions of atomic entities by stitching together related entities. Such entities rely on atomic entities that should be uploaded first.

### Offerings
 - Offerings
 - Offerings Structure
 - Attribute Assignments
 - etc.

### Promotions
 - Promotions
 - Promotion Assignments
 - etc.

### Digital Commerce
 - Catalogs
 - Catalogs Hierarchies
 - Catalog to Product Relationships
 - etc.

### Order Management
 - Specifications
 - Specs Structure
 - Specs Attribute Assignments
 - etc. 

### Final Touch and Ad-Hoc

Once data is uploaded into the Vlocity EPC, you will need to execute catalog maintenance jobs and other tweaks that you have on your project