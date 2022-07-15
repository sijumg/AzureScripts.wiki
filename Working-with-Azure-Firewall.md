Login-AzAccount
Get-AzSubscription
Set-AzContext -Subscription


```
PS C:\Users\siju.manalikatil> az network firewall policy list -g vnethub-canadacentral
The command failed with an unexpected error. Here is the traceback:
'NoneType' object has no attribute 'standard'
Traceback (most recent call last):
  File "D:\a\1\s\build_scripts\windows\artifacts\cli\Lib\site-packages\knack/cli.py", line 231, in invoke
  File "D:\a\1\s\build_scripts\windows\artifacts\cli\Lib\site-packages\azure/cli/core/commands/__init__.py", line 556, in execute
  File "D:\a\1\s\build_scripts\windows\artifacts\cli\Lib\site-packages\azure/cli/core/__init__.py", line 518, in load_arguments
  File "C:\Users\siju.manalikatil\.azure\cliextensions\azure-firewall\azext_firewall\__init__.py", line 32, in load_arguments
    load_arguments(self, command)
  File "C:\Users\siju.manalikatil\.azure\cliextensions\azure-firewall\azext_firewall\_params.py", line 60, in load_arguments
    c.argument('tier', arg_type=get_enum_type(AzureFirewallSkuTier, AzureFirewallSkuTier.standard), help='Tier of an azure firewall. --tier will take effect only when --sku is set')
AttributeError: 'NoneType' object has no attribute 'standard'
To open an issue, please run: 'az feedback'
PS C:\Users\siju.manalikatil> pip install --upgrade azure-mgmt-network
Collecting azure-mgmt-network
  Downloading https://files.pythonhosted.org/packages/4e/7a/3360f0fbc4d8b276ce3170ce2a2928c27a52e3caf768da941a10d8368a4d/azure_mgmt_network-20.0.0-py3-none-any.whl (8.5MB)
     |████████████████████████████████| 8.5MB 3.3MB/s
```
Did not fix issue, so Tried with Cloud Shell, Need to fix above issue for local Powershell, and also probably try visual studio code.

From Cloud shell.
```
PS /home/siju_manalikatil> az network firewall policy list -g vnethub-canadacentral --out table
Location       Name                          ProvisioningState    ResourceGroup              ThreatIntelMode
-------------  ----------------------------  -------------------  -------------------------  -----------------
canadacentral       -azfwpolicy-canadacentral  Succeeded            -vnethub-canadacentral  Deny
```




