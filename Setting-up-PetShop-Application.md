For this hands-on we will be using the pet shop sample code that is available in GitHub.

https://github.com/karthikeyanVK/MicroservicesWorkshop2019.git

Make sure the following prerequisites are satisfied in your computer before starting this exercise.

* Visual Studio Code installed with Azure functions templates.
* Install Azure App Service, Docker extensions.
* Free/MSDN azure subscription for the hands-on exercise.
* Latest Version of Git Installed.

**Steps to be followed.**

* Create a folder eg:-D:\Handson. Open the folder in Command Prompt and type "git clone https://github.com/karthikeyanVK/MicroservicesWorkshop2019.git"
* Navigate to the clone folder(D:\Handson\MicroservicesWorkshop2019\PetShopUI)
* Run npm install -g @angular/cli and then
* Run npm install
* Open the PetshopUI folder in Visual Studio Code.
* Run ng serve in the command prompt and you make sure you see the below screen by navigating to the URL http://localhost:4200/

![](%5CImages%5Csetup%5Cngpage.png)

* Now open the folder api folder eg:- D:\Karthik\Meetup\Handson\Monotomicro\Petshop\PetShop.API
* Press F5 to run the solution(Include neccessary plugin if needed).

## Deploy Web API to Azure

* Create a database named Petshop and create a connection string as below.
"Server=tcp:entitytestsample.database.windows.net,1433;Initial Catalog=petshop2019;Persist Security Info=False;User ID=entitytestsample;Password=P3tshop123!;MultipleActiveResultSets=False;Encrypt=True;TrustServerCertificate=False;Connection Timeout=0;"
* Make Sure Azure extension is installed in Visual Studio Code.
* Sign into azure using visual studio code.
![](%5CImages%5Csetup%5Csignazure.png)
* Open the visual studio code which is pointing to D:\Karthik\Meetup\Handson\Monotomicro\Petshop\PetShop.API
* Press CTRL+P in the web API.
* Type ">deploy to web app"
![](%5CImages%5Csetup%5Cdeploywebapp.png)
* Select the subscription, create the web app and then deploy.
* You have successfully created an API app for our Petshop
* Login to portal
* Find the app you have created.
* Copy the URL and save it in the notepad
* Update your connection string with key as �DefaultConnection� and value as connection string from the database created.
![](%5CImages%5Csetup%5Cconnsetting.png)
* Create deployment package by running the command on (D:\Karthik\Meetup\Handson\Monotomicro\Petshop)
`dotnet publish -c Release -o ./publish`
* Right click on the publish folder and deploy to the app created.
![](%5CImages%5Csetup%5Cpublish.png)

## Deploy NG Web APP to Azure

* Open the PetshopUI folder in visual code, if not opened already.
* Navigate to environment.ts(use CTRL+P) and then copy the api url, you have pasted in the notepad in both orderServiceUrl and productServiceUrl.
* Run “ng build --prod”
* Right click on the dist folder and click Deploy to Web App.
* Select the subscription, create the web app and then deploy.
* You have successfully created an Web app for our Petshop
* Login to portal
* Find the app you have created.
* Copy the URL and save it in the notepad