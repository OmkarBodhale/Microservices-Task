
kubectl apply -f .\Microservices\user-service\user-deployment.yaml -f .\Microservices\user-service\user-service.yaml
<img width="1587" height="181" alt="image" src="https://github.com/user-attachments/assets/30acc06c-4a12-45d6-884b-b5aea618c674" />

kubectl apply -f .\Microservices\product-service\product-deployment.yaml -f .\Microservices\product-service\product-service.yaml
<img width="1576" height="155" alt="image" src="https://github.com/user-attachments/assets/57b7c56d-20ec-4ed3-ae42-3d2c81e10e06" />

kubectl apply -f .\Microservices\order-service\order-deployment.yaml -f .\Microservices\order-service\order-service.yaml
<img width="1581" height="115" alt="image" src="https://github.com/user-attachments/assets/5d9ce793-33b5-4bfa-a491-21ff1f338a72" />

kubectl apply -f .\Microservices\gateway-service\gateway-configmap.yaml -f .\Microservices\gateway-service\gateway-deployment.yaml -f .\Microservices\gateway-service\gateway-service.yaml
<img width="1557" height="140" alt="image" src="https://github.com/user-attachments/assets/0fe5a7bb-7791-4ad3-a111-9c0b751de09e" />

kubectl get deployments,pods,svc
<img width="1566" height="525" alt="image" src="https://github.com/user-attachments/assets/74ec681d-91f9-4b09-b66b-1284c79cd102" />
