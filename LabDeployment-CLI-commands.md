# Deployments

## Virtual Network
rg=vwan-network
location=canadacentral

az network vnet create -g $rg -n vnet-sap-qa --address-prefix 10.204.52.0/24 \
    --subnet-name snet-sap-qa-web --subnet-prefix 10.204.52.0/27 --location $location

az network vnet create -g $rg -n vnet-mgmt --address-prefix 10.204.20.0/24 \
    --subnet-name snet-mgmt --subnet-prefix 10.204.20.0/24 --location $location	

## Vritual Machine
with Public IP\
az vm create \
  --resource-group $rg \
  --name vm1 \
  --image Win2019Datacenter \
  --public-ip-address vm1-pub-ip \
  --subnet snet-mgmt \
  --vnet-name vnet-mgmt \
  --location $location \
  --admin-username mpnadmin \
  --admin-password Pa$$w0rd1234 \
  --no-wait

without Public IP\
az vm create \
  --resource-group $rg \
  --name vm2 \
  --image Win2019Datacenter \
  --public-ip-address "" \
  --subnet snet-sap-qa-web \
  --vnet-name vnet-sap-qa \
  --location $location \
  --admin-username mpnadmin \
  --admin-password Pa$$w0rd1234 \
  --no-wait




## Checking vHUB Route Tables
rg=1-67df07ed-playground-sandbox
az network vhub route-table route list --name defaultroutetable --resource-group $rg --vhub-name lab-vwan-hub