# Deployments

## Virtual Network
rg=vwan-network
location=eastus

az network vnet create -g $rg -n vnet-app --address-prefix 10.204.53.0/24 --subnet-name snet-app --subnet-prefix 10.204.53.0/27 

az network vnet create -g $rg -n vnet-db --address-prefix 10.204.54.0/24 --subnet-name snet-db --subnet-prefix 10.204.54.0/27 

az network vnet create -g $rg -n vnet-pe --address-prefix 10.204.2.0/24 --subnet-name snet-app --subnet-prefix 10.204.2.0/24

az network vnet create -g $rg -n vnet-app --address-prefix 10.204.53.0/24 --subnet-name snet-app --subnet-prefix 10.204.53.32/27 

az network vnet create -g $rg -n vnet-db --address-prefix 10.204.20.0/24 --subnet-name snet-db --subnet-prefix 10.204.20.0/27 

az network vnet create -g $rg -n vnet-db --address-prefix 10.204.20.0/24 --subnet-name snet-pe-db --subnet-prefix 10.204.20.32/27 

10.204.20.32

## Vritual Machine
with Public IP\
az vm create \
  --resource-group $rg \
  --name vm3 \
  --image Win2019Datacenter \
  --public-ip-address vm3-pub-ip \
  --subnet snet-pe-db \
  --vnet-name vnet-db \
  --admin-username mpnadmin \
  --admin-password Pa$$w0rd1234 \
  --no-wait

without Public IP\
az vm create \
  --resource-group $rg \
  --name vm2 \
  --image Win2019Datacenter \
  --public-ip-address "" \
  --subnet snet-app \
  --vnet-name vnet-app \
  --location $location \
  --admin-username mpnadmin \
  --admin-password Pa$$w0rd1234 \
  --no-wait






## Checking vHUB Route Tables
rg=vwan-network\
az network vhub route-table route list --name defaultroutetable --resource-group $rg --vhub-name lab-vhub


## Deploy vWAN+vHUB+Secured with FW.
rg=1-a386d585-playground-sandbox

Run 'az config set extension.use_dynamic_install=yes_without_prompt' to allow installing extensions without prompt

Create vWAN, Takes 1 min\
az network vwan create --name lab-vwan --resource-group $rg

Automate Below\
```
cloud@Azure:~$ az network vwan create --name lab-vwan --resource-group $rg
The command requires the extension virtual-wan. Do you want to install it now? The command will continue to run after the extension is installed. (Y/n): Y
```
Create vHub, Takes 3 mins
az network vhub create --address-prefix 10.204.4.0/23 --name lab-vhub --resource-group $rg --vwan lab-vwan


Firewall Policy, takes 1 min\
az network firewall policy create --name labfwpolicy --resource-group $rg --sku Premium

Automate Below\
```
cloud@Azure:~$ az network firewall policy create --name labfwpolicy --resource-group $rg --sku Premium
The command requires the extension azure-firewall. Do you want to install it now? The command will continue to run after the extension is installed. (Y/n): Y
```


FW deployment, takes 7.44\
az network firewall create -g $rg -n labfirewall --sku AZFW_Hub --tier Premium --virtual-hub lab-vhub --public-ip-count 3 --firewall-policy labfwpolicy

az network vnet create -g $rg -n vnet-app --address-prefix 10.204.53.0/24 --subnet-name snet-app --subnet-prefix 10.204.53.0/27 

az network vnet create -g $rg -n vnet-pe --address-prefix 10.204.2.0/24 --subnet-name snet-app --subnet-prefix 10.204.2.0/24

az network vnet create -g $rg -n vnet-db --address-prefix 10.204.54.0/24 --subnet-name snet-db --subnet-prefix 10.204.54.0/27 

az network vhub connection create -n apptohub --vhub-name lab-vhub -g $rg --remote-vnet vnet-app

az network vhub connection create -n petohub --vhub-name lab-vhub -g $rg --remote-vnet vnet-pe

az network vhub connection create -n dbtohub --vhub-name lab-vhub -g $rg --remote-vnet vnet-db

az network firewall policy rule-collection-group create --name RCG1 --policy-name labfwpolicy --priority 100 --resource-group $rg

az network firewall policy rule-collection-group collection add-nat-collection -n nat_collection --collection-priority 100 --policy-name labfwpolicy -g $rg --rule-collection-group-name RCG1 --action DNAT --rule-name network_rule --description "rdp" --destination-addresses "20.231.67.109" --source-addresses "*" --translated-address 10.204.53.4 --translated-port 3389 --destination-ports 3389 --ip-protocols TCP
