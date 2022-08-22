Git Bash and Azure CLI and Nodejs were already installed.\
Install Terraform version on Windows - version 1.2.6 - basically download an put in a folder and set env. path.\
Install Terraform Extension for Visual Studio Code, Azure Terraform from Microsoft.\
With ACG sandbox resource group is already created, so use the same name in main.tf and also the rg needs to be imported to terraform tfstate file.

## Creating IP Group in an existing Resource Group 
### Running it locally with azure cli and bash
Variables not used here
<details>
  <summary>First create main.tf file</summary>

```provider "azurerm" {
  features { }
  skip_provider_registration = "true"
}

resource "azurerm_resource_group" "example" {
  name     = "1-8fb15544-playground-sandbox"
  location = "West US"
}

resource "azurerm_ip_group" "example" {
  name                = "example1-ipgroup"
  location            = azurerm_resource_group.example.location
  resource_group_name = azurerm_resource_group.example.name

  cidrs = ["192.168.0.1", "172.16.240.0/20", "10.48.0.0/12"]

  tags = {
    environment = "Production"
  }
}
```
</details>


Next ran terraform init, terraform plan & terraform apply
<details>
  <summary>terraform plan</summary>

```
cloud@Azure:~/clouddrive/mytest$ terraform plan

Terraform used the selected providers to generate the following execution plan. Resource actions are indicated with the following symbols:
  + create

Terraform will perform the following actions:

  # azurerm_ip_group.example will be created
  + resource "azurerm_ip_group" "example" {
      + cidrs               = [
          + "10.48.0.0/12",
          + "172.16.240.0/20",
          + "192.168.0.1",
        ]
      + id                  = (known after apply)
      + location            = "westus"
      + name                = "example1-ipgroup"
      + resource_group_name = "1-8fb15544-playground-sandbox"
      + tags                = {
          + "environment" = "Production"
        }
    }

  # azurerm_resource_group.example will be created
  + resource "azurerm_resource_group" "example" {
      + id       = (known after apply)
      + location = "westus"
      + name     = "1-8fb15544-playground-sandbox"
    }

Plan: 2 to add, 0 to change, 0 to destroy.

Changes to Outputs:
  + ip_group_name = "example1-ipgroup"

────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────── 

Note: You didn't use the -out option to save this plan, so Terraform can't guarantee to take exactly these actions if you run "terraform apply" now.
```
</details>


Terraform Apply gives error that rg exists, so to fix that terraform import was done.
<details>
  <summary>terraform apply</summary>

```
cloud@Azure:~/clouddrive/mytest$ terraform apply

Terraform used the selected providers to generate the following execution plan. Resource actions are indicated with the following symbols:
  + create

Terraform will perform the following actions:

  # azurerm_ip_group.example will be created
  + resource "azurerm_ip_group" "example" {
      + cidrs               = [
          + "10.48.0.0/12",
          + "172.16.240.0/20",
          + "192.168.0.1",
        ]
      + id                  = (known after apply)
      + location            = "westus"
      + name                = "example1-ipgroup"
      + resource_group_name = "1-8fb15544-playground-sandbox"
      + tags                = {
          + "environment" = "Production"
        }
    }

  # azurerm_resource_group.example will be created
  + resource "azurerm_resource_group" "example" {
      + id       = (known after apply)
      + location = "westus"
      + name     = "1-8fb15544-playground-sandbox"
    }

Plan: 2 to add, 0 to change, 0 to destroy.

Changes to Outputs:
  + ip_group_name = "example1-ipgroup"

Do you want to perform these actions?
  Terraform will perform the actions described above.
  Only 'yes' will be accepted to approve.

  Enter a value: yes

azurerm_resource_group.example: Creating...
╷
│ Error: A resource with the ID "/subscriptions/964df7ca-3ba4-48b6-a695-1ed9db5723f8/resourceGroups/1-8fb15544-playground-sandbox" already exists - to be managed via Terraform this resource needs to be imported into the State. Please see the resource documentation for "azurerm_resource_group" for more information.
│
│   with azurerm_resource_group.example,
│   on main.tf line 6, in resource "azurerm_resource_group" "example":
│    6: resource "azurerm_resource_group" "example" {

```
</details>

