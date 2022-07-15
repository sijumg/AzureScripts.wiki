Login-AzAccount\
Get-AzSubscription\
Set-AzContext -Subscription\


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

From Cloud shell\
List Azure Firewall Policies\

```
PS /home/siju_manalikatil> az network firewall policy list -g vnethub-canadacentral --out table
Location       Name                          ProvisioningState    ResourceGroup              ThreatIntelMode
-------------  ----------------------------  -------------------  -------------------------  -----------------
canadacentral       -azfwpolicy-canadacentral  Succeeded            -vnethub-canadacentral  Deny
```

Command to add a Network rule Collection named **"filter_collection"**, with a Network rule named **network_rule** , in rule collection group named = **RCG-1**
```
az network firewall policy rule-collection-group collection add-filter-collection -g $rg --policy-name labfwpolicy --rule-collection-group-name RCG-1 --name filter_collection --action Allow --rule-name network_rule --rule-type NetworkRule --description "test" --destination-addresses "202.120.36.15" --source-addresses "202.120.36.13" "202.120.36.14" --destination-ports 12003 12004 --ip-protocols TCP UDP --collection-priority 11002
```
Output\
![image](https://user-images.githubusercontent.com/50022305/179135612-feaa5129-d0d0-4169-90d7-98940a697d92.png)

_**Note: A rule collection could be moved from one rule collection group to another rule collection group.**_
![image](https://user-images.githubusercontent.com/50022305/179136825-ba0f7191-b8e1-4ed2-9455-ce3019818aa0.png)


