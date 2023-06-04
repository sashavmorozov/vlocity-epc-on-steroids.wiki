### Version: 1.3, Release date: 2023/06/04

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

Zed's not dead, baby. While the project is stable and no major features are being added, changes in Vlocity managed package require us to make slight adjustments to ensure the project stability. We also added the option to deploy EPC on Steroids using CLI tools (yay 😊, terminal-enthusiasts!)

Improvements were done to both the spreadsheet template and the back-end. Don't forget to update both.

>
> **Safe harbor**, the EPC on Steroids application is not an official Salesforce product, we make no guarantees on the safety, security, or maintenance of the project or the deployed app and customers should not base their purchasing decision on the current feature set or future roadmap of this application.
>

# Installation Instructions
Some users expressed concerns about a hanging deployment process when deploying with the Vlocity DX (also known as Salesforce IDX Workbench). We hear you! You can now deploy EPC on Steroids business logic using CLI 🤜🤛 This is a fairly new process - if you experience any issues or have suggestions - please share them with epc-on-steroids@vlocity.com 

Get the latest instructions at https://github.com/sashavmorozov/vlocity-epc-on-steroids/wiki/Installation.-Installation-Instructions

# New Features

## Support "Specification Sub Type" to Offerings Tab   

Simple as that. Now you can tag product offerings as `Simple` or `Bundle`. Saleforce Industries Product Designer uses this property to help you creating structures (hierarchies) of product offerings

# Bug Fixes

## Deployment fails due to GlobalKey is too long for some dataraptors

This happens on some orgs and, to be honest, I couldn't pinpoint the rootcause (which is inside the Vlocity managed package). Thus all dataraptors in the EPC on Steroids are renamed (shortened and truncated by 38 characters only). Some of the names may look odd now (e.g. `EOS_Load Attribute-to-Object Type Assi`). unfortunately, this is as intended

# Improvements
- n/a

# Documentation
- n/a

# Breaking Changes
- n/a

# Other Changes
- n/a
