# vWAN and Hub Deployment

vWAN Hub Address space = 10.204.0.0/23
![image](https://user-images.githubusercontent.com/50022305/170801932-934bd7e6-edac-495b-9c8c-df9c6d27faf7.png)

vWAN Hub, FW not enabled yet, and only VPN Gateway
![image](https://user-images.githubusercontent.com/50022305/170801967-293ad95b-a777-4707-85b1-598f41ac0150.png)


Configuring Azure Firewall\
![image](https://user-images.githubusercontent.com/50022305/170803112-02203e71-1c98-4744-b4eb-1d41fb1cbb72.png)

![image](https://user-images.githubusercontent.com/50022305/170803150-9474294a-c4f1-4884-92d4-9dd974fe7c71.png)
FW Policy is needed before FW can be enabled. 
![image](https://user-images.githubusercontent.com/50022305/170803165-c64eeaca-4407-48cf-b0ce-2cf8e2e2d92a.png)

![image](https://user-images.githubusercontent.com/50022305/170803464-8c09242d-8c43-4027-8310-6f88b57a2865.png)

Firewall Deployed
![image](https://user-images.githubusercontent.com/50022305/170803828-692ccbec-1aeb-406d-a86b-1a92d08473c2.png)

Nothing in Default Route Table of vWAN Hub.
![image](https://user-images.githubusercontent.com/50022305/170803919-ed3f9c78-d5a7-4557-affc-3a71307f35ec.png)


Go in Azure Firewall Manager and Security configuration.
Default configuration as below.

![image](https://user-images.githubusercontent.com/50022305/170804096-78a1abb4-070d-47a0-b6c9-2bd99e26615e.png)

Add Connections.
![image](https://user-images.githubusercontent.com/50022305/170804413-3f3dbbdf-99f7-4941-aa5f-419d73d2c79f.png)
![image](https://user-images.githubusercontent.com/50022305/170804645-8c4c98ba-6b99-486a-a74e-fad3158b1a76.png)
Associated to None, Propogating to one, and added a test static route as well.
so Default is still blank.
![image](https://user-images.githubusercontent.com/50022305/170804666-6c6fde2c-7ed9-4b76-8aff-8b1746b39551.png)
and None is also blank
![image](https://user-images.githubusercontent.com/50022305/170804757-0045d113-7870-4f7b-af4e-91385b383e14.png)

Now changing the Azure Firewall policy - FW Manager - virtual Hubs - click on virtual hub\
Private Traffic Prefixes\
![image](https://user-images.githubusercontent.com/50022305/170804960-0d7ef320-913c-4271-b0ab-359e2262134d.png)

before\
![image](https://user-images.githubusercontent.com/50022305/170804893-1885cc54-6116-4da4-b9ce-02a2b9626ece.png)

after enabling only Internet traffic.
warning
![image](https://user-images.githubusercontent.com/50022305/170804987-9038279a-65bd-4294-8e5e-3502502d3b85.png)

Updating virtual hub route table
![image](https://user-images.githubusercontent.com/50022305/170805033-2197d499-e8fa-4873-8239-131c6edde25f.png)

Now Associated the second vnet to Default Route table, and then it showed internet traffic secured by Az Fw.
![image](https://user-images.githubusercontent.com/50022305/170805687-d288a8f8-16c7-4808-ad04-1017e5e557c9.png)
also in VM route table it is showing.
![image](https://user-images.githubusercontent.com/50022305/170805706-aa9a10f6-cd54-4f94-985b-24f976c4243c.png)
also in default route table entry for internet came.

Selected the vnet connection and clicked remove internet traffic secuurity, that removed from here and also from VM routes.

Next went back to Az firewall and made internet traffic back to "None"
![image](https://user-images.githubusercontent.com/50022305/170805888-792e6e32-5d71-4067-af0d-0fe3c39a552a.png)
This removed the internet route from default route table, but added below. which means it is propogating.
![image](https://user-images.githubusercontent.com/50022305/170806367-4ee0a159-eef6-460a-b0a9-93bb45805b5c.png)
checking propogation on default route table.
![image](https://user-images.githubusercontent.com/50022305/170806395-4480a5a9-aac4-403c-a2f1-68ef2e421f95.png)

went ahead and edited propogation, to remove it, and it started another deployment.
made propogation to none route table. so this cleared default route table.
![image](https://user-images.githubusercontent.com/50022305/170806782-20773823-fc49-4759-a04e-644ed73abd4d.png)

Now again trying to enable secure internet traffic but the button is grayed out.
![image](https://user-images.githubusercontent.com/50022305/170806814-bbad2c47-1070-4c07-80d4-4d35adf1523e.png)
so the global setting is needed,

now lets try to add 0.0.0.0 in default route table see what happens.

![image](https://user-images.githubusercontent.com/50022305/170806886-29bcc9cc-77f8-4f08-80a2-897607a6c4c0.png)

It took a while
checking default route table - 
Route is shown there. \
![image](https://user-images.githubusercontent.com/50022305/170807270-27609064-b256-4681-a738-7281cf94a910.png)

However the VM route does not change. so without the FW setting of internet traffic, this will not work.
![image](https://user-images.githubusercontent.com/50022305/170807341-5c6ad103-03a2-440c-a400-c250e9ba25c8.png)

udpated it again. 
lab closed. nowplan for next lab first, too much time when updating route tables

******************************************
# New Deployment
## Built vWAN, vHUB, vNET, VMs
## Secured vHUB, premium, fw-policy
## Next Enabled FW security configuration.
![image](https://user-images.githubusercontent.com/50022305/170824515-172af132-09e6-4075-b749-94d748461114.png)

## Check vHUB route Tables - 
Nothing changed in route table.
## Check VM Routing - 
Nothing changed in routing
## Connecting VNet Connection mgmt
all default\
![image](https://user-images.githubusercontent.com/50022305/170825126-66093e64-6189-46b1-9ca0-61e8548e2773.png)
![image](https://user-images.githubusercontent.com/50022305/170825157-2e898571-288b-40eb-8dab-931b614ac8b4.png)
![image](https://user-images.githubusercontent.com/50022305/170825798-a2db560c-935f-4892-b2af-65b07a8f18bd.png)

![image](https://user-images.githubusercontent.com/50022305/170825912-2442393b-205c-44dc-acd1-08b56bf524bb.png)

### Default Route table\
![image](https://user-images.githubusercontent.com/50022305/170825934-fc2e6f83-529e-48d6-a8cc-96f55954e97c.png)

### None Route table\
![image](https://user-images.githubusercontent.com/50022305/170825959-70bf83aa-125e-473a-a628-5c33d9314a08.png)

### At this time VM routing
VM1 connected VNET\
![image](https://user-images.githubusercontent.com/50022305/170826028-9876c470-db5d-44d8-a761-af3442874609.png)
VM2 not connected\
![image](https://user-images.githubusercontent.com/50022305/170826047-66b65c74-ec24-4e9a-845e-bda293f9c05b.png)

### At this time FW config
![image](https://user-images.githubusercontent.com/50022305/170826067-e5058c7e-6a4e-42dc-909b-847959fdb834.png)

## Now Enabled secure private Traffic As well
![image](https://user-images.githubusercontent.com/50022305/170826099-a59bc859-faaf-4c06-9cdc-c78a5e174eb0.png)
![image](https://user-images.githubusercontent.com/50022305/170826283-593f9fb4-e2e6-495e-b4bd-be2b5671a13e.png)

### Checking Default and None Route Table
Default Route table\
![image](https://user-images.githubusercontent.com/50022305/170826305-ddb38069-b8de-4f55-a75c-1d5b25425a23.png)


None Route Table
This was found that UI, is not consistent so use cli to check check routes, faster and correct. 
![image](https://user-images.githubusercontent.com/50022305/170826326-59173834-3b12-4453-b5df-66cb0c68cb0d.png)

Connections
![image](https://user-images.githubusercontent.com/50022305/170826440-c0103d07-6ff9-48b9-920b-b61a60bafb08.png)

## Next Add second connection to vHUB
![image](https://user-images.githubusercontent.com/50022305/170826643-aa2c8521-e738-45ab-a50c-7cd8091562da.png)
![image](https://user-images.githubusercontent.com/50022305/170827158-213ca309-259e-465d-93fa-1759f535662b.png)
![image](https://user-images.githubusercontent.com/50022305/170827164-89e61532-0bca-44e2-a7e2-4865a32af4d4.png)
### Route Tables
Now None Route table shows empty at some time, but populated at others.
![image](https://user-images.githubusercontent.com/50022305/170827212-d6df9d52-daf5-43ee-ac94-ba455a8531a5.png)
and Deafault Route table
![image](https://user-images.githubusercontent.com/50022305/170827267-042b2e14-c88d-47c1-a44d-be3da7f34070.png)
 Turns out UI can be late to refresh and show still routes in none-route table.
eg see below
![image](https://user-images.githubusercontent.com/50022305/170827458-0f815498-3a33-4a1f-aac9-dfb91759000d.png)

```command to check from cli
az network vhub route-table route list --name defaultRouteTable --resource-group 1-55393af9-playground-sandbox --vhub-name lab-vwan-hub
az network vhub route-table route list --name noneRouteTable --resource-group 1-55393af9-playground-sandbox --vhub-name lab-vwan-hub
```

### VM Routes
![image](https://user-images.githubusercontent.com/50022305/170827560-4f5cbd8a-f091-4450-a13b-13d47d533599.png)
![image](https://user-images.githubusercontent.com/50022305/170827575-474f63d9-6866-461d-8937-e52422f7a7a4.png)

## Now Adding new Route Table
![image](https://user-images.githubusercontent.com/50022305/170827904-d6dadaf7-83bf-48c9-83a2-11c95c501169.png)
in Azure FW it shows
![image](https://user-images.githubusercontent.com/50022305/170827923-9d1d24b3-8c6c-40bb-801f-d67784a82b02.png)
and Route table
![image](https://user-images.githubusercontent.com/50022305/170827977-8c0f476e-3c8c-4b36-80a2-aee612374b92.png)

![image](https://user-images.githubusercontent.com/50022305/170827990-8e6765bb-22a1-4e5f-a9d8-ae840c3dcfbf.png)

and VM2 Routing

![image](https://user-images.githubusercontent.com/50022305/170828025-495390be-ebd4-470c-b293-8060487d097b.png)

### Now Editing new Route table VNET_RT to put default route - 0.0.0.0/0 to Az FW

![image](https://user-images.githubusercontent.com/50022305/170828259-3eb85504-6e99-4373-b755-1b1f61a7782b.png)


Route updated for VNET_RT

![image](https://user-images.githubusercontent.com/50022305/170828225-856656a4-11d6-46c1-bf52-7bce6c57d2e0.png)


This modified the Az FW config. 

![image](https://user-images.githubusercontent.com/50022305/170828199-f8543d79-bbc9-48c0-b471-8a1d9b4aeb5e.png)

and Changed the VM Routing as well.

![image](https://user-images.githubusercontent.com/50022305/170828296-9a34c63d-fdbe-45bf-97fa-5ce7410b7a36.png)

As only Internet is added, if we add private range this will also be protected from here. 
Added those as well.
![image](https://user-images.githubusercontent.com/50022305/170828524-33fd99a6-55ab-4227-a4a7-4b05bf3155db.png)

VM routes show it

![image](https://user-images.githubusercontent.com/50022305/170828650-e17482c3-a8d7-4f00-a5aa-29bac28e091c.png)


Still AZ Fw setting shows unsecured.

![image](https://user-images.githubusercontent.com/50022305/170828632-6afba296-dce3-4e5e-92e7-f5f1746bf1bf.png)
so toggling that manually to see.
did not work, Azure FW settings keep showing unsecured for private.

## Started testing of VM connectivity - 3rd Attempt
VWAN, Hub, VNet, VM, FW, FW policy for RDP DNAT

### RDP to VM1, before connecting VNET to vHUB.
VM1 has a public IP.
When VM1 goes to Internet it uses its assigned public IP.
![image](https://user-images.githubusercontent.com/50022305/170887466-d1dd82ca-3d4a-4bcf-8164-f7ba8aaa7e3f.png)
![image](https://user-images.githubusercontent.com/50022305/170887473-f416ca20-13d2-449f-91c2-78c24cae592a.png)

### Connect both vnet to vHUB.
Still VM1 routing is through same public IP.
and both default and none route table are empty.

Trying RDP through Azure FW.
RDP works for vm2 through Az FW DNAT
RDP also works for vm1 through Az FW DNAT, and it took over the direct RDP.

Checking outbound IP for VM2, which does not have a public IP assigned.
It takes an IP which is not assigned to FW. 
![image](https://user-images.githubusercontent.com/50022305/170888205-0d3fc0dc-194d-43c5-95a1-71b913cf2275.png)
![image](https://user-images.githubusercontent.com/50022305/170888213-6c9e1c0a-b0ff-4dd5-9979-ffc1960c1af9.png)
So this confirms the understanding that all routing is still direct and not going through Az FW.


### configure FW Security for public and private.
![image](https://user-images.githubusercontent.com/50022305/170888245-36838e51-d5fd-49d8-a2f8-706c9df59bf7.png)

both vm rdp is still connected. but outbound internet has stopped.
trying direct ip of vm1, which has now stopped.
Route now goes to vHUB.
![image](https://user-images.githubusercontent.com/50022305/170888959-00d5b96f-b058-4ed0-bb4a-dc3c1d3fde0f.png)
![image](https://user-images.githubusercontent.com/50022305/170889162-87cda73f-4569-4933-a8ca-564b0a810714.png)

FW rule for internet for VM1
After FW rule internet browsing is working from VM1 only. Internet from VM2 is not working.

and VM1 oubound IP using of Fw.
FW rule for VNet to Vnet, from VM2 to VM1 ICMP, after FW rule that is working for VM2. reverse does not work as no FW rule.
![image](https://user-images.githubusercontent.com/50022305/170889638-ab0c3970-9d2d-4e5c-83ef-4d71f05e6e7a.png)

Added internet rule for VM2 as well.
Browsing internernet from vm2 working now through Fw.

create new route table and associated mgmt, vm1 to it.
after this test vm1 internet works, and then add rule for icmp to vm2 and test if that works. 
Internet from VM1 still works
vm2 to vm1 ping still works
vm1 to vm2 ping is failing
added Rule to allow that, and testing now.
![image](https://user-images.githubusercontent.com/50022305/170890281-8ac372fb-f34a-4e76-9001-c950d9c7d0da.png)



mgmt-vnet is associated with custom route table VNETRT

![image](https://user-images.githubusercontent.com/50022305/170890246-af0a734f-89ca-454d-8a15-c3b9fd41a64a.png)

vm1 is part of mgmt-vnet
![image](https://user-images.githubusercontent.com/50022305/170890337-685866e2-7d7b-4b8d-aa72-d5dec5cea41a.png)


Final vm1 to vm2 ping is working through FW
![image](https://user-images.githubusercontent.com/50022305/170890272-f2915ba4-745b-4e30-a2f2-3cdec02cae47.png)

![image](https://user-images.githubusercontent.com/50022305/170890281-8ac372fb-f34a-4e76-9001-c950d9c7d0da.png)

Tested deleting the rule, and it stops.
Also added rule other way now both VMs can talk to each other. 

Next, updated the Default route table to remove 0.0.0.0/0
![image](https://user-images.githubusercontent.com/50022305/170912224-c7a71ca1-b29a-4123-bc80-dfbe92436e74.png)
VM1 route table has updated to - 
![image](https://user-images.githubusercontent.com/50022305/170912285-4f0929b8-d3d5-43b1-bf8f-d35d347154e5.png)

Also from within the VM the outbound IP for internet has changed, which shows that now the traffic for VM1 to internet is direct.
![image](https://user-images.githubusercontent.com/50022305/170912406-792cf9f2-256b-45b7-8584-88e6adca1a95.png)

and at the same time the traffic to VM2 10.204.52.4 is flowing through Az FW.

Verified by updating the Fw rules to only allow VM2 to ping VM1. 
![image](https://user-images.githubusercontent.com/50022305/170913784-abc1065f-80b9-4800-9d68-b216f25df801.png)

result
VM2 can still ping VM1, and goes to internet = both through Azure Firewall
![image](https://user-images.githubusercontent.com/50022305/170913859-c4e7b390-354d-4ebe-9be0-949be8b9b178.png)
![image](https://user-images.githubusercontent.com/50022305/170913881-b9bfcad6-0fdb-467c-83de-3bab47382ea8.png)

VM1 can go to internet, but direct.
and VM1 cannot ping VM2 any more, as the FW rule is removed. it took 10 mins to delete fw rule to take affect, even after update of policy successful.
![image](https://user-images.githubusercontent.com/50022305/170913978-63b247a2-46f9-4771-b79e-b74c84c5389e.png)

so concluding that VM1, attached to default route table, by mgmt-vnet association, is going now direct to internet, and to vnet through FW
VM2, attached to VNETRT route table, through sapqa vnet association is going to internet and vnet, through az FW.












































