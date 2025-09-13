# Installing Dependencies
## Now our first tasks should be to install all the dependencies with their appropriate versions that are going to be directly or indirectly used while performing our further tasks.
## We're gonna need Docker, Azure CLI & Terraform in our Linux agent to perform our tasks.

## Step 1: Add following tasks into your Azure Pipeline.
![image](https://user-images.githubusercontent.com/99440004/173701820-6de95eae-6ab8-4c45-872b-5c6826e01ad5.png)

## Step 2: Installing Docker
<img width="1919" height="536" alt="Screenshot 2025-09-13 142723" src="https://github.com/user-attachments/assets/ff2f058d-c6b4-4cd2-b37c-ceac6c40c965" />

### This is the Inline Bash Script That You Can Use

```bash
# Add Docker's official GPG key:

sudo apt-get install -y ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

# Add the repository to Apt sources:
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null


# Installing Docker (auto yes, ~430MB download, no prompts)
sudo apt-get install -y --no-install-recommends docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

```

### You can also use the YAML commands for the same task
```
steps:
- bash: |
    sudo apt update
    sudo apt install -y ca-certificates curl apt-transport-https software-properties-common
    sudo install -m 0755 -d /etc/apt/keyrings
    curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo tee /etc/apt/keyrings/docker.asc > /dev/null
    sudo chmod a+r /etc/apt/keyrings/docker.asc

    echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] \
    https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | \
    sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

    sudo apt update
    sudo apt-get install -y --no-install-recommends docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
    sudo systemctl start docker
  displayName: 'Install Docker'
```

## Step 3: Install Azure CLI
### This will install Azure ClI into our linux system.
### For once we need to run `az login` to give our system the access to our azure cloud active subscription
<img width="1918" height="536" alt="Screenshot 2025-09-13 154144" src="https://github.com/user-attachments/assets/d43dd0c7-7c79-4b6e-a27f-da65c7e1b1d0" />

### This is the Inline Bash Script That You Can Use

```bash

    sudo apt-get install apt-transport-https ca-certificates curl gnupg lsb-release -y

    curl -sL https://packages.microsoft.com/keys/microsoft.asc | gpg --dearmor | sudo tee /etc/apt/trusted.gpg.d/microsoft.asc.gpg > /dev/null

    AZ_REPO=$(lsb_release -cs)
    echo "deb [arch=amd64] https://packages.microsoft.com/repos/azure-cli/ $AZ_REPO main" | sudo tee /etc/apt/sources.list.d/azure-cli.list


    sudo apt-get install azure-cli -y

    az version
```

### You can also use the YAML commands for the same task 
```
steps:
- bash: |
    sudo apt-get update 
    sudo apt-get install -y ca-certificates curl apt-transport-https lsb-release gnupg
    curl -sL https://packages.microsoft.com/keys/microsoft.asc | \
        gpg --dearmor | \
        sudo tee /etc/apt/trusted.gpg.d/microsoft.gpg > /dev/null
    AZ_REPO=$(lsb_release -cs)
    echo "deb [arch=amd64] https://packages.microsoft.com/repos/azure-cli/ $AZ_REPO main" | \
        sudo tee /etc/apt/sources.list.d/azure-cli.list
    sudo apt-get update
    sudo apt-get install -y azure-cli unzip
    az version
  displayName: 'Install Azure CLI'
```

## Step 4: Install Terraform 1.1.8
<img width="1919" height="536" alt="image" src="https://github.com/user-attachments/assets/e17db3ef-53a5-4f2b-b9c3-ee2a7c455ed2" />

### You can also use the YAML commands for the same task 

```
steps:
- task: ms-devlabs.custom-terraform-tasks.custom-terraform-installer-task.TerraformInstaller@0
  displayName: 'Install Terraform 1.1.8'
  inputs:
    terraformVersion: 1.1.8
```

## Step 5: Pulling Required Docker Images
<img width="1919" height="536" alt="image" src="https://github.com/user-attachments/assets/c0e2e89a-8c65-40c1-a3c6-7c48693023a7" />

### This is the Inline Bash Script That You Can Use

```bash

#!/bin/bash
# Pull tfsec image
sudo docker pull tfsec/tfsec:v1.13.2-arm64v8

# Pull tflint image
sudo docker pull ghcr.io/terraform-linters/tflint:v0.35.0

# Pull infracost image
sudo docker pull infracost/infracost:0.9
```

### You can also use the YAML commands for the same task 
```
steps:
- bash: |
    # Pull tfsec image
    sudo docker pull tfsec/tfsec:v1.13.2-arm64v8

    # Pull tflint image
    sudo docker pull ghcr.io/terraform-linters/tflint:v0.35.0

    # Pull infracost image
    sudo docker pull infracost/infracost:0.9
  displayName: 'Pull Security & Cost Analysis Docker Images'

```