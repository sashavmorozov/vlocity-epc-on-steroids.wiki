# TBD# 
### Version: 0.4, Release date: 2019/12/15

>
>   * [Summary](#summary)
>   * [Installation Instructions](#installation-instructions)
>   * [New Features](#new-features)
>   * [Bug Fixes](#bug-fixes)
>   * [Improvements](#improvements)
>   * [Breaking Changes](#breaking-changes)
>   * [Other Changes](#other-changes)
>

# Summary
This release was primarily focused on making the tool more humane and friendly. Now you have greater insights into what is happenning throughout the process, what errors out (if anything) and much more. A couple of capabilities are introduced as well, including the ability to upload decomposition relationships and (experimental) promotions.  

Get the latest spreadsheet template: [Vlocity.EPC on Steroids.Offering Catalog Bootstrap-20191215-4](https://docs.google.com/spreadsheets/d/1Nu8nDXd8X-d7rGSo9YheraqkGK5M4vD5ObsOrkfwgS0/edit) 

Many thanks to those who trialed the tool and shared valuable feedback: _abraganza_, _gsaveliev_, _ekutepov_, _fbiricotti_.

# Installation Instructions
We added a couple of additional steps into the installation instructions to address some questions arised from the first adopters
https://github.com/sashavmorozov/vlocity-epc-on-steroids/wiki/Installation-Instructions

# New Features

### Capability: Storing transactional process details on uploaded records
Traceability and auditability are very important when you are handling massive configurations together with other participants. Now you can view the following information for each record created or modified by the tool:
1. Application version
2. Spreadsheet URL 
3. Who and when executed the process last time for this record
4. Transaction details

With these details you can trace changes back to the spreadsheet and, with some magic, even implement basic cleanup/rollback mechanisms  


<kbd><img src="https://user-images.githubusercontent.com/46906391/70571788-657da980-1b96-11ea-82e8-ea7698b1fabb.png" width="1024"></kbd>


### Capability: Ability to upload and configure time policies
You can now manage time policies from the spreadsheet. Time policies are not mass-objects but it is great to have yet another item you can automate and re-use in the future. 

<kbd><img src="https://user-images.githubusercontent.com/46906391/70571933-abd30880-1b96-11ea-98f8-5f91c5e1cdba.png" width="1024"></kbd>

### Capability: Diacritics support for offerings, promotions, attributes, and picklists
As we deliver a lot of projects across Europe, we see a lot of products and promotions that contain symbols beyond standard Latin characters. Iceland and Finland are great examples. With the new version, you can use the symbols of the extended alphabet. The codes generated for the entities will convert diacritics to corresponding Latin symbols. We are not supporting non-Latin languages like Russian. Yet.  

<kbd><img src="https://user-images.githubusercontent.com/46906391/70571997-cefdb800-1b96-11ea-85c6-e804edd6bc11.png" width="1024"></kbd>

### Capability: (Experimental) Ability to upload and configure promotions
You can now upload your promotion definitions in bulk. The functionality is in the experimental stage and available for preview. Some features may not work fully - share your feedback!  

<kbd><img src="https://user-images.githubusercontent.com/46906391/70572065-f2286780-1b96-11ea-99d1-bbe26d878ade.png" width="1024"></kbd>


### User Experience: Progress dialog for executed upload operations
The upload process may take some time (minute+), so we made a nice progress dialog to keep the user informed about the current progress and status of the process (including errors). You can also quickly get to the logs once the operation is completed. There are some improvements coming to this capability in future releases.

<kbd><img src="https://user-images.githubusercontent.com/46906391/70573862-b394ac00-1b9a-11ea-8ae5-4cddac56f1ef.gif" width="300"></kbd>


### User Experience: Yes/No values are replaced with checkboxes
A little improvement for spreadsheet configuration. The spreadsheet now looks a little slimmer as well, so that we can put a bit more information on a single screen  

<kbd><img src="https://user-images.githubusercontent.com/46906391/70572398-a2966b80-1b97-11ea-9ba8-6dde97f24117.png" width="256"></kbd>


### User Experience: Loading only checked (selected) records to Vlocity
We introduced a more user-friendly way to upload subsets of data to Vlocity. Now you can check some records in the spreadsheet and the tool will process only those records  
 
<kbd><img src="https://user-images.githubusercontent.com/46906391/70572518-d5d8fa80-1b97-11ea-859e-da828eb85146.png" width="1024"></kbd>

### User Experience: New Help menu
We added a little Help page to have the most important references handy. This includes installation notes, documentation, issue reporting page, etc.  

<kbd><img src="https://user-images.githubusercontent.com/46906391/70572565-ee491500-1b97-11ea-8e53-57ae5d13d048.png" width="512"></kbd>


### User Experience: New Selection menu
With new checkbox-capability, we added the quick operations to choose all records, invert and reverse the selection. Little thing to make the number of clicks less  

<kbd><img src="https://user-images.githubusercontent.com/46906391/70572637-13d61e80-1b98-11ea-8c31-126acd750c11.png" width="512"></kbd>

### User Experience: Ability to set the default font for the spreadsheet
We heard concerns about fonts in the tool. Some people consider them too wide. Well, now you can set and apply your preferred font and make the spreadsheets look like you want.

### Content: Default base object types
Object types may be confusing, especially if you don't have the skeleton (the baseline). A small set of object types is pre-populated to help you bootstrap the project even faster.

# Bug Fixes
- Correcting some bugs in the authorization process that prevented users from setting up a connection to Salesforce
- Correcting some minor typos in Dataraptor mappings

# Improvements
- Codebase structure improvements
- Spreadsheet format improvements for some entities (experimental) to achieve higher information density for a visible screen

# Breaking Changes
- n/a

# Other Changes
- n/a