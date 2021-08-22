### Version: 1.2, Release date: 2021/08/22

> 
> - [Summary](#summary)
> - [Installation Instructions](#installation-instructions)
> - [New Features](#new-features)
> - [Bug Fixes](#bug-fixes)
> - [Improvements](#improvements)
> - [Documentation](#documentation)
> - [Breaking Changes](#breaking-changes)
> - [Other Changes](#other-changes)
> 

# Summary

Long time, everyone! We are happy to continue investing time and effort in the tool as we see it brings value to you. We brought a couple of new features (for example managing object type layouts) and improved the installation process (it was quite unstable lately). Check out changes in the Installation Notes!

This release was tested on Salesforce Communications v230 (Summer'21) and the new Vlocity Product Designer.

Improvements were done to both the spreadsheet template and the back-end. Don't forget to update both.

>
> **Safe harbor**, the EPC on Steroids application is not an official Salesforce product, we make no guarantees on the safety, security, or maintenance of the project or the deployed app and customers should not base their purchasing decision on the current feature set or future roadmap of this application.
>

# Installation Instructions
Google regularly introduce improvements to its Google Script platform but, occasionally, they break some functionality of EPC on Steroids. The new application deployment model is one of such improvements (so we even had to provide a separate workaround document https://salesforce.quip.com/XkleAbh9yjMQ). 

🤞 To a certain extent, we found a less hacky approach to address this change on the Google Script platform side. With v1.2, we will try using test deployments and see if it helps to improve the stability of the tool and process. There are some changes to the installation process - take a look!

Get the latest instructions at https://github.com/sashavmorozov/vlocity-epc-on-steroids/wiki/Installation.-Installation-Instructions

# New Features

## Baseline support of product console UX elements (layouts & section)  

Good news everyone! With EPC on Steroids, now you can manage object type layouts. Here is what we added:
* **Object Layouts** tab (supports push to the catalog and pull from the catalog)
* **UI Facets** tab (supports push to the catalog and pull from the catalog)
* **UI Sections** tab (supports push to the catalog and pull from the catalog)
* **Layout Configuration** tab (supports only push to the catalog but not pull)

We also included a sample of an object type with a baseline layout on the **Layout Configuration** tab. Feel free to copy-paste-extend.

The layout management is supported both for the original Vlocity Product Console and for the new Vlocity Unified Product Designer. Keep in mind that the new Vlocity Unified Product Designer supports the **General Property** facet only.

The suggested sequence of data loading will be:
1. **Object Layouts** tab (assign your new layout to an appropriate object type)
2. **UI Facets** tab (usually you won't need to do anything here, really)
3. **UI Sections** tab (neither here)
4. **Layout Configuration** tab (this is your layout configuration playground)

![image](https://user-images.githubusercontent.com/46906391/129939597-6318b14f-ecad-4367-be4e-5f8844b4e80d.png)

![image](https://user-images.githubusercontent.com/46906391/129939902-4f58fd88-5af6-41b0-9363-9ece9497f150.png)


# Bug Fixes

## Authentication process is broken due to changes in getCallbackUrl

See changes in the Installation Instructions

# Improvements
- n/a

# Documentation
- n/a

# Breaking Changes
- n/a

# Other Changes
- n/a
