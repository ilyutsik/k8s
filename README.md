## Deployment
```powershell
    minikube start 
    minikube dashboard 
    kubectl apply -f base/ 
    
    # Databases and Cache 
    kubectl apply -f infrastructure/db/auth-postgres/ 
    kubectl apply -f infrastructure/db/user-postgres/ 
    kubectl apply -f infrastructure/db/order-postgres/ 
    kubectl apply -f infrastructure/db/payment-mongo/ 
    kubectl apply -f infrastructure/cache/user-redis/  
    
    # Kafka 
    kubectl apply -f infrastructure/kafka/ 
    sleep 60  
    # Backend Services 
    kubectl apply -f service/auth-service/ 
    sleep 60 
    kubectl apply -f service/user-service/ 
    sleep 60 
    kubectl apply -f service/order-service/ 
    sleep 60 
    kubectl apply -f service/payment-service/ 
    sleep 60 
    kubectl apply -f service/api-gateway/ 
    kubectl apply -f ingress/ 
    sleep 60  
    
    # Expose API Gateway to localhost, run each command in a separate terminal 
    minikube tunnel 
    
    # Direct port forwarding. alternative without ingress 
    kubectl port-forward svc/api-gateway-service 8088:8088 -n microservices
    
```
if used ```minikube tunnel``` application is available at http://localhost/register

if used ```kubectl port-forward svc/api-gateway-service 8088:8088 -n microservices``` application is available at http://localhost:8088/register