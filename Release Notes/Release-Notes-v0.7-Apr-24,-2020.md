### Version: 0.7, Release date: 2020/04/23

>
>   * [Summary](#summary)
>   * [Installation Instructions](#installation-instructions)
>   * [New Features](#new-features)
>   * [Bug Fixes](#bug-fixes)
>   * [Improvements](#improvements)
>   * [Documentation](#documentation)
>   * [Breaking Changes](#breaking-changes)
>   * [Other Changes](#other-changes)
>

# Summary
Sadly, this release unnecessarily stuck in the pipeline for a good extra month. However, better late than never. This release brings a number of usability and stability improvements. We made sure that the application leverages the most current platform capabilities (no, this is not about Lightning Web Components). The application was migrated to [Chrome V8 runtime framework](https://developers.google.com/apps-script/guides/v8-runtime) and [Bootstrap 4.4](https://getbootstrap.com/docs/4.4/). 

We also physically separated commercial offerings and specifications (product, service, resource) into individual tabs to stress on the fact that they are different concepts from TMForum SID perspective (even if all of them land in Salesforce Product2 object).

For the lastest and greatest spreadsheet template, refer to the [Release History](https://github.com/sashavmorozov/vlocity-epc-on-steroids/releases) page.

As usual, appreciation to those who trialed the tool and shared valuable feedback: _abraganza_, _ajager_, _amishra_, _avaishampayan_, _gsaveliev_, _ekutepov_, _emeloni_, _fbiricotti_, _thackett_. Sign up for the latest news on the #epc-on-steroids channel!

# Installation Instructions
No changes to the installation instructions. You can follow the same process to upgrade an existing version of the _EPC on Steroids_ application as well. Get the latest instructions at https://github.com/sashavmorozov/vlocity-epc-on-steroids/wiki/Installation-Instructions

# New Features

### Capability: Ability to upload non-offer specification from a separate tabs 
We physically separated commercial offerings and specifications (product, service, resource) into individual tabs to stress on the fact that they are different concepts from TMForum SID perspective (even if all of them land in Salesforce Product2 object).

<kbd><img src="https://github.com/sashavmorozov/github-content/blob/master/vlocity-epc-on-steroids/release-notes/v0.7/specs-tabs.png?raw=true" width="1024"></kbd>

### Capability: Ability to upload product classes 
Now you can tag product records as "Product Classes" directly from the EPC on Steroids. With product classes, one leverage the beauty of product-based decomposition and orchestration for Vlocity Order Management.
Currently, this capability is available for the Offerings and Specifications tabs (look for the _Is Class_ column).

<kbd><img src="https://github.com/sashavmorozov/github-content/blob/master/vlocity-epc-on-steroids/release-notes/v0.7/product-class.png?raw=true" width="1024"></kbd>

### User Experience: New Vlocity-styled icons
We got nice new icons for the application!

<kbd><img src="https://github.com/sashavmorozov/github-content/blob/master/vlocity-epc-on-steroids/release-notes/v0.7/new-icons.png?raw=true" width="1024"></kbd>

### User Experience: Advance process management experience
We made improvements to user experience for long operations like loading hundreds of records. You now can precisely follow the process and track the results for each step. See the status report to get a complete overview of the loading process

<kbd><img src="https://github.com/sashavmorozov/github-content/blob/master/vlocity-epc-on-steroids/release-notes/v0.7/status-report.png?raw=true" width="1024"></kbd>

# Bug Fixes
- A bucket of small fixes and improvements

# Improvements
### Platform: Application migration to Chrome V8 runtime framework  
Google Apps Script is now supported by the V8 runtime that powers Chrome and Node.js (https://developers.google.com/apps-script/guides/v8-runtime). The EPC on Steroids project was recently migrated to the new runtime and some side-effects may pop up here and there (we try to spot and fix them as soon as possible).

Check the [FAQ](https://github.com/sashavmorozov/vlocity-epc-on-steroids/wiki/Support.-FAQ#q3-i-started-the-process-but-the-progress-bar-does-not-move-a-bit) if you experiencing issues running the application.

### Platform: Application migration to Bootstrap 4.4  
The latest styles and capabilities from the Bootstrap framework are now available for the _EPC on Steroids_.

### Platform: Logging improvements  
The logging approach was improved to provide better log accessibility and completeness.

# Documentation

### New Home Wiki Page and Key Knowledge Articles
We made a simple [wiki-home page](https://github.com/sashavmorozov/vlocity-epc-on-steroids/wiki) to help users to navigate through the documentation. Check the content for quick links to installation instructions, instructions on uploading and downloading data, running EPC jobs, etc. Not everything is ready but the way how documentation is managed is fundamentally changed. This will be a significant focus in coming releases.

If you want to contribute to documentation - help will be much appreciated.

# Breaking Changes
- The application now uses the latest version of Bootstrap libraries. Some user interface elements may look a little odd. If you spot a thing - report a bug

# Other Changes
### Default pricelist is 2020 now
Welcome to 2020!

