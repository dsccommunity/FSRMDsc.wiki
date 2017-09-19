# FSRMFileScreenTemplateAction

## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **Name** | Key | string | The name of the FSRM File Screen Template that this Action is attached to. ||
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

This resource is used to configure File Screen Template Actions for File Screen
Templates in File Server Resource Manager.

## Examples

### Example 1

This configuration will create an Active FSRM File Screen Template called 'Block Some Files',
with three include groups. An e-mail and event action is bound to the File Screen Template.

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
        FSRMFileScreenTemplate FileScreenSomeFiles
        {
            Name         = 'Block Some Files'
            Description  = 'File Screen for Blocking Some Files'
            Ensure       = 'Present'
            Active       = $true
            IncludeGroup = 'Audio and Video Files', 'Executable Files', 'Backup Files'
        } # End of FSRMFileScreenTemplate Resource

        FSRMFileScreenTemplateAction FileScreenSomeFilesEmail
        {
            Name      = 'Block Some Files'
            Ensure    = 'Present'
            Type      = 'Email'
            Subject   = 'Unauthorized file matching [Violated File Group] file group detected'
            Body      = 'The system detected that user [Source Io Owner] attempted to save [Source File Path] on [File Screen Path] on server [Server]. This file matches the [Violated File Group] file group which is not permitted on the system.'
            MailBCC   = ''
            MailCC    = 'fileserveradmins@contoso.com'
            MailTo    = '[Source Io Owner Email]'
            DependsOn = "[FSRMFileScreenTemplate]FileScreenSomeFiles"
        } # End of FSRMFileScreenTemplateAction Resource

        FSRMFileScreenTemplateAction FileScreenSomeFilesEvent
        {
            Name      = 'Block Some Files'
            Ensure    = 'Present'
            Type      = 'Event'
            Body      = 'The system detected that user [Source Io Owner] attempted to save [Source File Path] on [File Screen Path] on server [Server]. This file matches the [Violated File Group] file group which is not permitted on the system.'
            EventType = 'Warning'
            DependsOn = "[FSRMFileScreenTemplate]FileScreenSomeFiles"
        } # End of FSRMFileScreenTemplateAction Resource
    } # End of Node
} # End of Configuration
````

