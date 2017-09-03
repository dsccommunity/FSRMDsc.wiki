# Welcome to the FSRMDsc wiki

Here you will find all the information you need to make use of the FSRMDsc
DSC resources, including details of the resources that are available, current
capabilities and known issues, and information to help plan a DSC based
implementation of FSRMDsc.

Please leave comments, feature requests, and bug reports in then
[issues section](../issues) for this module.

## Getting started

To get started download FSRMDsc from the [PowerShell Gallery](http://www.powershellgallery.com/packages/FSRMDsc/)
and then unzip it to one of your PowerShell modules folders
(such as $env:ProgramFiles\WindowsPowerShell\Modules).

To install from the PowerShell gallery using PowerShellGet (in PowerShell 5.0)
run the following command:

    Find-Module -Name FSRMDsc -Repository PSGallery | Install-Module

To confirm installation, run the below command and ensure you see the FSRMDsc
DSC resources available:

    Get-DscResource -Module FSRMDsc

## Included resources

 - [FSRMSettings](FSRMSettings)
 - [FSRMClassification](FSRMClassification)
 - [FSRMClassificationProperty](FSRMClassificationProperty)
 - [FSRMClassificationPropertyValue](FSRMClassificationPropertyValue)
 - [FSRMClassificationRule](FSRMClassificationRule)
 - [FSRMFileScreen](FSRMFileScreen)
 - [FSRMFileScreenAction](FSRMFileScreenAction)
 - [FSRMFileScreenTemplate](FSRMFileScreenTemplate)
 - [FSRMFileScreenTemplateAction](FSRMFileScreenTemplateAction)
 - [FSRMFileScreenExclusion](FSRMFileScreenExclusion)
 - [FSRMFileGroup](FSRMFileGroup)
 - [FSRMQuota](FSRMQuota)
 - [FSRMQuotaAction](FSRMQuotaAction)
 - [FSRMQuotaTemplate](FSRMQuotaTemplate)
 - [FSRMQuotaTemplateAction](FSRMQuotaTemplateAction)
 - [FSRMAutoQuota](FSRMAutoQuota)
