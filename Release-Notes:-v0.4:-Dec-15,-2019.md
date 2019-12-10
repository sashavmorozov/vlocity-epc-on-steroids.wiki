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

Get the latest spreadsheet template: [Vlocity.EPC on Steroids.Offering Catalog Bootstrap-201912XX-4](https://docs.google.com/spreadsheets/d/1p09VbN9gxbkd-H5_XUdIGUuqp-qqsy-9EKhO3MTZUIQ/edit?usp=sharing) `UPDATE THE LINK` 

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

With this details you can trace changes back to the spreadsheet and, with some magic, even implement basic cleanup/rollback mechanisms

### Capability: Ability to upload and configure time policies
You can now manage time policies from the spreadsheet. Time policies are not mass-objects but it is great to have yet another item you can automate and re-use in the future

### Capability: Diacritics support for offerings, promotions, attributes and picklists
As we deliver a lot of projects across Europe, we see a lot of products and promotions that contain symbols beyond standard Latin characters. Iceland and Finland are great example. With the new version, you can use the symbols of the extended alphabet. The codes generated for the entites will convert diacritics to corresponding Latin symbols. We are not supporting non-Latin languages like Russian. Yet.

### Capability: (Experimental) Ability to upload and configure promotions
You can now upload your promotion definitions in bulk. The functionality is in the experimental stage and avaialable for preview. Some feature may not work fully - share your feedback!

### User Experience: Progress dialog for executed upload operations
The upload process may take some time (minute+), so we made a nice progress dialog to keep the user informed about the current progress and status of the process (including errors). You can also quickly get to the logs once the operation is completed. There are some improvements coming to this capability in future releases.

### User Experience: Yes/No values are replaced with checkboxes
A little improvement for spreadsheet configuration. The spreadsheet now looks a little slimmer as well, so that we can put a bit more information on a single screen

### User Experience: Loading only checked (selected) records to Vlocity
We introduced a more user-friendly way to upload subsets of data to Vlocity. Now you can check some records in the spreadsheet and the tool will process only those records

### User Experience: New Help menu
We added a little Help page to have the most important references handy. This includes installation notes, documentation, issue reporting page, etc.

### User Experience: New Selection menu
With new checkbox-capability, we added the quick operations to choose all records, invert and reverse the selection. Little thing to make the number of clicks less

### User Experience: Ability to set default font for the spreadsheet
We heared concerns about fonts in the tool. Some people consider them too wide. Well, now you can set and apply your preferred font and make the spreadsheets look like you want.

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