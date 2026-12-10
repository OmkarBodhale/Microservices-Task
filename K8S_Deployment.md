## Step 1: Apply All Kubernetes Manifests
# user-service
```
kubectl apply -f .\Microservices\user-service\user-deployment.yaml -f .\Microservices\user-service\user-service.yaml
```
<img width="1587" height="181" alt="image" src="https://github.com/user-attachments/assets/30acc06c-4a12-45d6-884b-b5aea618c674" />

# product-service
```
kubectl apply -f .\Microservices\product-service\product-deployment.yaml -f .\Microservices\product-service\product-service.yaml
```
<img width="1576" height="155" alt="image" src="https://github.com/user-attachments/assets/57b7c56d-20ec-4ed3-ae42-3d2c81e10e06" />

# order-service
```
kubectl apply -f .\Microservices\order-service\order-deployment.yaml -f .\Microservices\order-service\order-service.yaml
```
<img width="1581" height="115" alt="image" src="https://github.com/user-attachments/assets/5d9ce793-33b5-4bfa-a491-21ff1f338a72" />

# gateway-service
```
kubectl apply -f .\Microservices\gateway-service\gateway-configmap.yaml -f .\Microservices\gateway-service\gateway-deployment.yaml -f .\Microservices\gateway-service\gateway-service.yaml
```
<img width="1557" height="140" alt="image" src="https://github.com/user-attachments/assets/0fe5a7bb-7791-4ad3-a111-9c0b751de09e" />

## Step 2: Verify Deployments, Pods, Services & Endpoints

# Deployments
```
kubectl get deployments
```
<img width="1567" height="166" alt="image" src="https://github.com/user-attachments/assets/8e6e338b-b77f-4e57-9938-06cc491edadb" />

# Pods
```
kubectl get pods
```
<img width="1565" height="157" alt="image" src="https://github.com/user-attachments/assets/16cf61aa-9b0e-4034-a2a5-08d60d967e7d" />

# Services
```
kubectl get svc
```
<img width="1557" height="175" alt="image" src="https://github.com/user-attachments/assets/3b2dcc68-9a05-44ee-bbda-d92a7a1a21ca" />

# Endpoints
```
kubectl get endpoints
```
<img width="1560" height="196" alt="image" src="https://github.com/user-attachments/assets/2af1cc2e-b3e0-4094-9d27-2eb5f3fa7fec" />

## Step 3: Verify Internal DNS & Environment Injection

```
kubectl exec deploy/gateway-service-deployment -- printenv | Select-String -Pattern "SERVICE_URL"
```
<img width="1566" height="171" alt="image" src="https://github.com/user-attachments/assets/ffdfb531-6b2e-4b9e-be79-99170964236b" />

## Step 4:Test endpoints in a separate terminal:
```
curl.exe -i http://localhost:3003/api/users
curl.exe -i http://localhost:3003/api/products
curl.exe -i http://localhost:3003/api/orders
```
<img width="1482" height="696" alt="image" src="https://github.com/user-attachments/assets/ab6170a2-9c0e-4dbe-8b5e-dcf6acf93a71" />

### Cleanup
To remove all deployed resources from the cluster:
```
kubectl delete -f .
```



