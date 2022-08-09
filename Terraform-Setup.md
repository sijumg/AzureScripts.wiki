Git Bash and Azure CLI and Nodejs were already installed.\
Install Terraform version on Windows - version 1.2.6 - basically download an put in a folder and set env. path.\
Install Terraform Extension for Visual Studio Code, Azure Terraform from Microsoft.\
With ACG sandbox resource group is already created, so use the same name in main.tf and also the rg needs to be imported to terraform tfstate file.

### Creating IP Group in an existing Resource Group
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







