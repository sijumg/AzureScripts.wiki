Two Modules Az and AzureRM\
Az is the new one to be used.

```
PS C:\WINDOWS\system32> Get-Module

ModuleType Version    Name                                ExportedCommands
---------- -------    ----                                ----------------
Manifest   3.1.0.0    Microsoft.PowerShell.Management     {Add-Computer, Add-Content, Checkpoint-Computer, Clear-Con...
Manifest   3.1.0.0    Microsoft.PowerShell.Utility        {Add-Member, Add-Type, Clear-Variable, Compare-Object...}
Script     2.0.0      PSReadline                          {Get-PSReadLineKeyHandler, Get-PSReadLineOption, Remove-PS...
```

```
PS C:\WINDOWS\system32> Install-Module -Name Az -AllowClobber
Untrusted repository
You are installing the modules from an untrusted repository. If you trust this repository, change its
InstallationPolicy value by running the Set-PSRepository cmdlet. Are you sure you want to install the modules from
'PSGallery'?
[Y] Yes  [A] Yes to All  [N] No  [L] No to All  [S] Suspend  [?] Help (default is "N"): A
```
After installing checking and selecting context

```
PS C:\Temp> Login-AzAccount
WARNING: TenantId 'b9fec68c-c92d-461e-9a97-3d03a0f18b82' contains more than one active subscription. First one will be
selected for further use. To select another subscription, use Set-AzContext.

Account                  SubscriptionName               TenantId                             Environment
-------                  ----------------               --------                             -----------
aaaaaaaaa Visual Studio Enterprise – MPN       aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa AzureCloud


PS C:\Temp> Get-AzSubscription

Name                                                     Id                                   TenantId
----                                                     --                                   --------


PS C:\Temp> Get-AzContext

Name                                     Account             SubscriptionName    Environment         TenantId
----                                     -------             ----------------    -----------         --------



Set-AzContext -Subscription ""


```



In Azure CLI
```
az account list
az account show
az account set --subscription "CA-name of your subscription"
az group list - verify with this
```


using Rest Methods. 

PS C:\Users\siju.manalikatil> $token = Get-AzAccessToken
PS C:\Users\siju.manalikatil> $SubscriptionId = "xxxxxx"
PS C:\Users\siju.manalikatil> $request = @{
>>             Method = 'GET'
>>             Uri    = 'https://management.azure.com/subscriptions/' + $SubscriptionId + '/providers/Microsoft.ApiManagement/deletedservices?api-version=2021-08-01'
>>             Headers = @{Authorization = "Bearer $($token.Token)"}
>>         }
PS C:\Users\siju.manalikatil> Invoke-RestMethod @request

value
-----
{}

