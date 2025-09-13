# Configuring Your First Self Hosted Agent
## Step 1:
### Click to Project Settings at bottom left corner
![image](https://user-images.githubusercontent.com/99440004/173686097-3d83fc5e-e1a4-4299-b0e1-dc597c231dc8.png)
<img width="1919" height="536" alt="Screenshot 2025-09-13 030228" src="https://github.com/user-attachments/assets/4f75b7de-a30b-4652-a96d-9dbd77f030f2" />

## Step 2:
## Go to Agent Pools under Pipelines header
<img width="1919" height="536" alt="Screenshot 2025-09-13 030559" src="https://github.com/user-attachments/assets/b70e60d5-9ed3-4ba5-8571-a4bd14ef40dd" />

## Step 3:
### Click Add Pool and choose Self Hosted Agent
<img width="1919" height="536" alt="Screenshot 2025-09-13 030825" src="https://github.com/user-attachments/assets/300f5769-0e44-41c4-a6d2-0997400c1af5" />

## Step 4:
### Now move inside your newly created pool & click at New Agent
### Choose Your os-flavor and move forward accordingly.
<img width="1919" height="536" alt="Screenshot 2025-09-13 031335" src="https://github.com/user-attachments/assets/7fa572ab-914d-4f4b-9e1c-75ba8b234d92" />
### You can also use following commands to configure your linux agent for ADO
```mkdir myagent
cd myagent
wget https://vstsagentpackage.azureedge.net/agent/2.204.0/vsts-agent-linux-x64-2.204.0.tar.gz
tar zxvf vsts-agent-linux-x64-2.204.0.tar.gz
```

## Step 4: Configure your first linux Agent
### Run `./config.sh` in your terminal
![image](https://user-images.githubusercontent.com/99440004/173689503-61f1f626-886a-4995-ab52-a54c0bc61050.png)
### Now you need to generate a Personal Access Token (PAT)
For that you need to go at Personal Access Tokens section under User Settings located at top right corner of your screen.
<img width="1919" height="536" alt="Screenshot 2025-09-13 074854" src="https://github.com/user-attachments/assets/a5356b11-7125-4ea8-9c57-5bde5653f23b" />
Click "+Create New"
<img width="1919" height="536" alt="Screenshot 2025-09-13 075103" src="https://github.com/user-attachments/assets/f0602dcc-91ee-428f-addb-4cc712fcb6fd" />
Name The PAT with Following Configurations
<img width="1919" height="536" alt="image" src="https://github.com/user-attachments/assets/a1da9964-f60e-4581-9c48-d9e1eda4074b" />
### Warning - Make sure you copy the token. Azure don't store it and you will not be able to see it again. 
### PAT can only be regenerated 

![image](https://user-images.githubusercontent.com/99440004/173690535-4fc9e1c0-640b-4b9e-b22a-c31057d18e67.png)

## Step 5:
### Now paste that PAT in your terminal
### Enter agent pool (press enter for default)
### Enter agent name (press enter for linux)
### Enter work folder (press enter for _work)
And you're done with your ADO Self Hosted Agent Configuration
![image](https://user-images.githubusercontent.com/99440004/173691384-096dbd11-6653-45b0-bdca-6563016f2721.png)


## Step 6:
### Now Run `./run.sh` to bring your agent from Offline to Online
![image](https://user-images.githubusercontent.com/99440004/173691913-2a39ebd9-e5ff-4795-b2a0-9aa81f95b7a0.png)
<img 
![WhatsApp Image 2025-09-12 at 22 28 59_164d24a3](https://github.com/user-attachments/assets/ce9ec18c-d456-4dc9-a913-7fafca038ac1)
width="1919" height="536" alt="image" src="https://github.com/user-attachments/assets/50f22a37-c914-4d53-b3b8-11d62b39bc7a" />
