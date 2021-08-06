## Deploying the dashboard API uses Elastic we ran out of Elastic IPs. 

```
PublicSubnet1/EIP (eispilotlambdamainvpcPublicSubnet1EIP7D7B8513) The maximum number of addresses has been reached. (Service: AmazonEC2; Status Code: 400; Error Code: AddressLimitExceeded;
```

Solution: You can request a service limit increase via [AWS Service Quotas Dashboard](https://console.aws.amazon.com/servicequotas/home/services/ec2/quotas/)

## Running out of disk space deploying titiler

Using AWS Cloud9 to deploy titiler lambda with CDK is generating a "run out of available disk space" error creating the docker image.
Solution: Unresolved