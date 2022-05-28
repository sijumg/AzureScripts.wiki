# Deployments

## Virtual Network

az network vnet create -g 1-55393af9-playground-sandbox -n vnet-sap-qa --address-prefix 10.204.52.0/24 \
    --subnet-name snet-sap-qa-web --subnet-prefix 10.204.52.0/27 --location eastus

az network vnet create -g 1-55393af9-playground-sandbox -n vnet-mgmt --address-prefix 10.204.20.0/24 \
    --subnet-name snet-mgmt --subnet-prefix 10.204.20.0/24 --location eastus	

## Vritual Machine

with Public IP\
az vm create \
  --resource-group 1-55393af9-playground-sandbox \
  --name vm1 \
  --image Win2019Datacenter \
  --public-ip-address vm1-pub-ip \
  --subnet snet-mgmt \
  --vnet-name vnet-mgmt \
  --location eastus \
  --admin-username mpnadmin \
  --admin-password <<password>>
  --no-wait

without Public IP\
az vm create \
  --resource-group 1-55393af9-playground-sandbox \
  --name vm1 \
  --image Win2019Datacenter \
  --public-ip-address "" \
  --subnet snet-mgmt \
  --vnet-name vnet-mgmt \
  --location eastus \
  --admin-username mpnadmin \
  --admin-password <<password>>
  --no-wait