Since rg already exists it needs to be imported first using terraform import
<details>
  <summary>terraform import</summary>

```
cloud@Azure:~/clouddrive/mytest$ terraform import azurerm_resource_group.example /subscriptions/964df7ca-3ba4-48b6-a695-1ed9db5723f8/resourceGroups/1-8fb15544-playground-sandbox
azurerm_resource_group.example: Importing from ID "/subscriptions/964df7ca-3ba4-48b6-a695-1ed9db5723f8/resourceGroups/1-8fb15544-playground-sandbox"...
azurerm_resource_group.example: Import prepared!
  Prepared azurerm_resource_group for import
azurerm_resource_group.example: Refreshing state... [id=/subscriptions/964df7ca-3ba4-48b6-a695-1ed9db5723f8/resourceGroups/1-8fb15544-playground-sandbox]

Import successful!

The resources that were imported are shown above. These resources are now in
your Terraform state and will henceforth be managed by Terraform.
```
</details>

After this ran terraform apply again and this created the IP group
<details>
  <summary>terraform apply again</summary>

```
cloud@Azure:~/clouddrive/mytest$ terraform apply
azurerm_resource_group.example: Refreshing state... [id=/subscriptions/964df7ca-3ba4-48b6-a695-1ed9db5723f8/resourceGroups/1-8fb15544-playground-sandbox]

Terraform used the selected providers to generate the following execution plan. Resource actions are indicated with the following symbols:
  + create

Terraform will perform the following actions:

  # azurerm_ip_group.example will be created
  + resource "azurerm_ip_group" "example" {
      + cidrs               = [
          + "10.48.0.0/12",
          + "172.16.240.0/20",
          + "192.168.0.1",
        ]
      + id                  = (known after apply)
      + location            = "westus"
      + name                = "example1-ipgroup"
      + resource_group_name = "1-8fb15544-playground-sandbox"
      + tags                = {
          + "environment" = "Production"
        }
    }

Plan: 1 to add, 0 to change, 0 to destroy.

Changes to Outputs:
  + ip_group_name = "example1-ipgroup"

Do you want to perform these actions?
  Terraform will perform the actions described above.
  Only 'yes' will be accepted to approve.

  Enter a value: yes

azurerm_ip_group.example: Creating...
azurerm_ip_group.example: Still creating... [10s elapsed]
azurerm_ip_group.example: Creation complete after 12s [id=/subscriptions/964df7ca-3ba4-48b6-a695-1ed9db5723f8/resourceGroups/1-8fb15544-playground-sandbox/providers/Microsoft.Network/ipGroups/example1-ipgroup]

Apply complete! Resources: 1 added, 0 changed, 0 destroyed.

Outputs:

ip_group_name = "example1-ipgroup"
```
</details>

State file after import 
<details>
  <summary>terraform state file</summary>

```
cloud@Azure:~/clouddrive/mytest$ cat terraform.tfstate
{
  "version": 4,
  "terraform_version": "1.2.6",
  "serial": 2,
  "lineage": "41e61203-2625-ec6b-62a6-686aa527b032",
  "outputs": {},
  "resources": [
    {
      "mode": "managed",
      "type": "azurerm_ip_group",
      "name": "example",
      "provider": "provider[\"registry.terraform.io/hashicorp/azurerm\"]",
      "instances": []
    },
    {
      "mode": "managed",
      "type": "azurerm_resource_group",
      "name": "example",
      "provider": "provider[\"registry.terraform.io/hashicorp/azurerm\"]",
      "instances": [
        {
          "schema_version": 0,
          "attributes": {
            "id": "/subscriptions/964df7ca-3ba4-48b6-a695-1ed9db5723f8/resourceGroups/1-8fb15544-playground-sandbox",
            "location": "westus",
            "name": "1-8fb15544-playground-sandbox",
            "tags": {},
            "timeouts": {
              "create": null,
              "delete": null,
              "read": null,
              "update": null
            }
          },
          "sensitive_attributes": [],
          "private": "eyJlMmJmYjczMC1lY2FhLTExZTYtOGY4OC0zNDM2M2JjN2M0YzAiOnsiY3JlYXRlIjo1NDAwMDAwMDAwMDAwLCJkZWxldGUiOjU0MDAwMDAwMDAwMDAsInJlYWQiOjMwMDAwMDAwMDAwMCwidXBkYXRlIjo1NDAwMDAwMDAwMDAwfSwic2NoZW1hX3ZlcnNpb24iOiIwIn0="
        }
      ]
    }
  ]
}
```
</details>

