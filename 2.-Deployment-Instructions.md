Docker deployment instructions:

1. Authenticate to AWS via Okta
```
okta-aws default ecr get-login-password --region us-east-2 | docker login --username AWS --password-stdin 005904641462.dkr.ecr.us-east-2.amazonaws.com
```

2. Build the image (after testing)
```
docker build -t governance-rules-playground .
```

3. Tag the image
```
docker tag governance-rules-playground:latest 005904641462.dkr.ecr.us-east-2.amazonaws.com/governance-rules-playground:latest
```

4. Push the image to ECR
```
docker push 005904641462.dkr.ecr.us-east-2.amazonaws.com/governance-rules-playground:latest
```

5. Authenticate to Kubernetes
```
okta-aws default eks --region us-east-2 update-kubeconfig --name se-kube-demo
```

6. Roll out the latest pods
```
kubectl -n governance-rules-playground-prod get pods

NAME                                           READY   STATUS    RESTARTS   AGE
governance-rules-playground-6dff48bc9d-scp6m   1/1     Running   0          20h

kubectl -n governance-rules-playground-prod delete pods governance-rules-playground-6dff48bc9d-scp6m
pod "governance-rules-playground-6dff48bc9d-scp6m" deleted
```

The new image rollout should start immediately and the service will be available with the new pod.