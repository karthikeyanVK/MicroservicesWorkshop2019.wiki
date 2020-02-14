# Principle: Deploy Independently, Consumer First & Isolate Failure

## Setup Kubernetes

* Login to portal.
* Click on Create a  resource
![image](https://y92ouw.bn.files.1drv.com/y4myV5Vv9BcoHNsiwjcvO8c0pEoaGMqCAobW63hUBf6w5PYIfYqEyClXcvO5fNG2NeTsbVIhWTdAoWVcMnSZOovi9JEt0k2WDA-D25ydTdpLppesL2y74T9westAIt2jath4KsBNPoLvMdeuCdnK9aftj6TsK5Rki0rlDtUsVTjEs7yH8KLw1r7w8z5OLh2pbSUaTN1Sxa3em1LTzp71liuxA?width=256&height=182&cropmode=none)
* Find the kubernetes service and click on create.
* Make sure you select region to southeast asia and node size to standard B2S to save cost.
![image](https://bn0n3w.bn.files.1drv.com/y4mWztlmolmgLWk6kc36JGTiYOTkdNcYSztpfZpRf4QHvk3ThNCXE2OpXivPPW9LwGawcpRiMXA8mSDvUMLhrIEEDliHOU0Dd9Fz2JKHVFlifF6J-pnRkSud2RmrIbiWZYspADTdOjK5aBLQX49DRjsMYCeeu-ItTl-zcAuW0uWEy9xv9fWJ7EFgy2jpwKdMrdHzdAiYGCGdusp4sTj11IGqA?width=642&height=660&cropmode=none)
* Click next and enable virtual nodes to activate serverless in Azure KEDA.
![image](https://a90n3w.bn.files.1drv.com/y4mI56XpWxoD6PyjBjNhJEceiP2KEA_aAzsUyPi451NfYVDEA3w8oEihDN8P_0xV74FyfL3ivY9ZCM7xavUPJgzjd4Cd31meJfzhxQHnYjACwTsq_atS8wZ5ILfhcnKk_VNj0rT60DuwlW2i_Ww9TD4wZHTCf5tNqmVStMUm-Y-lOR3EKJHmlGY6quCGV9mmL4YfePdHPJM8PvCO_u8L0AgKw?width=660&height=356&cropmode=none)
* click and then move to the below page and enable HTTPRouting.
![image](https://bt0n3w.bn.files.1drv.com/y4m2sQb3tijBqzT1xNCQr8a3a510sqGy7FkIc2ZiAuYa21OgolO8KRNxmyf05O7-9ka-JSv-tcuciIaYdFmB8BIlqDYmAuC4xoBCrATEb0oPoWPkpZE3BDmYfhLGAXepK6ikhPmtbY3NE1ZzGxdIz4MnGFILG7eeMrQ1HEzXdep_ktesTA-F9E7e5GU0dCnP5GuYqRESiHZCo34XCFgYem6QQ?width=660&height=630&cropmode=none)
* Click and leave all the defaults and then click create, to create the kubernetes.
* It will take a while to spin up. Mean while open up powershell and navigate to orders project.eg:- E:\Handson\MicroservicesWorkshop2019\PetShop.API\PetShop.Order

# Connecting Kubernetes using KubeCtl

**Kubectl** is a command line interface for running commands against Kubernetes clusters.
<br>
* On the Powershell window. Execute the below command

```
 az login
```

* Enter the credentials on the azure login page that popup.
* It will list the subscription details, find the subscription id which you have deployed the kubernetes.
* Run the command to set the subscription.

```
az account set --subscription "your subscription id"
```

* Install AKS Cli using the below command.

```
az aks install-cli
```

* Connect to Kubernetes using the below command.

```
az aks get-credentials --resource-group <resource grp name> --name <AKS Name>
```

![image](https://bd0n3w.bn.files.1drv.com/y4mpSNYQIzfjlakELHCfiPdy-3P5hIWiiKt3O3lPASmlOPy-han738bmaZ7XARuKdfTY0aFYRxqUWu4Q6ZXJXtRCzRXJL2Wkd534jRuXUIduMrU7f5gwbpgF_3hky1wNd3ZyO7dVjyXfqbtGiviVWwP1a7SSD19p-Fv1aBZHzhL_f85qWOS5k_FhnEkHx1tDn98VA4-5jd4UO7D2PPp3h5Mzw?width=660&height=129&cropmode=none)

* Make sure you see the success message as below.
 ![image](https://cn0n3w.bn.files.1drv.com/y4m1I87ccEj4XlYaNhhI3jYe-05yc8Alcxl6vpB0pJe1kzbP298cUEIH2Otk-rqa_yKf7FoPck2ajlUdfG247S3ZS7bDFAmbAfWyyUhEmgP5lG8xaFNUjer98IVmUWjSvCzXsOPQVC8lFUuoW08tm_7WSTY1FzoK2a5CD84sMAXOE6XPk01cJ575lF_A_xdeEuolCl0LRi-2ikWck96Yyy5UA?width=847&height=53&cropmode=none)
* Install KEDA using the below command.

```
func kubernetes install --namespace keda
```
### Deploy Products to Keda

* Navigate to PetShop.Products project in powershell .eg:- E:\Handson\MicroservicesWorkshop2019\PetShop.API\PetShop.Products.
* Run the below command to create yaml file, which has configuration for the Products azure function to be deployed to KEDA. Make sure you replace \<your-docker-registry-name> with your docker account name

```
 func kubernetes deploy --name petshopproducts  --registry <your-docker-registry-name> --dry-run > deploy.yaml
```

* Run the below command to Deploy the petshopproducts to KEDA resources.

```
kubectl apply -f deploy.yaml
```
* In the powershell, enter command below to know the Ip of the deployed order and product services

```
kubectl get services -w
```
![image](images/keda/getproductip1.png)
* Copy the ip to ProductBaseUrl of localsettings.json of Petshop.Orders and replace http://localhost:7071/api/UpdateProductQuantity as Ip.copied.keda/api/UpdateProductQuantity.
---
### Deploy Orders to KEDA
* Navigate to PetShop.Orders project in powershell .eg:- E:\Handson\MicroservicesWorkshop2019\PetShop.API\PetShop.Orders.
* Run the below command to create yaml file, which has configuration for the Orders azure function to be deployed to KEDA. Make sure you replace \<your-docker-registry-name> with your docker account name

```
 func kubernetes deploy --name petshoporders --registry <your-docker-registry-name> --dry-run > deploy.yaml
```

* Deploy the petshoporders to KEDA resources.

```
kubectl apply -f deploy.yaml
```

<br>
* In the powershell, enter command below to know the Ip of the deployed order and product services

```
kubectl get services -w
```

* ![image](https://b90n3w.bn.files.1drv.com/y4mdE0KGdB70P8eXNT6_09P7_249snMtJQRDQeOOrVEChmRzvdXN8NHkKYo1HfO2RWzlfqIIiK5TNkuXcfIPwIDcBmtWWQJ0xUg_wxHTtNouP2EgtyGIYihawDFexjYWl4YR06UOScAg5AM1tFZku0O8YYVoc08Jq6rzTiQYr5so4k5TJKTi2aY2XoTW0oTmc3r_eRSjycA-fiJe1AuAnfqSA?width=660&height=73&cropmode=none)
* Test the same in POST man with the IP of orders and products.
* Open the visual studio code which has petshopui.
* Navigate to environment.ts eg:-  E:\Handson\Test\MicroservicesWorkshop2019\PetShopUI\src\environments\environment.ts and change url accordingly as below. ![image](https://ct0n3w.bn.files.1drv.com/y4mmhBD_9wE5jjbdnUs8sppXczXVvMEKFxJUf3cvfs-0CVopFHVF6eMvQH7ABK-tOrX5TyE78ripqQ7nCoPHLyUUfwKTOQFBGErFgXFE0z0ljidtt-mF0iI6oJ1Re9u3EvhyWwNArmz7XcVUeP53Cu6jTQcsYOg7YjlO0XOAdiDyFMJHRm3ceUeS22m9313ZdzX6D4-YmfLJ3twLNFQ8r2Mlg?width=660&height=244&cropmode=none)
* Test locally by adding a product and ordering a product.
* Next:
