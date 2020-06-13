## Purpose
This article explains how you can trigger standard Vlocity maintenance jobs directly from the _EPC on Steroids_ application. The maintenance jobs are a part of a typical product configuration journey and having the ability to trigger the jobs directly from the spreadsheet saves quite some time and nerve.

The following Vlocity maintenance jobs are supported at this moment:

1. Product hierarchy maintenance job
2. Refresh pricebook job
3. Clear managed platform cache job

>
> The business logic for the maintenance jobs is provided by the Vlocity product. You can initiate any of the listed jobs from the Vlocity CMT Administration dashboard as well
>

## How To

### In the Spreadsheet

1. From the taskbar, choose _Catalog Scripts_ > _EPC jobs_ and choose the job you want to initiate 

![](https://github.com/sashavmorozov/github-content/blob/master/vlocity-epc-on-steroids/user-guide/User%20Guide.%20Run%20EPC%20Jobs/step_1.png?raw=true)  

2. Wait while the "Running scripts" message disappears in the spreadsheet user interface

![](https://github.com/sashavmorozov/github-content/blob/master/vlocity-epc-on-steroids/user-guide/User%20Guide.%20Run%20EPC%20Jobs/step_2.png?raw=true)  

3. Allow some time for your job to complete and then check the results in your Salesforce organization. You can see the progress of the initiated jobs using the standard Salesforce job monitoring capabilities

> 
> Note that the jobs are merely initiated and then will be executed in the background (for as long as required based on your catalog configuration and organization resources availability). The _EPC on Steroids_ spreadsheet application will not wait until the completion of the jobs but rater return control to a user immediately once a job is initiated.
> For the progress of initiated jobs, see the job monitor in your Salesforce organization: https://help.salesforce.com/articleView?id=code_apex_job.htm&type=5
> 