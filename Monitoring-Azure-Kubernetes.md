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

*