### move state file to storage account

<details>
  <summary>create a new storage account and container to store tfstate file</summary>

vi create-storage.sh

```
RESOURCE_GROUP_NAME=1-1b39eda0-playground-sandbox
STORAGE_ACCOUNT_NAME=tfstate$RANDOM
CONTAINER_NAME=tfstate
# Create resource group
az group create --name $RESOURCE_GROUP_NAME --location southcentralus
# Create storage account
az storage account create --resource-group $RESOURCE_GROUP_NAME --name $STORAGE_ACCOUNT_NAME --sku Standard_LRS --encryption-services blob
# Create blob container
az storage container create --name $CONTAINER_NAME --account-name $STORAGE_ACCOUNT_NAME
```
sh create-storage.sh

</details>

<details>
  <summary>create backend.tf file</summary>

```
$ cat backend.tf 
terraform {
    backend "azurerm" {
        resource_group_name  = "1-1b39eda0-playground-sandbox"
        storage_account_name = "tfstate14498"
        container_name       = "tfstate"
        key                  = "terraform.tfstate"
    }
}
```
</details>

<details>
  <summary>terraform init and reinitialize</summary>

```
PS C:\Data\Work\TBS\Cloud\Tru\Deployments\IAC\mytest> terraform init --reconfigure

Initializing the backend...
Acquiring state lock. This may take a few moments...
Do you want to copy existing state to the new backend?
  Pre-existing state was found while migrating the previous "local" backend to the
  newly configured "azurerm" backend. No existing state was found in the newly
  configured "azurerm" backend. Do you want to copy this state to the new "azurerm"
  backend? Enter "yes" to copy and "no" to start with an empty state.

  Enter a value: yes

Releasing state lock. This may take a few moments...

Successfully configured the backend "azurerm"! Terraform will automatically
use this backend unless the backend configuration changes.

Initializing provider plugins...
- Reusing previous version of hashicorp/azurerm from the dependency lock file
- Using previously-installed hashicorp/azurerm v3.17.0

Terraform has been successfully initialized!

You may now begin working with Terraform. Try running "terraform plan" to see
any changes that are required for your infrastructure. All Terraform commands
should now work.

If you ever set or change modules or backend configuration for Terraform,
rerun this command to reinitialize your working directory. If you forget, other
commands will detect it and remind you to do so if necessary.
PS C:\Data\Work\TBS\Cloud\Tru\Deployments\IAC\mytest> 
```
We can see the state file in storage account now. 

</details>

## Working with Azure pipelines
### Azure Pipelines First Code without any variables and basic code
<details>
  <summary> ##1 Azure Pipelines Code without Variables and working code </summary>

