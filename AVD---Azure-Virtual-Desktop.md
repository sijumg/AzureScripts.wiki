
## Scaling Script
### Create Automation Account

Downloaded the script from here.\
https://docs.microsoft.com/en-us/azure/virtual-desktop/set-up-scaling-script
```
New-Item -ItemType Directory -Path "C:\Temp" -Force
Set-Location -Path "C:\Temp"
$Uri = "https://raw.githubusercontent.com/Azure/RDS-Templates/master/wvd-templates/wvd-scaling-script/CreateOrUpdateAzAutoAccount.ps1"
# Download the script
Invoke-WebRequest -Uri $Uri -OutFile ".\CreateOrUpdateAzAutoAccount.ps1"
```

![image](https://user-images.githubusercontent.com/50022305/159829803-2084de0b-4f67-4cc1-856a-65c97d5e6edd.png)
![image](https://user-images.githubusercontent.com/50022305/159829842-fe053864-5d8b-4803-9740-504a5adccc0c.png)

Webhook URI: https://c3c5428b-44ae-4fbf-b987-d5b5e64752eb.webhook.cc.azure-automation.net/webhooks?token=2B83RFL3x1I3ydUkHm4dgZmmKi5NBzUz7FZXhOm1Mfg%3d

![image](https://user-images.githubusercontent.com/50022305/159830303-b81e6333-dc6e-4e1e-bf34-ae60d06c80f1.png)

### Create Run As account
Next created the Run As account under automation Account
![image](https://user-images.githubusercontent.com/50022305/159831767-299e8bf9-aa8a-43af-9364-37cb51b16b70.png)

A new user is created and added in the IAM
![image](https://user-images.githubusercontent.com/50022305/159832520-42656812-fb07-45e0-a82a-68e25c08f28e.png)

Run As Details
![image](https://user-images.githubusercontent.com/50022305/159832353-ae97bb91-2784-4439-a03d-4ca5663a0e42.png)

### Create Logic App
