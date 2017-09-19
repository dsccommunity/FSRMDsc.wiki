# FSRMQuotaTemplateAction

## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **Name** | Key | string | The name of the FSRM Quota Template that this Action is attached to. ||
| **Percentage** | Key | uint32 | This is the threshold percentage the action is attached to. ||
| **Type** | Key | string | The type of FSRM Action. |Email, Event, Command, Report|
| **Ensure** | Write | String | Specifies whether the FSRM Action should exist. |Present, Absent|
| **Subject** | Write | string | The subject of the e-mail sent. Required when Type is Email. ||
| **Body** | Write | string | The body text of the e-mail or event. Required when Type is Email or Event. ||
| **MailTo** | Write | string | The mail to of the e-mail sent. Required when Type is Email. ||
| **MailCC** | Write | string | The mail CC of the e-mail sent. Required when Type is Email. ||
| **MailBCC** | Write | string | The mail BCC of the e-mail sent. Required when Type is Email. ||
| **EventType** | Write | string | The type of event created. Required when Type is Event. |None, Information, Warning, Error|
| **Command** | Write | string | The Command to execute. Required when Type is Command. ||
| **CommandParameters** | Write | string | The Command Parameters. Required when Type is Command. ||
| **KillTimeOut** | Write | sint32 | Int containing kill timeout of the command. Required when Type is Command. ||
| **RunLimitInterval** | Write | sint32 | Int containing the run limit interval of the command. Required when Type is Command. ||
| **SecurityLevel** | Write | string | The security level the command runs under. Required when Type is Command. |None, LocalService, NetworkService, LocalSystem|
| **ShouldLogError** | Write | boolean | Boolean specifying if command errors should be logged. Required when Type is Command. ||
| **WorkingDirectory** | Write | string | The working directory of the command. Required when Type is Command. ||
| **ReportTypes** | Write | string[] | Array of Reports to create. Required when Type is Report. ||

## Description

This resource is used to configures Quota Template Actions for Quota Templates in
File Server Resource Manager.

## Examples

### Example 1

This configuration will create a FSRM Quota Template called '5 GB Hard Limit', with a
Hard Limit of 5GB and threshold percentages of 85 and 100. An e-mail action is bound
to each threshold. An event action is also bound to the 85 percent threshold.

````powershell
Configuration Example
{
    param
    (
        [Parameter()]
        [System.String[]]
        $NodeName = 'localhost'
    )

    Import-DscResource -Module FSRMDsc

    Node $NodeName
    {
        FSRMQuotaTemplate HardLimit5GB
        {
            Name                 = '5 GB Limit'
            Description          = '5 GB Hard Limit'
            Ensure               = 'Present'
            Size                 = 5GB
            SoftLimit            = $False
            ThresholdPercentages = @( 85, 100 )
        } # End of FSRMQuotaTemplate Resource

        FSRMQuotaTemplateAction HardLimit5GBEmail85
        {
            Name       = '5 GB Limit'
            Percentage = 85
            Ensure     = 'Present'
            Type       = 'Email'
            Subject    = '[Quota Threshold]% quota threshold exceeded'
            Body       = 'User [Source Io Owner] has exceed the [Quota Threshold]% quota threshold for quota on [Quota Path] on server [Server]. The quota limit is [Quota Limit MB] MB and the current usage is [Quota Used MB] MB ([Quota Used Percent]% of limit).'
            MailBCC    = ''
            MailCC     = 'fileserveradmins@contoso.com'
            MailTo     = '[Source Io Owner Email]'
            DependsOn  = "[FSRMQuotaTemplate]HardLimit5GB"
        } # End of FSRMQuotaTemplateAction Resource

        FSRMQuotaTemplateAction HardLimit5GBEvent85
        {
            Name       = '5 GB Limit'
            Percentage = 85
            Ensure     = 'Present'
            Type       = 'Event'
            Body       = 'User [Source Io Owner] has exceed the [Quota Threshold]% quota threshold for quota on [Quota Path] on server [Server]. The quota limit is [Quota Limit MB] MB and the current usage is [Quota Used MB] MB ([Quota Used Percent]% of limit).'
            EventType  = 'Warning'
            DependsOn  = "[FSRMQuotaTemplate]HardLimit5GB"
        } # End of FSRMQuotaTemplateAction Resource

        FSRMQuotaTemplateAction HardLimit5GBEmail100
        {
            Name       = '5 GB Limit'
            Percentage = 100
            Ensure     = 'Present'
            Type       = 'Email'
            Subject    = '[Quota Threshold]% quota threshold exceeded'
            Body       = 'User [Source Io Owner] has exceed the [Quota Threshold]% quota threshold for quota on [Quota Path] on server [Server]. The quota limit is [Quota Limit MB] MB and the current usage is [Quota Used MB] MB ([Quota Used Percent]% of limit).'
            MailBCC    = ''
            MailCC     = 'fileserveradmins@contoso.com'
            MailTo     = '[Source Io Owner Email]'
            DependsOn  = "[FSRMQuotaTemplate]HardLimit5GB"
        } # End of FSRMQuotaTemplateAction Resource
    } # End of Node
} # End of Configuration
````

