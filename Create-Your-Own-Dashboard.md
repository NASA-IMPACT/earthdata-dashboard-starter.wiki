# Create your own dashboard

- [Create your own dashboard](#create-your-own-dashboard)
  - [Pre-requisites:](#pre-requisites)
  - Deploy the Dynamic Tiler API (aka titiler), see https://developmentseed.org/titiler/deployment/aws/lambda/ for instructions
  - [1. Deploy the Dashboard Datasets](#1-deploy-the-dashboard-datasets)
    - [1a. Create the repo](#1a-create-the-repo)
    - [1b. Add GitHub secrets for the GitHub workflow + actions](#1b-add-github-secrets-for-the-github-workflow--actions)
    - [1d. Configure the bucket parameter](#1d-configure-the-bucket-parameter)
  - [2. Deploy the Dashboard API](#2-deploy-the-dashboard-api)
    - [2a. Create your repo](#2a-create-your-repo)
    - [2b. Add Github secrets for the Github workflow + actions](#2b-add-github-secrets-for-the-github-workflow--actions)
    - [2c. Update deployment configuration](#2c-update-deployment-configuration)
  - [3. Deploy the Dashboard UI](#3-deploy-the-dashboard-ui)
    - [3a. Create the repo](#3a-create-the-repo)
    - [3b. Add Github secrets for the Github workflow + actions](#3b-add-github-secrets-for-the-github-workflow--actions)
  - [IAM Permissions](#iam-permissions)

## Pre-requisites:

* IAM User credentials to put the dataset metadata json files in S3, deploy the dashboard-api service as a Lambda API, and publish front-end web assets as an S3 website. The required permissions are specified [here](#iam-permissions).
* CDK

## 1. Deploy the Dashboard Datasets

### 1a. Create the repo

Navigate to [NASA-IMPACT/dashboard-datasets-starter](https://github.com/NASA-IMPACT/dashboard-datasets-starter), click "Use this template", and give the repo a name, e.g., `myproject-dashboard-datasets`.

### 1b. Add GitHub secrets for the GitHub workflow + actions

Add repository secrets for deploy:

* Find or create credentials for an IAM user (a good name is `myproject-dashboard-github-deploy`, but referred to as `github-deploy` in this document) with the appropriate  [IAM Permissions](#iam-permissions)
* Add the following entries to the GitHub repo under `Settings -> Secrets -> New repository Secret` (https://github.com/PROJECT_ORG/PROJECT_REPO/settings/secrets/actions/new):

* `AWS_REGION`
* `AWS_ACCESS_KEY_ID`
* `AWS_SECRET_ACCESS_KEY`

If you have the AWS CLI installed and the `github-deploy` user as part of your ~/.aws/credentials profiles, you can fetch these credentials from a profile using:

```bash
# AWS_ACCESS_KEY_ID
echo $(aws configure get aws_access_key_id --profile github-deploy) | pbcopy
# AWS_SECRET_ACCESS_KEY
echo $(aws configure get aws_secret_access_key --profile github-deploy) | pbcopy
```

### 1d. Configure the bucket parameter

Replace the value in `config.yml` for `BUCKET` with the same value used previously for `BUCKET_NAME`, e.g., :

```
BUCKET: myproject-dashboard-datasets
```

## 2. Deploy the Dashboard API

### 2a. Create your repo

Navigate to https://github.com/NASA-IMPACT/dashboard-api-starter, click "Use this template", and give the repo a name, e.g., `myproject-dashboard-api`.

### 2b. Bootstrap CDK

This performs the AWS Cloud Development Kit (CDK) bootstrap procedure, which is necessary to
deploy a CDK project. The argument to `--profile` should be the name of the profile to be used by the GitHub action to deploy.

```
export AWS_ACCOUNT_ID=$(aws sts get-caller-identity --profile github-deploy | jq .Account -r)
export AWS_REGION=$(aws configure get region)
cdk bootstrap aws://$AWS_ACCOUNT_ID/$AWS_REGION --all
```

### 2b. Add Github secrets for the Github workflow + actions

Add repository secrets for deploy:

* `AWS_REGION`
* `AWS_ACCOUNT_ID`
* `AWS_ACCESS_KEY_ID`
* `AWS_SECRET_ACCESS_KEY`

If you have the AWS CLI installed and the `github-deploy` user as part of your ~/.aws/credentials profiles, you can fetch the Account ID for `AWS_ACCOUNT_ID` from a profile using:

```bash
# AWS_ACCOUNT - make sure there isn't an extra line break when pasting into Github Secrets!!!
echo $(aws sts get-caller-identity --profile github-deploy | jq .Account -r) | pbcopy
```



### 2c. Update deployment configuration

Navigate to https://github.com/PROJECT_ORG/PROJECT_REPO/edit/main/.github/workflows/deploy.yml and update these 
parameters to values relevant to your deployment. 

```yml
# Pick a name, e.g., the PROJECT variable previously defined
PROJECT_NAME: 'myproject' 
# Use the bucket used from your dashboard-datasets repo, e.g., the BUCKET_NAME variable previously defined
DATA_BUCKET: 'myproject-dashboard-datasets'
# Use an existing vector tileserver endpoint, e.g., mbtileserver
VECTOR_TILESERVER_URL: ''
# Use an existing dynamic tileserver endpoint, e.g., titiler
TITILER_SERVER_URL: ''
```

This change will trigger a GitHub Action to deploy.  When deployment is complete, look under the
"Deploy the resources to AWS" step to find the URL of the deployed service.  Because the URL contains the AWS Region that specified by the AWS_REGION secret, it is replaced with `***` in the output, e.g. `myproject-dashboard-api-lambda-main.APIEndpoint = https://3pc117sqef.execute-api.***.amazonaws.com/`, so replace the `***` with the region (e.g., `us-east-1`) to get the complete URL (e.g., `https://3pc117sqef.execute-api.us-east-1.amazonaws.com/`).

## 3. Deploy the Dashboard UI

### 3a. Create the repo

Navigate to https://github.com/NASA-IMPACT/earthdata-dashboard-starter, click "Use this template" and give the repo a name.

### 3b. Add Github secrets for the Github workflow + actions

Add repository secrets for deploy:

* `AWS_REGION`
* `AWS_ACCOUNT_ID`
* `AWS_ACCESS_KEY_ID`
* `AWS_SECRET_ACCESS_KEY`
* `API_URL` - The API endpoint returned from Step 2 (dashboard-api) appended with `/v1`, e.g., `https://2cd8ra6nm3.execute-api.us-east-1.amazonaws.com/v1`
* `STAGING_API_URL` - You can use the same value as `API_URL`, but the staging branch can be used to manage two environments (staging and production)

Update the `PROJECT` in the `.github/workflows/deploy.yml`

Re-run the failed action, and the Dashboard UI should now deploy successfully!

To find the URL of the deployed dashboard, got the AWS Console, find the CloudFormation Stack in AWS, 
then find the S3 Bucket resource in that Stack that the website is deployed in, 
then under `Properties->Static Website Hosting` you'll see the deployed URL.

### WIP: Creating a CloudFront distribution

You will want to create a CloudFront distribution so that when the webpages are reloaded content can still be loaded from the S3 bucket (and not result in a 404 error).

1. Navigate to the AWS CloudFront console and click "Create distribution".
2. Select the "Origin Domain" to be the URL address for dashboard bucket, e.g. "my-bucket.s3.us-west-2.amazonaws.com"
3. (Optional) Select "Managed-CachingDisabled" from the cache policy drop down. This will help limit confusion during development of the dashboard. If caching is enabled, often changes don't appear immediately.
4. Click "Create distribution"
5. Once the distribution exists, you can select "Error pages" tab and "Create custom error response".
6. Select "404: Not Found" from the list of options under "HTTP error code"
7. Select "Customize error response" and "Response page path" should be set to "/index.html" and "HTTP Response code" should be "200: OK".

## IAM Permissions

Creating a policy with precise permissions for deployment is difficult, as many of the resources created
are dynamically named, and therefore can't be pre-defined in a policy. This policy is over-permissive, but
simple and functional.

Below, replace `ACCOUNT_ID` and `PROJECT_NAME`.

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "VisualEditor0",
            "Effect": "Allow",
            "Action": [
                "iam:CreateRole",
                "iam:AttachRolePolicy",
                "iam:PutRolePolicy",
                "iam:DetachRolePolicy",
                "iam:DeleteRole",
                "iam:GetRole",
                "s3:PutBucketPolicy",
                "apigateway:*",
                "lambda:*",
                "ec2:*",
                "cloudformation:*",
                "elasticache:*"
            ],
            "Resource": "arn:aws:iam::ACCOUNT_ID:role/PROJECT_NAME*"
        }
    ]
}
```
