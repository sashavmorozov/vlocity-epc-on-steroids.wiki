### Version: 1.1, Release date: 2020/11/09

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

Yet another update for EPC on Steroids! We got a lot of positive and inspiring feedback, great suggestions, and community support in general. We are pleased to see that lots of you found something valuable in this project. With this release, we picked up some very interesting requests from the feedback and acted on them. We also moved to the latest available Vlocity CMT version (109) to support all development.

We keep looking at compatibility with new features of v109 (versioning, relationships, etc.). If you spot something - let us know.

Improvements were done to both the spreadsheet template and the back-end. Don't forget to update both.

>
> **Safe harbor**, the EPC on Steroids application is not an official Salesforce product, we make no guarantees on the safety, security, or maintenance of the project or the deployed app and customers should not base their purchasing decision on the current feature set or future roadmap of this application.
>

# Installation Instructions
One of the most frequent feedback from the users was "Oh, the connection process is quite difficult. A lot of app switching and time required. Can it be made a little easier?" We hear you! And of course, it can be made a little easier. Starting with this release, we are including back the connected app, so you don't need to set it up manually. This will save quite some clicks.

A caveat here is that if you are _upgrading_ - please uncheck the connected up when deploying with Vlocity DX, otherwise the installation process will fail. More process improvements coming soon.

Get the latest instructions at https://github.com/sashavmorozov/vlocity-epc-on-steroids/wiki/Installation.-Installation-Instructions

# New Features

## Ability to import data from another spreadsheet  

As the application evolves, we introduce new features, capabilities, and also fix defects. Sometimes the improvements are done to the server-part of the application (and you can easily deploy them with Vlocity DX). But sometimes we make changes to the spreadsheet-part of the application:
* A new column is added
* A formula may be corrected
* New menus and buttons 

This function allows you to import content from your existing (e.g. older) spreadsheet to a new template with just a couple of clicks. You are not upgrading your existing spreadsheet but rather migrating all the data to the new template (with improved structure and functions). You have a choice to migrate data in a controlled tab-by-tab manner or migrate all tabs in one go.

We've seen people still using v0.5 and this is to help you to benefit from new features as soon as possible without a lot of manual work.


## Job to fix picklist not showing properly in CPQ app  

This is my favorite. From time to time, Vlocity EPC does not properly update the available picklists in product configuration. Remember finding yourself in a situation when you added a new picklist value but it does not show up properly in Vlocity CPQ no matter how hard you reset the platform cache? Luckily, we have a job that will fix exactly that problem with a single mouse click. Kudos to our **Marco Ungania** for developing the remedy and sharing it with EPC on Steroids users.  

The job will fix the picklists issue and regenerate the _JSONAttribute__c_ field, so that the Vlocity CPQ application has everything to properly visualize products. Don't forget to reset platform caches, though. This is not done automatically.

![image](https://user-images.githubusercontent.com/46906391/96152733-26825800-0f0d-11eb-8d83-e7bfd0bd346e.png)


## Ability to load Business Accounts and Contacts (non-EPC)  

Remember that EPC on Steroids is really just a data upload tool that understands the data model used by Vlocity EPC? Well, it can also upload non-EPC data with a breeze. With this release, we added the capability to upload business accounts and contacts from the spreadsheet. Comes very handy when creating sample data. This was used to bootstrap the data sample for Vlocity Express as well.

Check it out and let us know if you find it useful, so we can plan further improvements.

>  
> When uploading accounts and contacts, data uniqueness rules apply. A process may complete with an error if you are uploading an account that is suspected by Salesforce to be a duplicate. The _standard account duplicate rule_ is described here: https://help.salesforce.com/articleView?id=matching_rules_standard_account_rule.htm&type=5. You can temporarily disable/ease the rule if needed
>  
  
![image](https://user-images.githubusercontent.com/46906391/98464653-ac1fbd80-21c4-11eb-98cc-cdd10af30f9f.png)

# Bug Fixes

## Jobs are not triggered from EOS in Vlocity

With the latest versions, we noticed that jobs are no longer invoked properly from the EPC on Steroids spreadsheet. That was fixed.

## Price adjustments are not loaded with the "Duplicate Results" error

Another small one

## Value of Date attribute is rejected

And a little improvement to fit new Vlocity validation rules

# Improvements

## Direct attribute assignments loading improvements (allow to override picklist)

In the previous versions, the picklist value for an attribute assignment was always taken from the attribute definition. Now you can override the picklist on the attribute-assignment level

# Documentation

A couple of new how-to articles (including data/configuration import from another spreadsheet)

# Breaking Changes
- n/a

# Other Changes
- n/a
