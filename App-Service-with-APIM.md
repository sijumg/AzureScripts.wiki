# App Service Deployment
## Create ASP.net core App for APIM testing using Sample
Create ASP.NET core app in Visual Studio following below link\
Link - https://carldesouza.com/create-an-asp-net-core-api-in-visual-studio-and-publish-to-azure/


![image](https://user-images.githubusercontent.com/50022305/167980612-0d6beaca-4b26-4be1-8a76-6685cd99c0a2.png)

Deployed the App locally\
![image](https://user-images.githubusercontent.com/50022305/167986392-37bb90a4-fc59-4829-a58d-616f5877c52d.png)



Did not follow the section of adding properties kept it simple.
![image](https://user-images.githubusercontent.com/50022305/168404240-27ce9303-f6bc-4fe3-b733-1a78bc5cead1.png)

then published the app\
![image](https://user-images.githubusercontent.com/50022305/167987032-fc1c806a-be46-4bcc-b28a-8aa7bc71f04f.png)

result as below, when browsing the webapp\

![image](https://user-images.githubusercontent.com/50022305/168404264-f492f14c-c879-415f-8cb1-ae8113fb52f9.png)

## Added Swagger Configuration to be used for APIM OpenAPI
Now to use APIM section, first swagger needed to be added, so followed second link for Swagger\
https://carldesouza.com/how-to-add-api-management-apim-to-an-azure-app-service/

swagger Link\
https://carldesouza.com/adding-swagger-openapi-to-an-asp-net-web-api/

During the creation using above link, it throw an error during build.
"the type or namespace name could not be found are you missing an assembly reference"

It turned out we needed to add - using microsoft.openapi.models, which was not in blog.

![image](https://user-images.githubusercontent.com/50022305/168404378-923102b9-b209-41b9-87b1-a9efb2589023.png)

after that build and published and we can see below result now in webapp.

![image](https://user-images.githubusercontent.com/50022305/168404428-1a4eaff7-98e7-45fc-b73b-e6ab3936a178.png)

![image](https://user-images.githubusercontent.com/50022305/168404446-1d5363fc-d117-4495-a33d-5430a5ef575b.png)


# APIM Configuration
Now continuing with APIM configuration.
Configured OpenAPI pointing to the backed App service.\
use the swagger.json url for the OpenApi specification.

![image](https://user-images.githubusercontent.com/50022305/170617966-ad21e271-23e2-4cc2-88b0-fc262f448c9e.png)


![image](https://user-images.githubusercontent.com/50022305/168939898-bb1597b5-41c8-4674-ab78-a43e4aa3a309.png)

Test with Get, and its success\
![image](https://user-images.githubusercontent.com/50022305/168940021-2675f14a-6ff0-4311-9c26-9c02633070cb.png)

![image](https://user-images.githubusercontent.com/50022305/168940217-dd639c16-3300-49f6-ad74-b384c990464c.png)

 
## Enabled Private Endpoint for App Service. 
![image](https://user-images.githubusercontent.com/50022305/168939760-b8973566-5c64-4848-a2e9-5f56cca65704.png)


This breaks connection from APIM.\
Below is from APIM Developer\
![image](https://user-images.githubusercontent.com/50022305/168944870-e58cf11c-78f3-4ae5-b5a2-86976dd94b00.png)

## Test from a VM to see if it works over Private endpoint

## APIM Consumption
Tried same from Consumption APIM, and this can actually tell us IP used by Consumption APIM\
![image](https://user-images.githubusercontent.com/50022305/168944963-a6a56b6d-ccb1-4997-8d70-8b658ed5082d.png)

When trying to look at APIM IP's for consumption plan, this IP does not get listed, and is only found in all the Canada Central IP's range\
Link where the reference was given in microsoft\
https://docs.microsoft.com/en-us/azure/api-management/api-management-howto-ip-addresses
![image](https://user-images.githubusercontent.com/50022305/168947367-591874b0-a17f-4f0d-bdf8-fb88a7b909f3.png)
![image](https://user-images.githubusercontent.com/50022305/168947767-6b2e3ef2-bec1-4833-949a-31265e06eeda.png)


![image](https://user-images.githubusercontent.com/50022305/168947134-f1b50ad8-cf73-4161-981a-af8d797df6d2.png)




Open API Limitation.
https://docs.microsoft.com/en-us/azure/api-management/virtual-network-concepts?tabs=stv2#subnet-size

## Securing API's - Rate Limit & removing Platform information
In APIM, under Design, inbound rules added below code\
```
<inbound>
    <rate-limit calls="3" renewal-period="15" />
    <base />
</inbound>
```
![image](https://user-images.githubusercontent.com/50022305/170621644-72438211-1bce-45bd-b78a-8373c1a5c387.png)


affect\
![image](https://user-images.githubusercontent.com/50022305/170621609-311c69c3-30a6-43a7-bd81-1512aa336467.png)


Similarly under outbound processing added code to remove the x-powered-by, so that it does not tell that App is asp.net\

Before\
![image](https://user-images.githubusercontent.com/50022305/170621923-a1a81a76-594a-47b1-a541-18f59b27a6b2.png)


After\
![image](https://user-images.githubusercontent.com/50022305/170621959-384d47d7-05d4-4624-a15c-2a185c85742c.png)

## APIM Consumption with Filtering WAF IP.
### Add IP Filter to restrict access to APIM from specific external IP's
Under APIM Design, add below in the inbound global parameters.\
address range can also be used\
```
<ip-filter action="allow | forbid">
    <address>address</address>
    <address-range from="address" to="address" />
</ip-filter>
```
https://docs.microsoft.com/en-ca/azure/api-management/api-management-access-restriction-policies#RestrictCallerIPs

![image](https://user-images.githubusercontent.com/50022305/170627823-66e76cdc-4d23-4888-916a-a19eea6acd5b.png)
To find the right IP to add, use below method of trace from postman.


## Find the IP or X-Forwarded-For information in APIM Trace for external calls.
For this, first get the subscription key from API, and then use Postman to send get request to APIM URL, with subscription key and APIM-trace enabled.

![image](https://user-images.githubusercontent.com/50022305/170627580-72a6b58d-6394-4286-9d9e-3b6e3edc94e4.png)


![image](https://user-images.githubusercontent.com/50022305/170627424-49666e10-2d13-486d-a448-6ea168e5a3a0.png)

# App Service Configuration

## Adding Access Restriction in WebApp, on top of APIM Filter.
to find the self ip = https://api.my-ip.io/ip

before any access restriction. App service is accessible from internet\
![image](https://user-images.githubusercontent.com/50022305/171698451-59452c24-bc05-40c3-9869-0fe422d6fe42.png)

![image](https://user-images.githubusercontent.com/50022305/171699078-bda75ed8-9e28-48c4-90e8-26aa00a262bd.png)

Very big list of ip rule will need to be added, and if Azure changes it we have risk of updating it on time\
but leaving it open is even bigger risk\
![image](https://user-images.githubusercontent.com/50022305/171726347-c92baaf6-d8c9-4c2b-8f90-1d9b5705b1bd.png)

When we add just the apimanagement still the access is restricted, as apimanagement servicetag only cover the management side IP's.
![image](https://user-images.githubusercontent.com/50022305/171764770-09eee6a3-f1d3-4fdb-baca-f8f1b408c631.png)

![image](https://user-images.githubusercontent.com/50022305/171765317-1f17def9-e958-4f14-8164-2b6c6f7bc16c.png)

![image](https://user-images.githubusercontent.com/50022305/171767711-afe1531b-68ec-44fb-a702-27d84ca6b63d.png)

Edited to include - 
![image](https://user-images.githubusercontent.com/50022305/171769482-6761b088-75a3-4a9d-9b9d-b37e2e4f2533.png)
![image](https://user-images.githubusercontent.com/50022305/171769512-e2a9f8b9-9519-4fde-b409-120617c5eefc.png)
![image](https://user-images.githubusercontent.com/50022305/171769586-ad9efa7d-df77-42c0-93f4-966a31f584f5.png)

## VNet integration for App Service.
![image](https://user-images.githubusercontent.com/50022305/171770768-608bd1c0-9477-4a81-9449-ac2ec27a12b2.png)

VNET integration is successfully done, and APIM remains accessible.

## VNET integration testing with DB
1. Created a new webapp and DB using article - \
https://docs.microsoft.com/en-us/azure/app-service/app-service-web-tutorial-dotnet-sqldatabase

1. Disabling access from Azure services stops connectivity from webapp to db.\
![image](https://user-images.githubusercontent.com/50022305/171930125-cb2cd8ec-1eae-4e7d-a015-587b88515e69.png)
![image](https://user-images.githubusercontent.com/50022305/171930171-2820b240-e580-4abf-a0c4-1696771e3fe3.png)

1. reenabling access and tested connectivity from kudu\
![image](https://user-images.githubusercontent.com/50022305/171934515-9bba992e-ea5d-4301-aa17-f2472e597f0f.png)

1. Completely disabling pubic access results in no connectivity from visual studio code as well.\
![image](https://user-images.githubusercontent.com/50022305/173430654-963f9636-4c30-4ae5-8c7f-019c3c48e79e.png)
![image](https://user-images.githubusercontent.com/50022305/173430724-d1608b6e-10b8-4fe6-8a5f-f6f6c6475da7.png)


## VNET integration for Webapp with Private Endpoint for DB

1. Private endpoint for DB\
the subnet used for VNet integration cannot be used, new pe subnet will be required.\
![image](https://user-images.githubusercontent.com/50022305/171931777-36043e1f-e305-4c22-baf5-0c49c098b5cb.png)

1. created new pe in new subnet \
![image](https://user-images.githubusercontent.com/50022305/171943588-b3e8a647-007b-496a-952c-c49439224540.png)
![image](https://user-images.githubusercontent.com/50022305/171943664-501c9ad0-6330-41c8-b140-0c77c6124688.png)
![image](https://user-images.githubusercontent.com/50022305/171943700-3805939c-71df-4aa3-83fc-ea18ad296047.png)

1. Access from Azure resources is still enabled, and webapp to db connectivity is working.
when checking from webapp console, the private endpoint shows reachable, but it looks like it is actually contacting over public interface.\
![image](https://user-images.githubusercontent.com/50022305/171948492-99ef5db3-a138-4f74-82b9-aedd4f6502aa.png)

1. Lets test that by disabling public access. \
![image](https://user-images.githubusercontent.com/50022305/171948642-03f13214-3716-48c2-820c-76d3d9f81611.png)
This breaks the connection in webapp to DB \
![image](https://user-images.githubusercontent.com/50022305/172212873-7482f3d8-fd7f-4dbd-ae68-e64cbf3d6bba.png)

1. Another Tool to test dns resolution in webapp, nameresolver.exe\
![image](https://user-images.githubusercontent.com/50022305/172213007-d3c14203-f700-40ee-a0b5-d5394d34138f.png)

1. Peered DB and App vnets\
![image](https://user-images.githubusercontent.com/50022305/172213223-eaaee781-052d-4b8f-8401-ec93a948cb61.png)

1. DB public access is disabled, private endpoint is created, and the app and db vnet are also peered. still name resolution shows public ip.\
Now link the app vnet also to private dns zone.\
![image](https://user-images.githubusercontent.com/50022305/172213949-73d7a7bd-2558-452d-a4d2-ee3395b56aea.png)
This breaks the name resolution to public as well.\
![image](https://user-images.githubusercontent.com/50022305/172213516-ef5c8469-2cfc-4ab5-9284-1a56ee5159e5.png)
error message also changed. \
![image](https://user-images.githubusercontent.com/50022305/172213881-2aed12fa-f0f3-47d2-b580-6c6dd318f26f.png)

1. For dns resolution to work we need an entry created in private dns zone. (This should have happened automatically, however here we had to create it manually)\
![image](https://user-images.githubusercontent.com/50022305/172214922-16c27311-652a-4fb6-b62d-87548a9c0a0a.png)
![image](https://user-images.githubusercontent.com/50022305/172215040-d829d0e2-b2f9-4ce0-be5b-5913646c1260.png)
Now Name resolution and app works.\
![image](https://user-images.githubusercontent.com/50022305/172215166-269d4ec8-956a-41a5-b238-f2d23e05eaab.png)
![image](https://user-images.githubusercontent.com/50022305/172215285-6fc857f0-f09b-4658-bc82-46661f63ffd6.png)

1. Deleted Peering between app-vnet and db-vnet, this broke the tcpping. \
![image](https://user-images.githubusercontent.com/50022305/172232798-f66b6e47-2606-45c7-af0b-0848110721ec.png)
reenabled peering, and removed private dns entry, tcp ping still works on IP. so good to check for troubleshooting.

1. SET command \
![image](https://user-images.githubusercontent.com/50022305/172238305-f2679309-b7e8-4b41-a8ce-1c67db771eb5.png)

1. Find IP assigned to Web app, use WEBSITE_PRIVATE_IP vairable \
The private IP assigned to an instance is exposed via the environment variable, WEBSITE_PRIVATE_IP. \
![image](https://user-images.githubusercontent.com/50022305/172641114-be5f1315-f6f7-4e59-8d60-847a978a9569.png)





## Private Endpoint Name Resolution
1. 1. Create a VM in a subnet, and access DB over Private endpoint and see what ip resolves in DNS. Kind of done with webapp, as was able to check nslookup.
1. 1. check this article - https://docs.microsoft.com/en-ca/azure/app-service/network-secure-outbound-traffic-azure-firewall

## KeyVault Integration
1. KeyVault integration testing for Webapp.

1. Create a Keyvault
1. Enable managed identity for Webapp
First case with system assigned managed Identity.\
![image](https://user-images.githubusercontent.com/50022305/172451028-c1570483-1874-4fdf-88a9-654a8c4528d7.png)
![image](https://user-images.githubusercontent.com/50022305/172451725-7bae16c9-54b2-422d-8264-e34569fde825.png)

1. Add Policy in keyvault \
Look with webapp name\
![image](https://user-images.githubusercontent.com/50022305/172452387-86d4d417-4dd1-4638-b92e-dd5b6c076878.png)
or with Object ID\
![image](https://user-images.githubusercontent.com/50022305/172452628-dca50fd7-1aff-48f6-a6c1-ff304348e2c3.png)
![image](https://user-images.githubusercontent.com/50022305/172452790-1c609287-3169-467d-ab1b-a6d7dc98b41e.png)
![image](https://user-images.githubusercontent.com/50022305/172453147-dfd55d10-dc4e-487f-99ba-63e920ec155a.png)

1. Create connection string as a "secret"\
in value field, paste the connection string from webapp configuration. \
![image](https://user-images.githubusercontent.com/50022305/172453673-2c5c73e0-2578-4732-82cd-bfe74dd67a08.png)

1. Edit Web app to use the secret.
syntax - @Microsoft.KeyVault(SecretUri=https://abcdef.vault.azure.net/secrets/kvdbsecret) or https://abcdef.vault.azure.net/secrets/kvdbsecret/<version>

![image](https://user-images.githubusercontent.com/50022305/172460452-b2bc789f-4595-4336-a8f5-4c60c0ed70e3.png)

1. Edit Keyvault now to use Private Endpoint.
![image](https://user-images.githubusercontent.com/50022305/172470916-d2aac789-245b-4a6e-940d-d1931a7cf07d.png)

![image](https://user-images.githubusercontent.com/50022305/172473380-82b57f0e-02d3-4dcc-9075-0dcca53fccbf.png)

1. Validate Keyvault request and IP
Validate that requests to key vault use private link

https://docs.microsoft.com/en-us/azure/key-vault/general/private-link-diagnostics#query-the-healthstatus-endpoint-of-the-key-vault

## Securing Webapp Outbound Traffic
1. Connect VNET Integration Subnet, and Database PE Subnet to vHUB, with Secured FW.
for VNET Integration, once the Secured Firewall Policy for Internet is enabled, Webapp communication to Internet failed. \
![image](https://user-images.githubusercontent.com/50022305/172751766-5bf86cb7-7de0-4de5-90ef-e4c3170bf781.png)

1. Created an application FW rule to allow communication to google.com, After which Curl was successful\
![image](https://user-images.githubusercontent.com/50022305/172751807-b1c740e8-2dd9-4283-868e-e8527b8f669d.png)
![image](https://user-images.githubusercontent.com/50022305/172751852-56c1aa99-07ef-40e6-8da4-8a90cfd11168.png)

1. Also the curl to myip starts showing the FW ip \
![image](https://user-images.githubusercontent.com/50022305/172752287-56563b70-a495-4ee5-ae36-18d80c87933b.png)
![image](https://user-images.githubusercontent.com/50022305/172752332-18a2238f-584d-49a4-a7d4-8f052605fbf8.png)

1. A Custom Route table can still be created and attached to the vnet integration subnet and route the traffic out to internet. \
![image](https://user-images.githubusercontent.com/50022305/172754556-28ee22e5-622f-419e-b12f-3d9bfeaeff94.png)
![image](https://user-images.githubusercontent.com/50022305/172754613-91a13d9b-eef0-4d83-8555-af48b15949c7.png)
as the route is for 0.0.0.0/0 the traffic to DB is still going over private endpoint and vhub.

1. Added FW policy for intneral traffic and with firewall rules in Az FW policy traffic from webapp to db routing through FW, and with custom route table traffic to internet can be routed out directly. (preferred to route over FW, but for some public services could be challenge so need to review this.)

## Securing Azure SQL Outbound Traffic, DR Replication and recovery
### Testing geo-replication and effect of DB firewall

1. Create replica for the DB same region

![image](https://user-images.githubusercontent.com/50022305/173412152-2c120d0b-4b30-4cb3-97fe-7ee2609f4c63.png)

To create the replica a server is required in the paired Region.\
Create a SQL Server to host replica DB

![image](https://user-images.githubusercontent.com/50022305/173412473-60dbddae-0c05-4657-adc6-0729638036cf.png)

Note it allows to create the replica in same region. Later we see in failover group it does not allow that.

![image](https://user-images.githubusercontent.com/50022305/173412566-80076e6b-6997-47c8-96bd-238e00a29abc.png)

Replica is created and Tables are replicated

1. Re-created now in different region\
created new db server in Dr region, and enabled replica\
We selected allow azure services to be "No", and then we enabled the replica\
Went back and checked the allow azuer services and it is still unchecked, However replica is synced and readable\
![image](https://user-images.githubusercontent.com/50022305/173442862-b99284a8-8b1d-4a51-98b4-999c91e1d863.png)
Creating a client VM, Created a PE for DR DB, Accessed DB from management studio of VM, and verified that the primary DB is replicating to DR DB. Confirmed Updates in Primary are reaching secondary with this network setting.\
![image](https://user-images.githubusercontent.com/50022305/173449420-e2fe8c5d-a5c4-4b17-a076-755040013e54.png)
https://user-images.githubusercontent.com/50022305/173449420-e2fe8c5d-a5c4-4b17-a076-755040013e54.png

1. Disabled Public Access, and checking if updates are replicating.
![image](https://user-images.githubusercontent.com/50022305/173450924-d363f12d-64ae-4298-bf77-3ff5765bd51f.png)
The updates replicated successfully.
![image](https://user-images.githubusercontent.com/50022305/173451316-04481e99-5b9e-4647-8fad-ad30a632db39.png)

1. Enabled Outbound restriction at DR DB Server. Still the replication is working that is expected.\
![image](https://user-images.githubusercontent.com/50022305/173476366-f0d8cd91-2d71-465e-a6af-593503c58d2f.png)

1. Enabled Outbound restriction on Primary DB Server, again the same result. so to conclude the geo-replication works in background and does not look a the fw rules or restrictions and server level.\

### Testing Failovers
1. Test failover with all restricted Fw settings.\
Primary DB - Public Access disabled, PE enabled and Outbound network restriction enabled.\
Secondary DB - same as above\
Both Secondary DB started Failover\
![image](https://user-images.githubusercontent.com/50022305/173482808-67fd5c27-5265-4b19-ac1c-b02962c1f4e6.png)

1. Failover successful. Now used management studio and created a manual entry in SQL, using Insert command. \

```
USE [DotNetAppSqlDb_db]
GO

INSERT INTO [dbo].[Todoes]
           ([Description]
           ,[CreatedDate])
     VALUES
           ('manual update', '2022-06-14 00:00:00.000')
GO
```
![image](https://user-images.githubusercontent.com/50022305/173485491-173cffdc-4d26-4563-928a-799d36e194b3.png)

1. Failover back to primary one, to verify if manual update is replicated.

![image](https://user-images.githubusercontent.com/50022305/173486023-63dcd74a-9702-4fc7-aa26-784f4306e1a5.png)












## Custom domain and Certificates

## Secure SCM
1. 1. Seucring the SCM site, using RBAC authorization. restricted access ??
1. 1. 1. https://github.com/projectkudu/kudu/wiki/Accessing-the-kudu-service

## outbound connectivity through Az FW for webapp, considerations issues etc.
https://docs.microsoft.com/en-ca/azure/app-service/network-secure-outbound-traffic-azure-firewall
https://docs.microsoft.com/en-us/azure/azure-sql/database/auto-failover-group-configure-sql-db?view=azuresql&tabs=azure-portal&pivots=azure-sql-single-db