```
trigger:
  - none

pool:
  vmImage: ubuntu-latest

stages:
  - stage: 'validate'
    displayName: 'stage - validate'
    jobs:
      - job: 'Jobinstall'
        displayName: 'job - install'
        steps:
          - bash: sudo apt-get install unzip -qy
            displayName: 'Install unzip'
            name: 'install_unzip'
          - task: Cache@2
            displayName: 'Get tf cache'
            inputs:
               key: terraform | $(Agent.OS) | "$(Build.BuildNumber)" | "$(Build.SourceVersion)" | "$(Build.BuildNumber)"
               path: 'firsttest'
          - task: TerraformInstaller@0
            inputs:
              terraformVersion: 'latest'
          - task: TerraformCLI@0
            displayName: 'terraform init'
            inputs:
              command: 'init'
              backendType: 'azurerm'
              backendServiceArm: 'sp-ado-terraform'
              backendAzureRmResourceGroupName: 'ado-tfstate'
              backendAzureRmStorageAccountName: 'tfstate7828'
              backendAzureRmContainerName: 'tfstate'
              backendAzureRmKey: 'terraformtest1.tfstate'
              workingDirectory: 'firsttest'
              allowTelemetryCollection: true
            
          - task: TerraformCLI@0
            displayName: 'terraform plan'
            inputs:
                  command: 'plan'
                  environmentServiceName: 'sp-ado-terraform'
                  allowTelemetryCollection: true
                  workingDirectory: 'firsttest'
                  commandOptions: '-out=tfplan'

             
  
  - stage: 'deploy'
    displayName: 'stage - deploy'
    jobs:
    - deployment: deploy_terraformtest
      displayName: 'job - deploy'
      continueOnError: false
      environment: 'dev'
      strategy:
       runOnce:
        deploy:
          steps:
            - checkout: none
            - bash: sudo apt-get install unzip -qy
              displayName: 'Install unzip'
              name: 'install_unzip'
            - task: Cache@2
              displayName: 'Get tf cache'
              inputs:
               key: terraform | $(Agent.OS) | "$(Build.BuildNumber)" | "$(Build.SourceVersion)" | "$(Build.BuildNumber)"
               path: 'firsttest'
            - task: TerraformInstaller@0
              displayName: 'install'
              inputs:
                terraformVersion: 'latest'

            - task: TerraformCLI@0
              displayName: 'terraform apply'
              inputs:
                command: 'apply'
                environmentServiceName: 'sp-ado-terraform'
                allowTelemetryCollection: true
                commandOptions: 'tfplan'
                workingDirectory: 'firsttest'
```

</details>

<details>
  <summary>Terraform files </summary>
main.tf

```
provider "azurerm" {
  features { }
  }

resource "azurerm_resource_group" "example" {
  name     = "rg-ado-firsttest"
  location = "canadacentral"
}

resource "azurerm_ip_group" "example" {
  name                = "example1-ipgroup"
  location            = azurerm_resource_group.example.location
  resource_group_name = azurerm_resource_group.example.name

  cidrs = ["192.168.0.1", "172.16.240.0/20", "10.48.0.0/12"]

  tags = {
    environment = "Production"
  }
}
```

ado-backend.tf

```
#-----------------------------------------
#Empty backend for Azure DevOps pipelines
#-----------------------------------------
 terraform {
  backend "azurerm" {
      source = "hashicorp/azurerm"
    #  version = "=2.98.0"
  }
 }
```

</details>


<details>
  <summary>Learning from above code </summary>

* did not use any variables
* provided backend informatio in azure pipelines directly, under inputs
* added the unzip install and cache@2 by looking at other SAP code, looks like cache@2 helps in keeping the tfplan available between stages, need to validate this.
* Needed to provide workingDirectory: 'firsttest', for the code to work, else below type error comes 
* WorkingDirectory is where the terraform looks for the tf files and other inputs.
* commandOptions: '-out=tfplan' this enables to store tfplan to be used with apply.
* ado-backend.tf specified to use the azurerm backend and storage account else it was executing with local backend and complaining in next run, in SAP code this is commented out and always need to be updated before pipeline run.

```
/opt/hostedtoolcache/terraform/1.2.7/x64/terraform version
##[error]Error: There was an error when attempting to execute the process '/opt/hostedtoolcache/terraform/1.2.7/x64/terraform'. This may indicate the process failed to start. Error: spawn /opt/hostedtoolcache/terraform/1.2.7/x64/terraform ENOENT
##[error]Error: There was an error when attempting to execute the process '/opt/hostedtoolcache/terraform/1.2.7/x64/terraform'. This may indicate the process failed to start. Error: spawn /opt/hostedtoolcache/terraform/1.2.7/x64/terraform ENOENT
Finishing: terraform init
```


