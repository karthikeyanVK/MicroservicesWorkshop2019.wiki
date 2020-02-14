This hands-on we will be using the pet shop sample code that is available in GitHub.

https://github.com/karthikeyanVK/MicroservicesWorkshop2019.git

Make sure the following prerequisites are satisfied in your computer before starting this exercise.

* Visual Studio Code installed with Azure functions templates.
* Install Azure App Service, Docker extensions.
* Free/MSDN azure subscription for the hands-on exercise.
* Latest Version of Git Installed.

**Steps to be followed.**

* Create a folder eg:-D:\Handson. Open the folder in Command Prompt and type 
`git clone https://github.com/karthikeyanVK/MicroservicesWorkshop2019.git`
* Navigate to the clone folder(D:\Handson\MicroservicesWorkshop2019\PetShopUI)
* Run `npm install -g @angular/cli` and then
* Run `npm install`
* Run `ng serve` in the command prompt and you make sure you see the below screen by navigating to the URL http://localhost:4200/

![](https://b91dya.bn.files.1drv.com/y4mIkZ-V4yCyPmxdkj6FkMtzxtUFraiXq-BzYitlrJhf1r3EFZdETtvTU7Dm-492IVOJNnvEoQSLlP5ruwv-aSdclerG-6v8ePOZV_c1jflgdCNtyoKsgCATRU4IDiz1kVfO2l2E2A-phvXMEJq-7X-Rz0X3_ZWnk3lRsyObPfslE2yWTdKmL8mhwpWZHFiPLrSg48_pvB3eSnXacBEtkpVFA?width=660&height=527&cropmode=none)
* Open the PetshopUI folder in Visual Studio Code.

## Deploy Web API to Azure

* Open the PetShop.API Solution if not opened already. 
* Navigate to Petshopcontext.cs in Petshop.DB Access project and get the connection string to the connect database if you want it to.
* Right click on the “PetShop.API” and click Publish.
* Select Create New in the Popup.
* Give a unique name for the app and click create.
* You have successfully created an API app for our Petshop.
* Copy the url from the opened website and save it in a notepad.

## Deploy NG Web APP to Azure

* Open the PetshopUI folder in visual code, if not opened already.
* Navigate to environment.prod.ts(use CTRL+P) and then copy the api url, you have pasted in the notepad in both orderServiceUrl and productServiceUrl.
* Run “ng build --prod”
* Right click on the dist/PetShopUI folder and click Deploy to Web App.
![](Images/setup/ngdeploy1.jpg)
![](Images/setup/ngdeploy2.jpg)
![](Images/setup/ngdeploy3.jpg)
![](Images/setup/ngdeploy4.jpg)
* Make sure you select windows OS, otherwise it will not work
![](Images/setup/ngdeploy5.jpg)
![](Images/setup/ngdeploy6.jpg)
* Select the subscription, create the web app and then deploy.
* You have successfully created an Web app for our Petshop
* Login to portal
* Find the app you have created.
* Copy the URL and save it in the notepad
* Make sure you delete the hoststart.html by navigating to configuration of Web App as below.
![](https://lq2vna.bn.files.1drv.com/y4m5BDcpvs6kWhnZBEE26t6A2xjzohR89_k8mz3xkLMBH5GyUXUnQ2iMYx8QsCJ3apXxhkv_HWkgyBj5VCiWEuEjkzVky85xJHI34riyAqTm5RiMdtR-M8PzW-ZshdVw-v-EJnpLj7pLugKdzVJr83icAwjLMAz8uTmuexymkCAEKwppvKcEmmb_BXZlu7Jycz_Y3Ffz-rPvN5C6OQPpfvNZg?width=660&height=502&cropmode=none) 