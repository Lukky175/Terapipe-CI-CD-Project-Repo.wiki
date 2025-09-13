# Terraform Security Compliance, Linting, Cost Estimation & Cost Difference 
## In order to further examine our Terraform code for better re-usability, security & cost estimation we'll add following checks into our Azure Pipeline.

## Step 1: Add Security Compliance, Linting, Cost Estimation & Cost Difference in your pipeline
![image](https://user-images.githubusercontent.com/99440004/173705335-bc06a2c7-a870-4923-9b66-b0dbd09763c3.png)


## Step 2: Terraform | TFSEC
<img width="1919" height="536" alt="image" src="https://github.com/user-attachments/assets/bff66cb0-395c-45d9-8303-a5a136c8d3f9" />

### Following is the Inline Bash Script That You Can Use

```bash
# sudo docker run --rm -v "$(pwd):/src" aquasec/tfsec /src --tfvars-file /src/terraform.tfvars
sudo docker run --rm -v "$(pwd):/src" aquasec/tfsec /src --tfvars-file /src/terraform.tfvars --soft-fail
```

### Here we are using `Tfsec` as a terraform compliance tool for our code. 
### Using this tool we can configure our custom checks for our code and can monitor their compliance.
### A Custom checks file will be stored in our code in following way:
![image](https://user-images.githubusercontent.com/99440004/173706000-5eacc4df-21e4-4f85-834a-19194b2169e2.png)
```
---
checks:
  - code: CUS001
    description: Custom check to ensure the Name tag is applied to Resources Group Module 
    impact:  By not having Name Tag we can't keep track of our Resources
    requiredTypes:
      - module
    requiredLabels:
      - resource_group
    severity: MEDIUM
    matchSpec:
     name: tag_map
     action: contains
     value: Name
    errorMessage: The required Name tag was missing

  - code: CUS002
    description: Custom check to ensure the Name tag is applied to Resources Group Module
    impact:  By not having Environment Tag we can't keep track of our Resources
    requiredTypes:
      - module
    requiredLabels:
      - resource_group
    severity: CRITICAL
    matchSpec:
      name: tag_map
      action: contains
      value: Environment
    errorMessage: The required Environment tag was missing

  - code: CUS003
    description: Custom check to ensure Resource Group is going to be created in Australia East region
    impact:  By not having our resource in Australia East we might get some latency
    requiredTypes:
      - module
    requiredLabels:
      - resource_group
    severity: MEDIUM
    matchSpec:
     name: resource_group_location
     action: equals
     value: "Australia East"
    errorMessage: The required "Australia East" location was missing

  - code: CUS004
    description: Custom check to ensure that suffix applied to All the Resource groups
    impact:  By not having suffix we can't keep track of our Resources
    requiredTypes:
      - module
    requiredLabels:
      - resource_group
    severity: MEDIUM
    matchSpec:
      name: resource_group_name
      action: endsWith
      value: Opstree-POC
    errorMessage: The required suffix "Opstree-POC" was missing

  - code: CUS005
    description: Custom check to ensure that suffix applied to All the Virtual Networks
    impact:  By not having suffix we can't keep track of our Virtual Networks
    requiredTypes:
      - module
    requiredLabels:
      - vnet
    severity: MEDIUM
    matchSpec:
      name: vnet_name
      action: endsWith
      value: Opstree-POC
    errorMessage:  The required suffix "Opstree-POC" was missing
```
![image](https://user-images.githubusercontent.com/99440004/173731068-32cf16b4-f4e1-413c-8d59-aeb3d6fe889b.png)

### You can also use the YAML commands for the same task
```
steps:
- bash: 'sudo docker run --rm -v "$(pwd):/src" aquasec/tfsec /src --tfvars-file /src/terraform.tfvars'
  displayName: 'Terraform : TFSEC'
  condition: succeededOrFailed()
``` 

## Step 3: Terraform | Linting
<img width="1919" height="536" alt="image" src="https://github.com/user-attachments/assets/20b2347b-de84-4d6e-94f0-43c6b0f346a0" />

### Following is the Inline Bash script that you can use
```bash
sudo docker run --rm -v "$(pwd)":/data -t ghcr.io/terraform-linters/tflint --chdir /data --disable-rule=terraform_unused_declarations
```

### Here we are using a docker image of `tflint` as a tool to lint out Terraform Code


### You can also use the YAML commands for the same task
```
steps:
- bash: |
    sudo docker run --rm -v "$(pwd)":/data -t ghcr.io/terraform-linters/tflint \
      --chdir /data --disable-rule=terraform_unused_declarations
  displayName: 'Run TFLint with Docker'

``` 

## Step 4: Terraform | Cost Estimation
<img width="1919" height="536" alt="Screenshot 2025-09-13 184754" src="https://github.com/user-attachments/assets/cb2b04a9-e965-4144-a83d-ad8e608ff755" />

### Following is the Inline Bash script that you can use

```bash
sudo docker run --rm \
  -e INFRACOST_API_KEY=$INFRACOST_API_KEY \
  -v "$(pwd):/src" \
  infracost/infracost breakdown \
  --path /src/plan.json \
  --format json \
  --out-file /src/infracost-base.json \
  --show-skipped
```

### Here we are using a docker image of `infracost` as a tool to calculate our estimated cost for our terraform code
### For this you need to generate an API key.
### To generate the API key you need to install infracost in your system using `curl -fsSL https://raw.githubusercontent.com/infracost/infracost/master/scripts/install.sh | sh` and then run `infracost register` command to register yourself using your Username & E-mail.

![API Key](https://github.com/user-attachments/assets/e87a551a-dbe5-40b2-9a88-59b922896b5f)


### It is a best practice to secure your API's and credentials in a variable while running our pipeline, so we will store our API key into pipeline variable.

<img width="1919" height="536" alt="image" src="https://github.com/user-attachments/assets/0d8ee795-d5b7-4f14-9d57-58d829dcd662" />

![image](https://user-images.githubusercontent.com/99440004/173731152-39d46f74-a9a6-4091-a661-00da302f5dcb.png)

### You can also use the YAML commands for the same task

```
steps:
- bash: |
   terraform show -json plan.out > plan.json
   
   sudo docker run --rm   -e INFRACOST_API_KEY=$(INFRACOST_API_KEY)   -v "$(pwd):/src" infracost/infracost breakdown --path  /src/plan.json --show-skipped 
   
  displayName: 'Terraform : Cost Estimation'
  condition: succeededOrFailed()

``` 

## Step 5: Terraform | Cost Difference
<img width="1919" height="536" alt="image" src="https://github.com/user-attachments/assets/c37ec3c6-3cbd-4c2a-9b12-dc019f7c2fe4" />

### Following is the Inline Bash script that you can use

```bash
sudo docker run --rm \
  -e INFRACOST_API_KEY=$INFRACOST_API_KEY \
  -v "$(pwd):/src" \
  infracost/infracost diff \
  --path /src/plan.json \
  --compare-to /src/infracost-base.json \
  --show-skipped

```


### Using same previous tool `infracost` to calculate the difference between our present state & desired state of our configuration
![image](https://user-images.githubusercontent.com/99440004/173731336-4bb17d81-0961-4a94-a301-0bb83f916a3c.png)
### You can also use the YAML commands for the same task

```
steps:
- bash: |
   terraform show -json plan.out > plan.json
   
   sudo docker run --rm   -e INFRACOST_API_KEY=$(INFRACOST_API_KEY)   -v "$(pwd):/src" infracost/infracost diff --path  /src/plan.json --show-skipped
   
  displayName: 'Terraform : Cost Difference'
  condition: succeededOrFailed()

``` 
