# Generating & Uploading Logs
## We need to generate our important reports for future use and upload it to a storage drive to store it securely. 
## Step 1: Add following steps in your Azure Pipeline.
![image](https://user-images.githubusercontent.com/99440004/173716799-b0ae8ffc-0157-465f-9fba-7a07e429ce81.png)

### 

## Step 2: Generating Logs 
<img width="1919" height="536" alt="image" src="https://github.com/user-attachments/assets/a7e1bf5d-d336-45a0-b2eb-f36350dab9cc" />

### Following is the Inline Bash Script that you can use

```bash
# Creating Logs Of Tfsec
sudo docker run --rm \
  -v "$(pwd):/src" aquasec/tfsec /src \
  --tfvars-file /src/terraform.tfvars \
  > $(Build.DefinitionName)-tfsec-$(Build.BuildNumber)

# Creating Logs Of Cost Estimation
cat /src/infracost-base.json \
  > $(Build.DefinitionName)-cost-$(Build.BuildNumber).json

# Creating Logs Of Cost Difference
sudo docker run --rm \
  -e INFRACOST_API_KEY=$INFRACOST_API_KEY \
  -v "$(pwd):/src" \
  infracost/infracost diff \
  --path /src/plan.json \
  --compare-to /src/infracost-base.json \
  --show-skipped \
  > $(Build.DefinitionName)-cost-diff-$(Build.BuildNumber).json

```

### Here We are generating logs for Terraform Compliance, Cost Estimation & Cost difference. 
### You can also use the YAML commands for the same task
```
steps:
- bash: |
    # Creating Logs Of Tfsec
    sudo docker run --rm \
      -v "$(pwd):/src" aquasec/tfsec /src \
      --tfvars-file /src/terraform.tfvars \
      > $(Build.DefinitionName)-tfsec-$(Build.BuildNumber)

    # Creating Logs Of Cost Estimation
    cat /src/infracost-base.json \
      > $(Build.DefinitionName)-cost-$(Build.BuildNumber).json

    # Creating Logs Of Cost Difference
    sudo docker run --rm \
      -e INFRACOST_API_KEY=$INFRACOST_API_KEY \
      -v "$(pwd):/src" \
      infracost/infracost diff \
      --path /src/plan.json \
      --compare-to /src/infracost-base.json \
      --show-skipped \
      > $(Build.DefinitionName)-cost-diff-$(Build.BuildNumber).json
  displayName: 'Generate Security & Cost Logs'


``` 

## Step 3: Upload tfsec file
<img width="1919" height="536" alt="image" src="https://github.com/user-attachments/assets/dc17d2c8-105d-4780-949a-5f3415c1001e" />

### Following is the Inline Bash Script that you can use

```bash
az storage blob upload \
  --file $(Build.DefinitionName)-tfsec-$(Build.BuildNumber) \
  --name $(Build.DefinitionName)-tfsec-$(Build.BuildNumber) \
  --account-name lukky001 \
  --container-name new-cont

```

### Here we are uploading our compliance report to our storage account in our Azure Container Blob Storage
### To upload this report you'll need an Active Azure Subscription & Azure Container Blob Storage
### You can also use the YAML commands for the same task
```
steps:

steps:
- bash: |
    az storage blob upload \
      --file $(Build.DefinitionName)-tfsec-$(Build.BuildNumber) \
      --name $(Build.DefinitionName)-tfsec-$(Build.BuildNumber) \
      --account-name lukky001 \
      --container-name new-cont
  displayName: 'Upload Tfsec Log to Azure Storage'

``` 

## Step 4: Upload cost file
<img width="1919" height="536" alt="image" src="https://github.com/user-attachments/assets/9234a56c-a563-48da-ad00-cdc350a80d4f" />

### Following is the Inline Bash Script that you can use

```bash
az storage blob upload \
  --file $(Build.DefinitionName)-cost-$(Build.BuildNumber).json \
  --name $(Build.DefinitionName)-cost-$(Build.BuildNumber).json \
  --account-name lukky001 \
  --container-name new-cont

```


### Here we are uploading our cost estimation report in HTML format to our storage account in our Azure Container Blob Storage
### To upload this report you'll need an Active Azure Subscription & Azure Container Blob Storage 
### You can also use the YAML commands for the same task
```
steps:
- bash: |
    az storage blob upload \
      --file $(Build.DefinitionName)-cost-$(Build.BuildNumber).json \
      --name $(Build.DefinitionName)-cost-$(Build.BuildNumber).json \
      --account-name lukky001 \
      --container-name new-cont
  displayName: 'Upload Cost Log to Azure Storage'

``` 

## Step 5: Upload cost diff file
<img width="1919" height="536" alt="image" src="https://github.com/user-attachments/assets/cb20263f-3f00-444e-80ed-34d40343ffe7" />

### Following is the Inline Bash Script that you can use

```bash
az storage blob upload \
  --file $(Build.DefinitionName)-cost-diff-$(Build.BuildNumber).json \
  --name $(Build.DefinitionName)-cost-diff-$(Build.BuildNumber).json \
  --account-name lukky001 \
  --container-name new-cont

```

### Here we are uploading our cost comparison between present state & desired state report to our storage account in our Azure Container Blob Storage
### To upload this report you'll need an Active Azure Subscription & Azure Container Blob Storage 
### You can also use the YAML commands for the same task

```
- task: AzureCLI@2
  inputs:
    azureSubscription: 'your-azure-service-connection'
    scriptType: 'bash'
    scriptLocation: 'inlineScript'
    inlineScript: |
      az storage blob upload \
        --file $(Build.DefinitionName)-cost-diff-$(Build.BuildNumber).json \
        --name $(Build.DefinitionName)-cost-diff-$(Build.BuildNumber).json \
        --account-name lukky001 \
        --container-name new-cont


``` 
## Generated Report in our Blob Container
<img width="1919" height="536" alt="image" src="https://github.com/user-attachments/assets/8d50051e-fc7e-404d-854e-133562d2104a" />
