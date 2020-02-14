# Principle: Highly Observable

There are multiple ways to monitor the running containers.
<br>
* Login to portal, if not already.
* Navigate to the created Azure kubernetes service.
* Click on Monitor Containers. ![image](https://zn0n3w.bn.files.1drv.com/y4mJWoqLjTAofNiRuwYxyynXv1Lglkwb5nYwO4uYNVTTaaBq0ugv05zpioso4j_LojaQ0c3UNJpokzLlgK590WzY6AAreiLztsN7x0X8YxnE0gj4DWyzU7a6eVbt0UqDtqm_YfHPDrUIJKWkKwY-cYvWHv4EbcyRY8ujkbJ5Bi3CyMNxxN4xFbJVejDzkvHWzUU1pB-izC697faRaew1sgqeg?width=1623&height=582&cropmode=none)
* You can  see all the health details about containers
* Open powershell and then type the below command.

```
az aks browse --resource-group <resource group name> --name <Kubernetes name>
```

* Navigate to [http://127.0.0.1:8000](http://127.0.0.1:8000)
* You might see errors in the page. Then run the below command to provide access to dashboard view.
* Stop the command. Then run the below command to provide access to dashboard view.

```
kubectl create clusterrolebinding kubernetes-dashboard --clusterrole=cluster-admin --serviceaccount=kube-system:kubernetes-dashboard
```

* Now you will be able to see proper dashboard, play along the dashboard to view all the containers, pods available.
* The below images shows the error deployment. ![image](https://y90n3w.bn.files.1drv.com/y4moKRws6XCBf6WIgLC_T3SYvPQeYS6r3Zv0zECsxo6teeMVf7AApb9msANH8MsvG6Hm81CmF3kCw_4MVfraUagveUazVjNOyFok1W14aTpSdgG1Ir0u_X93vRSA_fFvN9jKRZ7YS1Pu-hls-Zi7EHHkrWJlRhlFTZZJ_lIAeMLgc8D2I5ZExYv5Ee6mir04osJJzqLq2YU21q-qR7-wHmyhg?width=3235&height=1011&cropmode=none)
* 
* Login to portal, if not already.
* Navigate to the created Azure kubernetes service.
* Click on Logs.
* Run the below command to see live metrics
```
kubectl create clusterrolebinding clusterUser --clusterrole=cluster-admin --serviceaccount=kube-system:kubernetes-dashboard
```
* Check out the log that was written by our Petshop orders and Products
.![image](https://bn0ita.bn.files.1drv.com/y4mpDI10-esGyHGDupOI4gamrGvwQutoyKpSkaqhqVX3Xni8dBnQoU4UnQyuJU2phZnDhnGcA7KGULegQfezdL51-bFNq0n4JWuXKD7lOVVQJ-eqtjsQHIkcpJsKQh5csbvlOw78GPaJl-AHnxlKWxDhcOyxCO_n6rFtJs1Ll5eIpiOmR86eA82jT_bK7nzI9RuZUQDxa-N0K3aFtPeCKMJng?width=660&height=292&cropmode=none)