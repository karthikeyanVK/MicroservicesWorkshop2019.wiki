# Principle: Deploy Independently & Consumer First

## Separate the Orders API

* Right click on Petshop.API solution and select Add New Project and search for function in the Popup. Name it as PetShop.Orders.![image](https://a92ouw.bn.files.1drv.com/y4mDFni6p-KUjwtBmzXJWRR1E1Kz4WN8rz5xc3_UUUvUcydVDX3ZxERvXs3VSnpWKQRp4-N2iH3j6IjGAM3SrEWShhBVsH1rAQRlgvJxTYDSbpk4G_kIlL9xnQ8banAaoNzBzM9mragOtnulne4_Ctt564jFG3QdT-Y3mzsOs5OtT8jYCn9eVajBiLMoFEM6A9M_6rxUcodLOMWG5Ql3aCaBQ?width=942&height=657&cropmode=none)
* Make sure you select AzureFunction V2.Net core. ![image](https://bt2ouw.bn.files.1drv.com/y4muFdJz0yGlQJxZX8JeIjhPGkc8f-hMmGeAeny_WXh2e04l355fI9i28YvXJV_4PoHVVCd2KCYTv8jJ1ay2eSot4kYVIXq0b4lZ9Ae5m2PZ_kMUpkT9zDh8AVPTJRje9NpFzPHucYWXBLIsHMcr0ex7DV6tQIRlLn_SorJMT4BnGd79y7-sYj_6unVBF8xrtEekDFuyv_GOYdmai5mHH7HqQ?width=728&height=422&cropmode=none)
* Rename the Function1.cs to SaveOrders.cs.
* Copy the code in to SaveOrders.cs from the [Gist](https://gist.github.com/karthikeyanVK/cbbab4b6b1cd00d58a64dfa3b6e1e6bb).
* Add Reference to PetShop.Model and PetShop.Business.
* Build the PetShop.Orders.
* Update the local.setting.json with the json from the [Gist](https://gist.github.com/karthikeyanVK/1dd8145b2bc18e05050beac5f48a2bac) url.
* Set the PetShop.Orders as startup project then Run and Test the <span class="colour" style="color:rgb(80, 80, 80)">[http://localhost:7071/api/SaveOrders](http://localhost:7071/api/SaveOrders) </span>in postman and use the body content from the [gist](https://gist.github.com/karthikeyanVK/eede5565ad7af207ada9afd2ab077773). Also makes sure you select content type as JSON and HttpVerb as POST.![image](https://cn2ouw.bn.files.1drv.com/y4mZuIqiZx3xWWscFfj6xRRIOtPb577cjY2KFBV1r9gVRjUzU1KvrhOKeCXKX6eIA2eTbA8l6RcE-ZIKopO0iszfmMb8SFIBK3hckuQYllt_3TVi5bgDJ3pjdVGQ1L3AU4PRs83h6aDKpEg7tKBkUP8T2KZosTAVlovbVGDvObH8RmYC7dYGa-ZiQI20GDYDcIx5xYBxejCc9oo6R_WBtciaw?width=660&height=206&cropmode=none)
* Now add a docker file named as DockerFile in the PetShop.Orders project.
* Copy the content into the DockerFile from the [Gist](https://gist.github.com/karthikeyanVK/e8ce5681bf9b02ec9ccd582bab6e3483) url
* Now open the command prompt and navigate to the PetShop.API folder(eg:-E:\Handson\MicroservicesWorkshop2019\PetShop.API)
* Run the below command to build docker image for our azure function (DONT MISS the DOT). 

```
docker build -t petshoporders -f  "PetShop.Orders/DockerFile" .
```

* Now run the azure function using below command to check whether our orders app runs fine in docker environment.

```
docker run -t -p 8080:80 petshoporders
```

* Now test the same using Postman with the url - <span class="colour" style="color:rgb(80, 80, 80)">[http://localhost:8080/api/SaveOrders](http://localhost:8081/api/SaveOrders) and use the same body which is used before. Make sure you change the order id. </span>

<span class="colour" style="color:rgb(80, 80, 80)"></span>

- - -

## Separate the Products API

* Add New Project in Petshop.API Solution and search for function in the Popup. Name it as PetShop.Products. ![image](https://a92ouw.bn.files.1drv.com/y4mDFni6p-KUjwtBmzXJWRR1E1Kz4WN8rz5xc3_UUUvUcydVDX3ZxERvXs3VSnpWKQRp4-N2iH3j6IjGAM3SrEWShhBVsH1rAQRlgvJxTYDSbpk4G_kIlL9xnQ8banAaoNzBzM9mragOtnulne4_Ctt564jFG3QdT-Y3mzsOs5OtT8jYCn9eVajBiLMoFEM6A9M_6rxUcodLOMWG5Ql3aCaBQ?width=942&height=657&cropmode=none)
* Make sure you select AzureFunction V2.Net core.
![image](https://bt2ouw.bn.files.1drv.com/y4muFdJz0yGlQJxZX8JeIjhPGkc8f-hMmGeAeny_WXh2e04l355fI9i28YvXJV_4PoHVVCd2KCYTv8jJ1ay2eSot4kYVIXq0b4lZ9Ae5m2PZ_kMUpkT9zDh8AVPTJRje9NpFzPHucYWXBLIsHMcr0ex7DV6tQIRlLn_SorJMT4BnGd79y7-sYj_6unVBF8xrtEekDFuyv_GOYdmai5mHH7HqQ?width=728&height=422&cropmode=none)
* Rename the Function1.cs to SaveProduct.cs.
* Add Reference to PetShop.Model and PetShop.Business.
* Copy the code in to Azure function created from the [Gist](https://gist.github.com/karthikeyanVK/ace2183652d2d31ad0925548ec0cf37f)
* Add One more azure function by clicking on the project and name it as GetProduct.cs and select the type as HTTPTrigger. Make sure you select AzureFunction V2.Net core. ![image](https://bt2ouw.bn.files.1drv.com/y4muFdJz0yGlQJxZX8JeIjhPGkc8f-hMmGeAeny_WXh2e04l355fI9i28YvXJV_4PoHVVCd2KCYTv8jJ1ay2eSot4kYVIXq0b4lZ9Ae5m2PZ_kMUpkT9zDh8AVPTJRje9NpFzPHucYWXBLIsHMcr0ex7DV6tQIRlLn_SorJMT4BnGd79y7-sYj_6unVBF8xrtEekDFuyv_GOYdmai5mHH7HqQ?width=728&height=422&cropmode=none)
* Copy the code in to Azure function GetProducts.cs from the [Gist](https://gist.github.com/karthikeyanVK/6ebe827b73b7b4a444e70a65dc1433e2)
* Right click on Petshop.Orders and Add New Azure Function and name it as SaveProduct.cs. Select HTTPTrigger as type on next popup.
* Run PetShop.Product project.
* Test GetProducts function using postman. Choose get method in postman. URL: [http://localhost:7071/api/GetProducts](http://localhost:8085/api/GetProducts)![image](https://b92ouw.bn.files.1drv.com/y4mgWj58egAkRh5lI7J5_bIbVYmE6yXrCcoPXI-_4cuz4tyIUXFId_ddVuU5bMKr8b1KOfZM8PXlsmLamayG0QmCArH8OkHgLC2f3u-bsJMNoA3I9ZWtaz8E6aM2RYfTwWHEb1IGQxDvfEi7qMGsdZI2iBhyT3uIGOEwnzyOX6EBsaid-3BPfLfIVYfAw5kj6svwpZUcyCp7_JGvtFzOdbp0Q?width=1507&height=737&cropmode=none)
* Test SaveProduct function using postman. Choose POST method in postman. Use the body details from the [Gist](https://gist.github.com/karthikeyanVK/5833fbf6e6f1a334c5ab2a2a579aabce) URL: [http://localhost:7071/api/SaveProduct](http://localhost:8085/api/GetProduct)
* ![image](https://ct2ouw.bn.files.1drv.com/y4mpKlLL0dAc2mUYhIgJF7e-_tuc70yr6rcmmJf7T13ZjsB2tDM5jW-IttvYC0XdqQPF5pythX-v_sH2kxcwwFxOKbU29fs4bO-j9rjVymKe9arLH9SAAZfffYhFeGQ4quCaRwHDLmBcEicgImkDrKEmn0BhMjvLAOxCPNV8McN74tbVJlAZrvqrRvBDF7qZ_paGVNd1CBONSdHum2DhrE-FQ?width=1111&height=664&cropmode=none)
* Now add a docker file named as DockerFile in the PetShop.Product project.
* Copy the content into the DockerFile from the [Gist](https://gist.github.com/karthikeyanVK/e8f38a80b502b41e525e1619a4acef3a) url.
* Now open the command prompt and navigate to the PetShop.API folder(eg:-E:\Handson\MicroservicesWorkshop2019\PetShop.API)
* Run the below command to build docker image for our azure function.

```
docker build -t petshopproducts -f  "PetShop.Products/DockerFile" .
```
<br>
* Now run the azure function using below command to check whether our orders app runs fine in docker environment.

```
docker run -t -p 8085:80 petshopproducts
```

* Now test the same using Postman with the url -[ http://localhost:8085/api/SaveProduct](http://localhost:8085/api/SaveProduct) <span class="colour" style="color:rgb(80, 80, 80)">& </span>[http://localhost:8085/api/GetProducts](http://localhost:8085/api/SaveProduct) and use the same body which is used before.
* Open Powershell
* Check docker login authenticates successfully by running the command

```
`docker login`
```

* Open powershell and run the below command to prepare the orders and product images.

```
docker tag petshoporders <your-docker-registry-name>/petshoporders 
docker tag petshopproducts <your-docker-registry-name>/petshopproducts
```

* Push the file to docker hub using the below command.

```
docker push karthik3030/petshoporders 
docker push karthik3030/petshopproducts
```
<br>
Next: [Deploying Azure functions to Azure KEDA](https://github.com/karthikeyanVK/MicroservicesWorkshop2019/wiki/Deploying-Azure-functions-to-Azure-KEDA)

# Deploying Azure functions to Azure KEDA