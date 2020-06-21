### Version: 0.9, Release date: 2020/06/20

> 
> - [Summary](#summary)
> - [Installation Instructions](#installation-instructions)
> - [New Features](#new-features)
>     + [Capability: Ability to upload group cardinality for product relationships](#capability--ability-to-upload-group-cardinality-for-product-relationships)
>     + [Capability: Support context rule sets linking to promotion price adjustments](#capability--support-context-rule-sets-linking-to-promotion-price-adjustments)
>     + [Capability: View a record in Salesforce](#capability--view-a-record-in-salesforce)
>     + [Capability: Ability to regenerate uuid from EOS spreadsheet](#capability--ability-to-regenerate-uuid-from-eos-spreadsheet)
>     + [UX: Code uniqueness validation and conditional formatting](#ux--code-uniqueness-validation-and-conditional-formatting)
> - [Bug Fixes](#bug-fixes)
> - [Improvements](#improvements)
> - [Documentation](#documentation)
>     + [Early Adopter Notes](#early-adopter-notes)
>     + [User Guide. Run Standard Vlocity Maintenance Jobs](#user-guide-run-standard-vlocity-maintenance-jobs)
> - [Breaking Changes](#breaking-changes)
> - [Other Changes](#other-changes)
> 

# Summary

This release further improves the catalog design documentation process and introduces a couple of functional capabilities. On top of that, a small bucket of fixes was done based on feedback from early adopters. Feedback matters. We are moving closer to bring the application to a wider group of users.

If you are interested in bringing the app to your projects, see the [notes for early adopters](https://github.com/sashavmorozov/vlocity-epc-on-steroids/wiki/Getting-Started.-Early-Adopters-Note) 

Also, nice news on the performance front. The original 6 minutes execution limit for a single data upload process was lifted to 30 minutes (for G Suite Business license). With the G Suite Business license, you can upload far more than 5K records in a single run. It will take a while though. With the Consumer or G Suite Free edition, you will be limited by the original 6 minutes execution time per script. For further details, see https://developers.google.com/apps-script/guides/services/quotas


# Installation Instructions
No changes to the installation instructions. You can follow the same process to upgrade an existing version of the _EPC on Steroids_ application as well. Get the latest instructions at https://github.com/sashavmorozov/vlocity-epc-on-steroids/wiki/Installation-Instructions

# New Features

### Capability: Ability to upload group cardinality for product relationships

With previous versions, a popular question was "How do I upload group cardinality with EPC on Steroids?" Now you can do it from the "Offerings Structure tab". Look for the "Min Children" and "Max Children" columns

<kbd><img src="https://user-images.githubusercontent.com/46906391/85205071-0a80f800-b319-11ea-9551-905b1c78207a.png" width="1024"></kbd>

### Capability: Support context rule sets linking to promotion price adjustments

Now you can assign existing context rules to price adjustments configured for a promotion 

### Capability: View a record in Salesforce 

Ever wanted to look at a particular uploaded record once a process is completed? We are here to help you. With version 0.9, you can check a single record in a spreadsheet and get redirected to a corresponding record in a Salesforce organization (Salesforce Lightning user interface is used only).

Caveat: The feature is enabled to all sheets with some small exceptions.

<kbd><img src="https://user-images.githubusercontent.com/46906391/85205648-f63efa00-b31c-11ea-8a77-96ecefe6898b.png" width="1024"></kbd>

### Capability: Ability to regenerate uuid from EOS spreadsheet 

Similarly, how you can (re)generate global keys from Vlocity Build Tool and Vlocity DX, now you can do it from the EPC on Steroids as well.

<kbd><img src="https://user-images.githubusercontent.com/46906391/85205788-db20ba00-b31d-11ea-997a-e1e6704282fa.png" width="1024"></kbd>

### UX: Code uniqueness validation and conditional formatting 

Since codes are used to uniquely identify a record in Salesforce when upserting records from the EPC on Steroids spreadsheet, it is critical to ensure entity code uniqueness. We introduced corresponding data validation and conditional formatting rules to help you to identify non-unique keys.

<kbd><img src="https://user-images.githubusercontent.com/46906391/84596265-e9259500-ae5c-11ea-9a00-45231fa1fa7e.png" width="1024"></kbd>


# Bug Fixes
- Vlocity Attribute Display Sequence support
- Vlocity Attribute are not tagged as "assigned to Product object"

# Improvements
- Entity code generation formula was further fine-tuned to remove trailing "_" symbols, improve the support of "-" symbol and read entity code prefix from the Settings tab
- Now you can check offers or specs with standard checkboxes and initiate the JSON regeneration process

# Documentation

### Early Adopter Notes
Welcome, an early adopter and a brave explorer: https://github.com/sashavmorozov/vlocity-epc-on-steroids/wiki/Getting-Started.-Early-Adopters-Note

### User Guide. Run Standard Vlocity Maintenance Jobs
A new user guide on running EPC jobs from EPC on Steroids. Get from https://github.com/sashavmorozov/vlocity-epc-on-steroids/wiki/User-Guide.-Run-Standard-Vlocity-Maintenance-Jobs

# Breaking Changes
- n/a

# Other Changes
- n/a
