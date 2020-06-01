### Version: 0.8, Release date: 2020/06/01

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
A fresh new cut of juicy features and improvements. This release includes a set of new capabilities and user experience. A little icing on a cake is a set of features to help with product model documentation based on the configuration described in the spreadsheet 

# Installation Instructions
No changes to the installation instructions. You can follow the same process to upgrade an existing version of the _EPC on Steroids_ application as well. Get the latest instructions at https://github.com/sashavmorozov/vlocity-epc-on-steroids/wiki/Installation-Instructions

# New Features

### Capability: Ability to start standard Vlocity maintenance jobs from EOS

Now you can start standard Vlocity catalog maintenance jobs directly from the spreadsheet. No need to make changes via the spreadsheet load first and then use the CMT Administration user interface to start necessary jobs. The EPC on Steroids spreadsheet is now a one-stop-shop!

<kbd><img src="https://user-images.githubusercontent.com/46906391/80922240-ffc7cf00-8d7b-11ea-90e7-33f5911138bb.png" width="1024"></kbd>

### Capability: Ability to load hierarchical pricelists

Ever wanted to load hierarchical pricelists? Here you go! 

### Capability: Support context rule sets linking to EPC records 

Although the _EPC on Steroids_ intentionally does not support configuration of Vlocity advanced and context rules, the ability to link existing (or created following the standard approach) context rules is essencial for catalog maintenance. With this release, we introduce the capability to link an existing context ruleset to one of the following entities:
 - Products
 - Pricelists
 - Product's pricelist entries
 - Promotions (both qualification and penalty rules)

Caveat: only one ruleset can be linked at this moment

### Capability: Experimental: Ability to re-execute the last export / import operation

Sometimes, when you are troubleshooting the catalog configuration - you need a quick way to change data and re-execute the operation (e.g. you forgot to put a flag on an attribute assignment). Now you have it. This is an experimental feature. 

### Capability: Log recycling capability

The application generates quite a lot of logs to keep track of the process. Sometimes too much. Once the logs sheet reaches 250 entries - the content will be wiped out 

### User Experience: Add "View in SFDC" button to operation progress page

Navigation between the _EPC on Steroids_ app and Salesforce org may be a little annoying. With this new capability, you can quickly open a default standard Salesforce Lightning view for the records you just loaded. 

Caveat: sometimes, this view does not exist. If you find yourself in this situation - simply create a new view

### Capability: Generate product hierarchy Lucidchart diagram from EOS
What if you could generate a nice product diagram that you can put into a customer-facing documentation directly from the spreadsheet? With a little help from LucidChart, our preferred diagramming tool, you can generate a diagram like this.

XXXXXXXXXXXXXX

# Bug Fixes
- A bucket of small fixes and improvements

# Improvements
- n/a

# Documentation

### Doc:  Update the loading process diagram

### New Home Wiki Page and Key Knowledge Articles
If you just started with the EPC on Steroids, you may find yourself not sure how to start. Fear no more - this article from the user guides is exactly for you. The publication explains the typical sequence of actions when starting from scratch.
https://github.com/sashavmorozov/vlocity-epc-on-steroids/wiki/User-Guide.-Upload-Catalog-Definitions-with-EPC-on-Steroids-from-Scratch
image

![image](https://user-images.githubusercontent.com/46906391/83305462-16d5d180-a201-11ea-80a8-af6b8f60d2c5.png)

# Breaking Changes
- n/a

# Other Changes
- n/a
