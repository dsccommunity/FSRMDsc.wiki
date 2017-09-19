# FSRMAutoQuota

## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **Path** | Key | String | The path this FSRM Quota applies to. ||
| **Ensure** | Write | String | Specifies whether the FSRM Quota should exist. |Present, Absent|
| **Disabled** | Write | Boolean | Disables the FSRM Quota applied to this path. ||
| **Template** | Write | String | The name of the FSRM Quota Template to apply to this path. ||

## Description

This resource is used to configure Auto Quotas in File Server Resource Manager.

## Examples

### Example 1

This configuration will assign an FSRM Auto Quota to the path 'd:\users' using the
template '5 GB Limit'.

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
        FSRMAutoQuota DUsers
        {
            Path     = 'd:\Users'
            Ensure   = 'Present'
            Disabled = $false
            Template = '5 GB Limit'
        } # End of FSRMAutoQuota Resource
    } # End of Node
} # End of Configuration
````

