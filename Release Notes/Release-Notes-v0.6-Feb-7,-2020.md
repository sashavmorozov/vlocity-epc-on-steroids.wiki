### Version: 0.6, Release date: 2020/02/07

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
This release theme is _Vlocity Digital Commerce_. EPC on Steroids now supports key Vlocity Digital Commerce data artifacts like _catalogs_, _catalog relationships_ and _catalog-to-product relationships_. If you didn't have a chance to play with Vlocity Digital Commerce API this is probably the best time to start. With EPC on Steroids, you can quickly build an overlay of entities necessary for Digital Commerce on top of your existing catalog configuration.   

For the lastest and greatest spreadsheet template, refer to the [Release History](https://github.com/sashavmorozov/vlocity-epc-on-steroids/releases) page.

As usual, appreciation to those who trialed the tool and shared valuable feedback: _abraganza_, _ajager_, _avaishampayan_, _gsaveliev_, _ekutepov_, _fbiricotti_, _thackett_

# Installation Instructions
No changes to the installation instructions. You can follow the same process to upgrade an existing version of the _EPC on Steroids_ application as well. Get the latest instructions at https://github.com/sashavmorozov/vlocity-epc-on-steroids/wiki/Installation-Instructions

# New Features

### Capability: Ability to upload Catalogs, Catalog Relationships and Catalog-to-Product Relationships to SFDC 
Now you can upload these entities into a Salesforce organization in bulk. Ever wanted to put some stress on Vlocity Digital Commerce but didn't have time to create enough data - now is your time

<kbd><img src="https://github.com/sashavmorozov/github-content/blob/master/vlocity-epc-on-steroids/release-notes/v0.6/catalog-entities.png?raw=true" width="1024"></kbd>

### Capability: Ability to import Catalogs, Catalog Relationships and Catalog-to-Product Relationships from SFDC 
Similarly, now you can pull already existing configurations (up to 500 of records) from Salesforce into the spreadsheet

<kbd><img src="https://github.com/sashavmorozov/github-content/blob/master/vlocity-epc-on-steroids/release-notes/v0.6/catalog-entities-import.png?raw=true" width="1024"></kbd>

### User Experience: A new connection confirmation page
Just a little better page. Nothing else  

<kbd><img src="https://github.com/sashavmorozov/github-content/blob/master/vlocity-epc-on-steroids/release-notes/v0.6/connection-confirmation.png?raw=true" width="1024"></kbd>

<kbd><img src="https://github.com/sashavmorozov/github-content/blob/master/vlocity-epc-on-steroids/release-notes/v0.6/connection-failure.png?raw=true" width="1024"></kbd>

# Bug Fixes
- n/a

# Improvements
- n/a

# Breaking Changes
- The application now uses the latest version of Bootstrap libraries. Some user interface elements may look a little odd. If you spot a thing - report a bug

# Other Changes
- n/a