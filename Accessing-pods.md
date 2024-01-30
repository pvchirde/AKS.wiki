###  Accessing pods
You can access your pods using port forwarding you can use the below interactive command for the port-forwarding

`kubectl port-forwad nginx 8080:8080`


###  Accessing the logs of the pod

Logs are the backbone of any system, you can also check the logs of the pod for more information about the pod lifecycle.
to access the log you need to use the below command

`kubectl logs nginx` 
