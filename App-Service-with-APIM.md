Create ASP.NET core app in Visual Studio following below link\
Link - https://carldesouza.com/create-an-asp-net-core-api-in-visual-studio-and-publish-to-azure/


![image](https://user-images.githubusercontent.com/50022305/167980612-0d6beaca-4b26-4be1-8a76-6685cd99c0a2.png)

![image](https://user-images.githubusercontent.com/50022305/167986392-37bb90a4-fc59-4829-a58d-616f5877c52d.png)

![image](https://user-images.githubusercontent.com/50022305/167987032-fc1c806a-be46-4bcc-b28a-8aa7bc71f04f.png)

Did not follow the section of adding properties kept it simple.
![image](https://user-images.githubusercontent.com/50022305/168404240-27ce9303-f6bc-4fe3-b733-1a78bc5cead1.png)

then published the app. result as below. 

![image](https://user-images.githubusercontent.com/50022305/168404264-f492f14c-c879-415f-8cb1-ae8113fb52f9.png)

ow to use APIM section, first swagger needed to be added, so followed second link for Swagger\
https://carldesouza.com/how-to-add-api-management-apim-to-an-azure-app-service/

swagger Link\
https://carldesouza.com/adding-swagger-openapi-to-an-asp-net-web-api/

during this it gave error during build.
"the type or namespace name could not be found are you missing an assembly reference"

it turned out we needed to add - using microsoft.openapi.models, which was not in blog.

![image](https://user-images.githubusercontent.com/50022305/168404378-923102b9-b209-41b9-87b1-a9efb2589023.png)

after that build and published and we can see this now. 

![image](https://user-images.githubusercontent.com/50022305/168404428-1a4eaff7-98e7-45fc-b73b-e6ab3936a178.png)

![image](https://user-images.githubusercontent.com/50022305/168404446-1d5363fc-d117-4495-a33d-5430a5ef575b.png)


Now continuing with APIM configuration.

 


