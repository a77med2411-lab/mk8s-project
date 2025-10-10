This project demonstrates a complete Kubernetes setup using Minikube with multiple namespaces, deployments, services, secrets, configmaps, and a network policy.
 ## Steps Performed

1. Started Minikube cluster with 2 nodes.
2. Created 3 namespaces:
   - FE
   - mongo-db
   - mongo-express
3. Deployed:
   - Nginx frontend (with emptyDir volume and NodePort service)
   - MongoDB (with PVC, Secret, ClusterIP service)
   - Mongo Express (with ConfigMap and NodePort service)
4. Applied network policy in mongo-db namespace to allow access only from mongo-express.
5. Used taints and tolerations to schedule MongoDB pod on a specific node.
