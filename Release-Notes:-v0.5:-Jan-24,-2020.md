# IN PROGRESS 
### Version: 0.5, Release date: 2020/01/24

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
Starting the new year with a bucket of new cool features (including those many of you asked or even demanded).
This release introduces the ability to retrieve (pull) information about already configured entities from your Salesforce organization into a Google spreadsheet. Adopting the applications for your implementation process becomes even easier. Reusing and sharing catalog configurations between teams and projects get to a new level. Check this quick video to see the feature in action: `ADD QUICK RECO`.

[![Data import from a SFDC organization](https://github.com/sashavmorozov/github-content/blob/master/vlocity-epc-on-steroids/release-notes/v0.5/data-import-thumbnail.png?raw=true)](https://drive.google.com/file/d/1P1MLAL4Ni5g30VmN4Gmxs1eugfzZohnO/view)

We also worked on one of the most annoying parts of the application - connection to a Salesforce organization. Now if your session expires, the application will seamlessly re-establish the connection to your Salesforce organization without the need to do anything manually.

We also improved the application configuration user experience and error detection mechanisms. See more information about these and other features and improvements below.  

For the lastest and greatest spreadsheet template, refer to the [Release History](https://github.com/sashavmorozov/vlocity-epc-on-steroids/releases) page

Many thanks to those who trialed the tool and shared valuable feedback: _abraganza_, _ajager_, _avaishampayan_, _gsaveliev_, _ekutepov_, _fbiricotti_, _thackett_

# Installation Instructions
We added a couple of additional steps into the installation instructions to address certain issues related to the application upgrade. Get the latest instructions at https://github.com/sashavmorozov/vlocity-epc-on-steroids/wiki/Installation-Instructions

# New Features

### Capability: Ability to pull (import) catalog configuration description from a connected Salesforce organization
That's right. We got the capability to reach out to a Salesforce organization and import data back into your EoS spreadsheet. This tremendously helps to kickstart your design journey as well as helps to manage existing configurations. Never before changing existing records have been so easy

>
> At this point, the number of records retrieved from a Salesforce organization is limited by 500 records. E.g. you can import up to 500 product definitions from a connected Salesforce organization into your EoS spreadsheet. This limitation is planned to be addressed in future releases
>

<kbd><img src="https://github.com/sashavmorozov/github-content/blob/master/vlocity-epc-on-steroids/release-notes/v0.5/import-data.gif?raw=true"></kbd>

### Capability: Human-friendly dialog for connection configuration
We crafter a new friendly dialog to support application connection configuration. This improvement also contributes to better application security 

<kbd><img src="https://github.com/sashavmorozov/github-content/blob/master/vlocity-epc-on-steroids/release-notes/v0.5/connection-configuration.png?raw=true" width="256"></kbd>

### Capability: Ability to ignore strikethrough rows
Sometimes we want to keep the data in the sheet for historical purposes and simply strike it out. Now you can do this and the EoS application will simply ignore such rows

<kbd><img src="https://github.com/sashavmorozov/github-content/blob/master/vlocity-epc-on-steroids/release-notes/v0.5/strikethrough-rows.png?raw=true" width="1024"></kbd>

### User Experience: Ability to better detect loading errors
Sometimes due to data issues (e.g. required objects are missing) no data is loaded. But no errors are thrown either. With a new error detection mechanism, the application compares the expected and actual number of created records to spot potential data issues

<kbd><img src="https://github.com/sashavmorozov/github-content/blob/master/vlocity-epc-on-steroids/release-notes/v0.5/error-detection.png?raw=true" width="256"></kbd>

### User Experience: Once connected, provide confirmation message with clearly indicating the connected org name
A little improvement to indicate which organization the EoS app is connected.  

<kbd><img src="https://github.com/sashavmorozov/github-content/blob/master/vlocity-epc-on-steroids/release-notes/v0.5/connection-endpoint.png?raw=true" width="256"></kbd>

# Bug Fixes
- Correcting some bugs in the loading process from non-data tabs
- Correcting some minor mapping bugs for pricing elements

# Improvements
- Codebase structure improvements
- Spreadsheet format and menu improvements

# Breaking Changes
- n/a

# Other Changes
- A new mailing group is set up: epc-on-steroids@vlocity.com. Share the feedback!