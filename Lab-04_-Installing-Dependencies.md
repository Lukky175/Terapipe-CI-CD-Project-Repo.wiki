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
![image](https://user-images.githubusercontent.com/99440004/173702193-2ec89a2a-2a47-4e7a-8c95-aca6ed76075a.png)
### You can also use the YAML commands for the same task 
```
steps:
- bash: |
   sudo apt-get update 
   sudo apt-get install ca-certificates curl apt-transport-https lsb-release gnupg -y
   curl -sL https://packages.microsoft.com/keys/microsoft.asc |
       gpg --dearmor |
       sudo tee /etc/apt/trusted.gpg.d/microsoft.gpg > /dev/null
   AZ_REPO=$(lsb_release -cs)
   echo "deb [arch=amd64] https://packages.microsoft.com/repos/azure-cli/ $AZ_REPO main" |
       sudo tee /etc/apt/sources.list.d/azure-cli.list
   sudo apt-get update
   sudo apt-get install azure-cli -y
   sudo apt install unzip -y
 
  displayName: 'Install Azure CLI'

```

## Step 4: Install Terraform 1.1.8
![image](https://user-images.githubusercontent.com/99440004/173702508-68b62858-3827-48a1-8cb8-5c3f980eb307.png)
### You can also use the YAML commands for the same task 
```
steps:
- task: ms-devlabs.custom-terraform-tasks.custom-terraform-installer-task.TerraformInstaller@0

  displayName: 'Install Terraform 1.1.8'

  inputs:
    terraformVersion: 1.1.8
```

## Step 5: Pulling Required Docker Images
![image](https://user-images.githubusercontent.com/99440004/173702675-f5c85e68-c9ce-4b21-bda9-7e72a990ea7b.png)
### You can also use the YAML commands for the same task 
```
steps:
- bash: |
   # TFSEC
   sudo docker pull tfsec/tfsec:v1.13.2-arm64v8
   
   # TFLINT
   sudo docker pull ghcr.io/terraform-linters/tflint:v0.35.0
   
   # InfraCost
   sudo docker pull infracost/infracost:0.9
   

  displayName: 'Pulling Required Docker Images'


```