## Background

Throughout our implementation experience, we heard the following typical complains from our customers and partners:

 1. There is no standard template I can use to quickly and accurately design my catalog in Vlocity
 1. I need to spend a significant amount of time to prepare the foundation structure for the catalog
 1. There are no bulk-operations available and I spend a lot of time doing repeatative manual activities
 1. I am looking for some copy-paste/cloning experience when configuring the catalog in Vlocity

The _EPC on Steroids_ is a toolkit aimed to automate and streamline Vlocity EPC design and configuration processes to address the conserns mentioned above. Simply put, the _EPC on Steroids_ is "smart" Google spreadsheet document that can automatically convert your design artifacts (spreadsheet definitions) into Vlocity catalog artifacts (products, attributes, picklists and other records). The application includes two key elements:
 1. A project-agnostic template for detailed (low-level) product catalog design
 1. A set of automation capabilities to convert the design into Vlocity terms and push it to a target Salesforce org

![](https://dummyimage.com/600x400/fff/aaa.png&text=Tool+creen)  

Depading on what your role is, you may find additional value from the toolkit. Check the [Value Proposition](https://google.com) page for more details

## EPC on Steroids Benefits

 1. Promoting consistent EPC design practices by using a predefined template to document the product model design
 1. Enabling artifacts sharing between projects, thus promoting configuratin re-use
 1. Ability to collaborate on the design and configuration by team members, in parallel
 1. Ability to automatically push the product model design, the "to-be" model, to a Salesforce org, the "as-is" model
 1. Ability to push the product model design to different Salesforce orgs (note that this is not a replacement for a proper release management process)
 1. The massive improvement in configuration accuracy and turn-around - fewer clicks, shorter time-to-configure, faster time-to-market
 1. Ability to consistently generate Vlocity codes for product model artifacts (picklists, attributes, offers, categories, etc.)
 1. Ability to leverage other spreadsheet tools, including formulas, conditional formatting, lookups, macros and scripts, etc.
 1. Provide a shareable catalog configuration design format for customers, partners and 3rd parties

## Benchmark

We ran a simple scenario to use as a benchmark and count the number of clicks required to configure a simple product offering for iPhone 11 Pro Max. Turns out, when starting from scratch, a catalog implementation engineer has to make `~100-200` clicks and `1-2h` to set up the model. Compare this to `10-20` clicks and `5 minutes` with the _EPC on Steroids`

For more information on the benchmark test, refer to [iPhone 11 Pro Max Configuration Benchmark](https://google.com)

## Typical Use Case

Let's loook at a typical product configuration process with the _EPC on Steroids_:
![](https://dummyimage.com/600x400/fff/aaa.png&text=Process+sample)  

Simply put, 
 1. A catalog designer may start with importing low-level catalog design definitions from a Salesforce organization (if something is already configured)
 1. A catalog designer further defines low-level catalog design definitions in the Google spreadsheet (with copy-paste, formulas and other great things coming from the Excel)
 2. A catalog designer then pushes a button to apply the changes to a Salesforce organization

Quickly, precisely and without hundreds of clicks

## Key Capabilities

Key user-facing automation capabilities provided by the _EPC on Steroids_:
 1. Collaboration and versioning capabilities backed by Google Spreadsheets engine
 1. Uploading low-level catalog design from a Google spreadsheet document to a connected Salesforce organization
 1. Downloading low-level catalog design from a connected Salesforce organization int a Google spreadsheet document
 1. Starting key EPC maintanance jobs directly from a Google spreadsheet document
 
An important aspect of the processing is the ability to handle large data volumes (e.g. uploading up to 1,500 product records in one go), security (authorization with OAuth 2.0, connection management) and troubleshooting capabilities (detailed logging, errors identification).

## Limitations
 
 1. The main focus of the tool is to give you more agility into catalog management areas where changes are happen quickly (product configuration, price changes, promotion introduction, etc.). Areas where changes happen less frequently (e.g. context rules, advanced rules, etc.) are beyond the focus of the tool. You can keep working with these artifacts using standard Vlocity capabilities
 1. The _EPC on Steroids_ is not a part of Vlocity product portfolio at this moment and is positioned as a field/custom implementation






.

