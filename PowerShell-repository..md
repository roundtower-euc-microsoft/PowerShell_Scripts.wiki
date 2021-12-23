The end user computing PowerShell repository.

Part of the design goal behind the PowerShell scripts is to make use of configuration files to eliminate the need to modify scripts between projects. In addition, the configuration files will help eliminate the need for input at runtime. The process can then be verified to produce data files that can become artifacts to validate and document the results of the processes. 

The format for the config files is JSON. JSON allows for a key/value pairing that can be imported natively in PowerShell:

{ 'key' : 'Value' }

For a migration script you would create a config file:<br>
{<br>
'SourceTenantName' : 'OldDomain.onmicrosoft.com',<br>
'DestinationTenantName' : 'NewDomain.onmicrosoft.com'<br>
}<br>

In PowerShell:<br>
$Config = Get-Content -path "Config.JSON" | ConvertFrom-JSON<br>
$temp = $Config.SourceTenantName
