The easiest way to get the EPC on Steroids up and running is to deploy it using Vlocity DX toolkit. 

## Prerequisites
1. Target Salesforce organization is available 
2. Vlocity Communication application is installed and configured 

## Pre-Deployment Steps
1. Install _Vlocity DX_ on your local machine. You can use [this link](http://vlocity.s3-website-us-east-1.amazonaws.com/electron/index.html) to get the latest Vlocity DX release distributive
2. Clone `EPC on Steroids` repository (https://github.com/sashavmorozov/vlocity-epc-on-steroids) to your local machine using a preferred set of tools

## Deployment Steps
1. Configure Vlocity DX to use the cloned repository as a source
![](https://raw.githubusercontent.com/sashavmorozov/github-content/master/ConfigureVDX_1.png)
2. Configure Vlocity DX to use the target Salesforce organization as a target
3. Wait while Vlocity DX compares configurations of the source (the repository) and the target (the organization)
4. Choose all artifacts in the source and click the `Migrate` button
5. Wait while Vlocity DX deploys source artifacts to the target environment. This can take a couple of minutes
6. Check that all source artifacts are tagged as `Migrated`


## Post Deployment Steps

## Other Notes