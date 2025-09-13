# Terraform Initializing, Validating & Planning
## Now in order to validate & fetch cost estimation we need to initialize & plan for our Terraform Code.
 
## Step 1: Add following tasks into your Azure Pipeline
![image](https://user-images.githubusercontent.com/99440004/173702983-f18c1b0e-0425-4bcd-9733-c0276b55359c.png)
 
## Step 2: Terraform | Init
<img width="1919" height="536" alt="image" src="https://github.com/user-attachments/assets/65b02060-4d2c-4743-a303-0fc4a688c04f" />

### Here under this section you need to authorize your Azure Subscription to configure for your Backend Service Arm or your Backend State File to maintain a stable configuration of your infrastructure. So keep a Blob Storage Container in your Azure Subscription handy.


<img width="1919" height="595" alt="image" src="https://github.com/user-attachments/assets/8b5c0999-1261-46d0-bdb8-bfc5a1ad9fc9" />

### Sub-Step 1:- Creating Azure Backend Service Connection -> Go to Project Settings Bottom Left

<img width="1919" height="536" alt="Screenshot 2025-09-13 160945" src="https://github.com/user-attachments/assets/9609af89-2abd-4b02-b9a3-adbd7e496b6a" />
Sub-Step 2:- Scroll Down and Click Service Connection
<img width="1919" height="536" alt="Screenshot 2025-09-13 161009" src="https://github.com/user-attachments/assets/baadb45e-f951-4c7a-bc2f-1e4289280397" />
Sub-Step 3:- Click New Service Connection
<img width="1919" height="536" alt="image" src="https://github.com/user-attachments/assets/c79b5ff1-0dad-47c4-abf4-8b9ae48a01c2" />
Sub-Step 4:- Select Azure Resource Manager & Click Next
<img width="1919" height="536" alt="image" src="https://github.com/user-attachments/assets/793872b8-512f-430e-a72c-1badbd6e03b1" />
Sub-Step 5:- Select The Following Configurations & Write Your Subscription ID & Subscription Name
<img width="1919" height="536" alt="image" src="https://github.com/user-attachments/assets/7a98cf25-96b0-4232-b94e-a04a78d8ec41" />
Sub-Step 6:- Now In New Tab - Go To Microsoft Azure & Create a New App Registration
<img width="1919" height="536" alt="image" src="https://github.com/user-attachments/assets/d30f1e12-f0d9-4c91-820f-0737bf562d7c" />
Sub-Step 7:- Write the name to app registration & Select Following Config
<img width="1917" height="536" alt="image" src="https://github.com/user-attachments/assets/98bd866d-365f-4917-823e-1024d09cf0cd" />
Sub-Step 8:- Open the App Registration that you Just Created. Copy the Application (client) ID & Directory (tenant) ID to Service Connection Tab.
<img width="1919" height="536" alt="image" src="https://github.com/user-attachments/assets/32f92cb4-cdb3-4b96-8f50-df96a137f4fb" />
Sub-Step 9:- Now, Go to Your Azure Portal & Open the Subscription -> Go to Access Control (IAM) -> Click Add role assignment
<img width="1919" height="586" alt="image" src="https://github.com/user-attachments/assets/d3a63546-d022-4e25-b747-591d8945082d" />
Sub-Step 10:- Go to Privileged administrator roles -> Select "Contributor" Role -> Click Next
<img width="1919" height="536" alt="image" src="https://github.com/user-attachments/assets/aca1de15-f692-49e7-87be-6010e719a4bf" />
Sub-Step 11:- Click "Select Members" -> Search For Your App Registration Name -> Click "Select" -> Click "Review + Assign"
<img width="1919" height="536" alt="image" src="https://github.com/user-attachments/assets/390372d1-9ff8-405d-8cf5-5deb8cdb1c98" />
Sub-Step 12:- Open Your App Registration & Create Client credentials, Paste the Required Key/Value to Client Secret & Verify
<img width="549" height="617" alt="image" src="https://github.com/user-attachments/assets/f7bc9be8-47c2-4031-98c0-66ea70f3d379" />
Sub-Step 13:- Now Name The Service Connection

### You can also use the YAML commands for the same task (You will still need to create a Service Connection & Give Permission)
```
steps:

- task: ms-devlabs.custom-terraform-tasks.custom-terraform-release-task.TerraformTaskV2@2

  displayName: 'Terraform : INIT'

  inputs:

    backendServiceArm: 'Opstree-PoCs (4c***************************f3c)'

    backendAzureRmResourceGroupName: 'ADOagent_rg'

    backendAzureRmStorageAccountName: terr**********report

    backendAzureRmContainerName: statefile

    backendAzureRmKey: terraform.tfstate

```

## Step 3: Terraform | Validate
<img width="1919" height="536" alt="image" src="https://github.com/user-attachments/assets/893c5f33-f23a-465b-bbbc-869e94fb50ee" />

### Use the `terraform validate` command to validate your terraform code

### You can also use the YAML commands for the same task
```
steps:

- task: ms-devlabs.custom-terraform-tasks.custom-terraform-release-task.TerraformTaskV2@2

  displayName: 'Terraform : VALIDATE'

  inputs:

    command: validate


```

## Step 4: Terraform | Plan
<img width="1919" height="536" alt="image" src="https://github.com/user-attachments/assets/bd7ed71b-894b-4211-9d12-4c2f5714765a" />

### Use the `terraform plan -lock=false -out=plan.out` command to plan your terraform code with a output file.
### Here again you need to provide your Azure Subscription id
### You can also use the YAML commands for the same task
```
steps:

- task: ms-devlabs.custom-terraform-tasks.custom-terraform-release-task.TerraformTaskV2@2

  displayName: 'Terraform : PLAN ( For Cost Optimization )'

  inputs:

    command: plan

    commandOptions: '-lock=false -out=plan.out'

    environmentServiceNameAzureRM: 'Opstree-PoCs (4c**************************3c)'


```