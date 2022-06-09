# Deployments

## Virtual Network
rg=vwan-network
location=eastus

az network vnet create -g $rg -n vnet-app --address-prefix 10.204.53.0/24 \
    --subnet-name snet-app --subnet-prefix 10.204.53.0/27 

az network vnet create -g $rg -n vnet-app --address-prefix 10.204.53.0/24 \
    --subnet-name snet-app --subnet-prefix 10.204.53.32/27 

az network vnet create -g $rg -n vnet-db --address-prefix 10.204.20.0/24 \
    --subnet-name snet-db --subnet-prefix 10.204.20.0/27 

az network vnet create -g $rg -n vnet-db --address-prefix 10.204.20.0/24 \
    --subnet-name snet-pe-db --subnet-prefix 10.204.20.32/27 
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
  --subnet snet-db \
  --vnet-name vnet-sap-qa \
  --location $location \
  --admin-username mpnadmin \
  --admin-password Pa$$w0rd1234 \
  --no-wait




## Checking vHUB Route Tables
rg=vwan-network\
az network vhub route-table route list --name defaultroutetable --resource-group $rg --vhub-name lab-vhub


## Deploy vWAN+vHUB+Secured with FW.
rg=1-a386d585-playground-sandbox

az network vwan create --name lab-vwan --resource-group $rg

az network vhub create --address-prefix 10.204.4.0/23 --name lab-vhub --resource-group $rg --vwan lab-vwan


Firewall Policy\
az network firewall policy create --name labfwpolicy --resource-group $rg --sku Premium


FW deployment\
az network firewall create -g $rg -n labfirewall --sku AZFW_Hub --tier Premium --virtual-hub lab-vhub --public-ip-count 3 --firewall-policy labfwpolicy

az network vhub connection create -n dbtohub --vhub-name lab-vhub -g $rg --remote-vnet vnet-db