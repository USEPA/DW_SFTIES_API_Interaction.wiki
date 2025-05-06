> [!NOTE]
> Pre-requisite: Need valid CDX Test account provisioned for access to program service

> [DW-SFTIES Swagger](https://dwsfties-uat.epa.gov/swagger)

## How to get Access Token
1.	Login into your **DW-SFTIES** account


2.	Click on your name/organization section at the top right hand corner


3.	Click on **My Profile**
 
![Profile](https://github.com/user-attachments/assets/37eaee5e-dd31-4d97-8969-33d806330830)

4.	Click on **API TOKENS**


5.	Click on **Copy Access Token** button 
    * This will copy the access token in your clipboard


***

## How to Interact with the PostgRest API Swagger
1.	Make sure that you have copied your Access Token as outlined in [How to get Access Token](#how-to-get-access-token) section 
2.	Navigate to [PostgREST API](https://dwsfties-uat.epa.gov/swagger/postgrest?operationsSorter=alpha) page  
3.	Click on Authorize 
![Authorize](https://github.com/user-attachments/assets/667f9dc4-0032-4309-b3c3-61fed9ee9611)
 
4.	In the JWT (apiKey) section enter “Bearer<space><Access_Token>” and click Authorize
    * E.g., Bearer NoticeSpaceBeforeAccessToken
![JWT section](https://github.com/user-attachments/assets/562f6daa-9a48-41d1-99e7-2df7ca8ab028)

 
5.	In the Accept-Profile (apiKey) enter your primacy agency in the format “dwp_<agencyName” and click Authorize. Click on close
    * If your primacy agency is x1, then dwp_x1(all lower case)
    * If your primacy agency is Oregon OR, then dwp_or
![Accept profile section](https://github.com/user-attachments/assets/e355444c-7ff0-4e22-a73a-fb5989143148)

 

6.	After you authorize with JWT (apiKey) and Accept-Profile (apiKey) then close the Available Authorizations dialog box
![Close Available authorization pop up](https://github.com/user-attachments/assets/57e23f68-f735-48dd-9ea8-8cea5ca479a4)

 

7.	Click on ref_ws_status endpoint --> Click on GET /ref_ws_status
![Endpoint](https://github.com/user-attachments/assets/b19c2a94-cf03-478c-af84-4ba3b6b81ce3)

 
8.	Click on Try it out

![Try it out](https://github.com/user-attachments/assets/7531e78d-dea6-4936-ac2c-f344c649c53a)

  

9.	Scroll until you see the Execute button. Click on the Execute button
![Execute](https://github.com/user-attachments/assets/692b5008-b591-4645-a38f-f923189482d2)

 

10.	Upon execution, you should see a response with a 200 Code and Details with the following
![Result of get request](https://github.com/user-attachments/assets/afa9cb80-7c3e-45cf-b51c-1e6c7c7cca80)
![Result of get request](https://github.com/user-attachments/assets/0f152490-5011-4739-98a5-3495dce456f5)


*** 

## How to Interact with the Microservices API Swagger
1.	Make sure that you have copied your access token as mentioned above in [How to get Access Token](#how-to-get-access-token) section


2.	Select any of the microservices api, For example: [LegalEntity API](https://dwsfties-uat.epa.gov/swagger/legalentity?operationsSorter=alpha)


3.	Click on **Authorize**
![Authorize](https://github.com/user-attachments/assets/22f034e5-2554-495a-9e07-67379823ba93)

 
4.	Paste your AccessToken in the bearerAuth value and click on **Authorize** and close the dialog box

![Authorize](https://github.com/user-attachments/assets/928eb1a2-31ed-41db-ad44-4e7a32b67c13)

 
5.	Click on the very first GET /legalentity/address --> In the expanded section click on **Try it Out** at the top right hand corner
![Legal Entity](https://github.com/user-attachments/assets/d72618af-f618-437b-8b96-6b8181ef4644)

 
6.	Scroll down and click on **Execute**


7.	After execution, you should see the response as below
![Get Request result](https://github.com/user-attachments/assets/a21902a7-a7bd-4341-84a0-863dd1f6f923)
![Get Request result](https://github.com/user-attachments/assets/00fb5581-ca4a-47f7-a70d-594cc7819065)




















































