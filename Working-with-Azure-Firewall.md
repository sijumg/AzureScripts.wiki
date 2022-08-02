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
## az network firewall policy rule-collection-group

### List
```
cloud@Azure:~$ az network firewall policy rule-collection-group list --policy-name labfwpolicy --resource-group $rg --output table
Command group 'network firewall policy rule-collection-group' is in preview and under development. Reference and support levels: https://aka.ms/CLI_refstatus
Location        Name    Priority    ProvisioningState    ResourceGroup
--------------  ------  ----------  -------------------  -----------------------------
southcentralus  RCG-1   100         Succeeded            1-fae6f782-playground-sandbox
southcentralus  RCG-2   200         Succeeded            1-fae6f782-playground-sandbox
```

### Create
```
az network firewall policy rule-collection-group create --name RCG1 --policy-name labfwpolicy --priority 100 --resource-group $rg
```

## az network firewall policy rule-collection-group collection
### add-filter-collection

Command to add a Network rule Collection named **"filter_collection"**, with a Network rule named **network_rule** , in rule collection group named = **RCG-1**

**add-filter-collection can be used for Network rule and Application rule.**
```
az network firewall policy rule-collection-group collection add-filter-collection -g $rg --policy-name labfwpolicy --rule-collection-group-name RCG-1 --name filter_collection --action Allow --rule-name network_rule --rule-type NetworkRule --description "test" --destination-addresses "202.120.36.15" --source-addresses "202.120.36.13" "202.120.36.14" --destination-ports 12003 12004 --ip-protocols TCP UDP --collection-priority 11002
```
Output\
![image](https://user-images.githubusercontent.com/50022305/179135612-feaa5129-d0d0-4169-90d7-98940a697d92.png)

_**Note: A rule collection could be moved from one rule collection group to another rule collection group.**_
![image](https://user-images.githubusercontent.com/50022305/179136825-ba0f7191-b8e1-4ed2-9455-ce3019818aa0.png)

_**Same filter_collection network rule collection can be created under multiple rule collection group.**_
![image](https://user-images.githubusercontent.com/50022305/179140435-fb99f0c1-daeb-4380-a60b-1b2770dd778d.png)

### add-nat-collection
```
cloud@Azure:~$ az network firewall policy rule-collection-group collection add-nat-collection -n nat_collection --collection-priority 100 --policy-name labfwpolicy -g $rg --rule-collection-group-name RCG-1 --action DNAT --rule-name network_rule --description "test" --destination-addresses "20.225.180.168" --source-addresses "202.120.36.13" "202.120.36.14" --translated-address 128.1.1.1 --translated-port 1234 --destination-ports 12000 --ip-protocols TCP UDP

az network firewall policy rule-collection-group collection add-nat-collection -n nat_collection --collection-priority 100 --policy-name labfwpolicy -g $rg --rule-collection-group-name RCG1 --action DNAT --rule-name network_rule --description "rdp" --destination-addresses "20.231.67.109" --source-addresses "*" --translated-address 10.204.53.4 --translated-port 3389 --destination-ports 3389 --ip-protocols TCP


```


### list
```
cloud@Azure:~$ az network firewall policy rule-collection-group collection list --policy-name labfwpolicy --rcg-name RCG-1 --resource-group $rg --output table
Command group 'network firewall policy rule-collection-group collection' is in preview and under development. Reference and support levels: https://aka.ms/CLI_refstatus
Name    Priority    RuleCollectionType
------  ----------  ----------------------------------
NC2     200         FirewallPolicyFilterRuleCollection
NC1     50000       FirewallPolicyFilterRuleCollection
```

## az network firewall policy rule-collection-group collection rule
### add - Add a new Rule named networkrule22, in a Rule collection named NC2, in a rule collection group called RCG-1
```
az network firewall policy rule-collection-group collection rule add --collection-name NC2 --name networkrule22  --policy-name labfwpolicy --rcg-name RCG-1 --resource-group $rg --rule-type NetworkRule --description "test" --destination-addresses "202.120.36.14" --source-addresses "202.120.36.13" "202.120.36.14" --destination-ports 12003 12004 --ip-protocols TCP UDP
```
![image](https://user-images.githubusercontent.com/50022305/179145278-6f050402-31d0-427d-a10d-2dd3adb38833.png)

![image](https://user-images.githubusercontent.com/50022305/179145088-ddf7fa3d-b22a-4cd0-9d17-187ee57b967c.png)


***Unable to find command to retrieve IP of firewall.


### Add an Application rule to an existing rule collection in an existing rule collection Group


```
az network firewall policy rule-collection-group collection rule add --collection-name application1-app-rule-collection 
--name application1-app-rules-all 
--policy-name azfwpolicy-canadacentral 
--rcg-name application1-rule-collection-group 
--resource-group vnethub-canadacentral 
--rule-type ApplicationRule 
--description "application1 app rules all" 
--target-fqdns email-smtp.us-east-1.amazonaws.com fcm.googleapis.com apis.google.com appleid.apple.com  
--protocols Https=443 
--source-addresses "10.104.40.0/27" "10.104.40.32/27" 
--debug
```

az network firewall policy rule-collection-group collection rule add --collection-name application1-app-rule-collection 
--name application1-app-rules-all 
--policy-name azfwpolicy-canadacentral 
--rcg-name application1-rule-collection-group 
--resource-group vnethub-canadacentral 
--rule-type ApplicationRule 
--description "application1 app rules all" 
--target-fqdns email-smtp.us-east-1.amazonaws.com fcm.googleapis.com apis.google.com appleid.apple.com  
--protocols Https=443 
--source-addresses "10.104.40.0/27" "10.104.40.32/27" 
--debug
