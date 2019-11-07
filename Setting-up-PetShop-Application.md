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

![](https://b91dya.bn.files.1drv.com/y4mIkZ-V4yCyPmxdkj6FkMtzxtUFraiXq-BzYitlrJhf1r3EFZdETtvTU7Dm-492IVOJNnvEoQSLlP5ruwv-aSdclerG-6v8ePOZV_c1jflgdCNtyoKsgCATRU4IDiz1kVfO2l2E2A-phvXMEJq-7X-Rz0X3_ZWnk3lRsyObPfslE2yWTdKmL8mhwpWZHFiPLrSg48_pvB3eSnXacBEtkpVFA?width=660&height=527&cropmode=none)

* Now open the folder api folder eg:- D:\Karthik\Meetup\Handson\Monotomicro\Petshop\PetShop.API
* Press F5 to run the solution(Include neccessary plugin if needed).

## Deploy Web API to Azure

* Create a database named Petshop and create a connection string as below.
"Server=tcp:entitytestsample.database.windows.net,1433;Initial Catalog=petshop2019;Persist Security Info=False;User ID=entitytestsample;Password=P3tshop123!;MultipleActiveResultSets=False;Encrypt=True;TrustServerCertificate=False;Connection Timeout=0;"
* Open the PetShop.API Solution if not opened already. Right click on the “PetShop.API” and click Publish.
* Sign into azure using visual studio code.
 ![](https://y91dya.bn.files.1drv.com/y4mjLQ2xLrXtp4g41iVaMEiEP0hz__ai1_19MnbKjvhq6qMAcmJ09pH_RSn0g41p131D8KJw-eE1rlCxKPvDTp6Vj1cwg0E0p6WCUP05dypAydbdBobcWY-JLFKxD8H9upIrxbxVdJUu7PQMdLmt498RpxPYUxpkFzReR_PS0Lc4j7WclMNdrNZ9qfBvM40BrJBBeLL05bwWjXm8cR-vz1l8Q?width=408&height=489&cropmode=none)
* Open the visual studio code which is pointing to D:\Karthik\Meetup\Handson\Monotomicro\Petshop\PetShop.API
* Select Create New in the Popup.
* Give a unique name for the app and click create.
* You have successfully created an API app for our Petshop
* Copy the url from the opened website and save it in a notepad. 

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