</details>

## Creating resources in multiple subscriptions
Add a provider.tf file which has alias for other subscriptions and subscription id.\
use the provider = azurerm.(alias) in the resource or module.\

the service principal did not have rights on mgmt subscription, so gave below error in the terraform plan

<details>
  <summary>service principal authorization error </summary>

```
Terraform v1.2.7
on linux_amd64
+ provider registry.terraform.io/hashicorp/azurerm v3.18.0
/opt/hostedtoolcache/terraform/1.2.7/x64/terraform plan -var-file=../tfvars/qa/qa.tfvars -out=tfplan
azurerm_resource_group.db_rg: Refreshing state... [id=/subscriptions/xxxxxxxxxxxxxxxxxxxxxxxxxxxxx/resourceGroups/rg-ecomm-qa-db]
module.appsvc_module.data.azurerm_log_analytics_workspace.example: Reading...
azurerm_resource_group.app_rg: Refreshing state... [id=/subscriptions/xxxxxxxxxxxxxxxxxxxxxxxxxxxxx/resourceGroups/rg-ecomm-qa-app]
module.appsvc_module.azurerm_service_plan.main: Refreshing state... [id=/subscriptions/xxxxxxxxxxxxxxxxxxxxxxxxxxxxx2/resourceGroups/rg-ecomm-qa-app/providers/Microsoft.Web/serverfarms/plan-ecomm-qa]
module.appsvc_module.data.azurerm_log_analytics_workspace.example: Read complete after 0s [id=/subscriptions/xxxxxxxxxxxxxxxxxxxxxxxxxxxxx/resourceGroups/msg-app-db/providers/Microsoft.OperationalInsights/workspaces/test-law]
╷
│ Error: Unable to list provider registration status, it is possible that this is due to invalid credentials or the service principal does not have permission to use the Resource Manager API, Azure error: resources.ProvidersClient#List: Failure responding to request: StatusCode=403 -- Original Error: autorest/azure: Service returned an error. Status=403 Code="AuthorizationFailed" Message="The client 'xxxxxxxxxxxxxxxxxxxxxxxxxxxxx' with object id 'xxxxxxxxxxxxxxxxxxxxxxxxxxxxx4' does not have authorization to perform action 'Microsoft.Resources/subscriptions/providers/read' over scope '/subscriptions/xxxxxxxxxxxxxxxxxxxxxxxxxxxxx' or the scope is invalid. If access was recently granted, please refresh your credentials."
│ 
│   with provider["registry.terraform.io/hashicorp/azurerm"].mgmt,
│   on provider.tf line 19, in provider "azurerm":
│   19: provider "azurerm" {
│ 
╵
##[error]Terraform command 'plan' failed with exit code '1'.
##[error]╷
│ Error: Unable to list provider registration status, it is possible that this is due to invalid credentials or the service principal does not have permission to use the Resource Manager API, Azure error: resources.ProvidersClient#List: Failure responding to request: StatusCode=403 -- Original Error: autorest/azure: Service returned an error. Status=403 Code="AuthorizationFailed" Message="The client 'xxxxxxxxxxxxxxxxxxxxxxxxxxxxx' with object id 'xxxxxxxxxxxxxxxxxxxxxxxxxxxxx' does not have authorization to perform action 'Microsoft.Resources/subscriptions/providers/read' over scope '/subscriptions/exxxxxxxxxxxxxxxxxxxxxxxxxxxxx' or the scope is invalid. If access was recently granted, please refresh your credentials."
│ 
│   with provider["registry.terraform.io/hashicorp/azurerm"].mgmt,
│   on provider.tf line 19, in provider "azurerm":
│   19: provider "azurerm" {
│ 
╵

Finishing: Run terraform plan
```



</details>

