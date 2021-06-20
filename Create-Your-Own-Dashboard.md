# Create your own dashboard

## Pre-requisites:

* AWS Account and credentials for an IAM user to create or use an existing bucket for dataset metadata json files and front-end webassets
* IAM user for github access to deploy associated AWS resources (list of resources forthcoming)

## 1. Create and deploy the datasets repo

### 1a. Create the repo

Navigate to https://github.com/NASA-IMPACT/dashboard-datasets-starter, click "Use this template" and give the repo a name.

### 1b. Create the bucket

Create a bucket:

```bash
# export AWS_PROFILE=
export BUCKET_NAME=$PROJECT-dashboard-datasets
aws s3api create-bucket --bucket $BUCKET_NAME --region us-east-1
```

### 1c. Add Github secrets for the Github workflow + actions

Add repository secrets for a github user:

* Find or create secruity credentials for a `github-deploy` user (for example, our github-deploy user credentials can be found here: https://console.aws.amazon.com/iam/home?region=us-east-1#/users/github-deploy?section=security_credentials)
  * ADD ME: what permissions are required?
* Add the following credentials to https://github.com/PROJECT_ORG/PROJECT_REPO/settings/secrets/actions/new

    * `AWS_REGION`
    * `AWS_ACCESS_KEY_ID`
    * `AWS_SECRET_ACCESS_KEY`

If you have the aws cli installed and the `github-deploy` user as part of your ~/.aws/credentials profiles, you can fetch these credentials from a profile using:

```bash
# AWS_ACCESS_KEY_ID
echo $(aws configure get aws_access_key_id --profile github-deploy) | pbcopy
# AWS_SECRET_ACCESS_KEY
echo $(aws configure get aws_secret_access_key --profile github-deploy) | pbcopy
```

### 1d. Configure the bucket

Replace whatever is in `config.yml` after `BUCKET` with `BUCKET_NAME`:

```bash
BUCKET: aimee-dashboard-datasets
```

## 2. Deploy the API

### 2a. Create your repo

Navigate to https://github.com/NASA-IMPACT/dashboard-api-starter, click "Use this template" and give the repo a name.

### 2b. Add Github secrets for the Github workflow + actions

    * `AWS_REGION`
    * `AWS_ACCOUNT_ID`
    * `AWS_ACCESS_KEY_ID`
    * `AWS_SECRET_ACCESS_KEY`

If you have the aws cli installed and the `github-deploy` user as part of your ~/.aws/credentials profiles, you can fetch these credentials from a profile using:

```bash
# AWS_ACCOUNT - make sure there isn't an extra line break when pasting into Github Secrets!!!
echo $(aws sts get-caller-identity --profile github-deploy | jq .Account -r) | pbcopy
# AWS_ACCESS_KEY_ID
echo $(aws configure get aws_access_key_id --profile github-deploy) | pbcopy
# AWS_SECRET_ACCESS_KEY
echo $(aws configure get aws_secret_access_key --profile github-deploy) | pbcopy
```

### 2c. Update deployment configuration

Navigate to https://github.com/PROJECT_ORG/PROJECT_REPO/edit/main/.github/workflows/deploy.yml

and update the values:

```yml
# Pick a name
PROJECT_NAME: 'template-project'
# Use the bucket used from your dashboard-datasets repo
DATA_BUCKET: 'bucket-does-not-exist'
# Use an existing dynamic tileserver endpoint
TITILER_SERVER_URL: ''
```

## 3. Deploy the dashboard!

### 3a. Create the repo

Navigate to https://github.com/NASA-IMPACT/earthdata-dashboard-starter, click "Use this template" and give the repo a name.

### 3b. Add Github secrets for the Github workflow + actions

* `AWS_REGION`
* `AWS_ACCOUNT_ID`
* `AWS_ACCESS_KEY_ID`
* `AWS_SECRET_ACCESS_KEY`
* `API_URL` - The API endpoint returned from Step 2 (dashboard-api-starter) PLUS `/v1`
* `STAGING_API_URL` - You can use the same value as `API_URL` but the staginb branch can be used to manage 2 environments (staging and production)

If you have the aws cli installed and the `github-deploy` user as part of your ~/.aws/credentials profiles, you can fetch these credentials from a profile using:

```bash
# AWS_ACCOUNT
echo $(aws sts get-caller-identity --profile github-deploy | jq .Account -r) | pbcopy
# AWS_ACCESS_KEY_ID
echo $(aws configure get aws_access_key_id --profile github-deploy) | pbcopy
# AWS_SECRET_ACCESS_KEY
echo $(aws configure get aws_secret_access_key --profile github-deploy) | pbcopy
```

Update the `PROJECT` in the `.github/workflows/deploy.yml`

Re-run the failed action and see the dashboard deployed!