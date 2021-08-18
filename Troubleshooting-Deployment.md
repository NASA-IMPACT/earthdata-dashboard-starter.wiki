## Deploying the dashboard API uses Elastic we ran out of Elastic IPs. 


`PublicSubnet1/EIP (eispilotlambdamainvpcPublicSubnet1EIP7D7B8513) The maximum number of addresses has been reached. (Service: AmazonEC2; Status Code: 400; Error Code: AddressLimitExceeded;`


Solution: You can request a service limit increase via [AWS Service Quotas Dashboard](https://console.aws.amazon.com/servicequotas/home/services/ec2/quotas/)

## Running out of disk space deploying titiler

Using AWS Cloud9 to deploy titiler lambda with CDK is generating a "run out of available disk space" error creating the docker image.

Solution: Unresolved

## Deploying the Dashboard returns an Access Denied error

When the github actions workflow tries to create and make public the bucket used to store the dashboard assets, the workflow fails with the error `API: s3:PutBucketPolicy Access Denied`.

This may not be an error because of a certain IAM policy attached to the given user, it is coming from the fact that "Block Public Access Settings for this account" setting is turned "on".

Solution: Navigate to https://s3.console.aws.amazon.com/s3/settings and allow public access to buckets within the AWS account.