# Generating Artifacts
### We need so save the output or by-product of our Terraform-CI pipeline. Here in this case we will save two artifacts.
### We will create one report artifact for our logs generated in our previous lab.
### One more artifact will be created named release which will contain all the files with `.tf` or `.tfvars` extention required by terraform.

## Step 1: We will add these steps in our Azure Pipeline.
![image](https://user-images.githubusercontent.com/99440004/173721074-dfcc1dd0-5d83-447e-ad21-1441ea3baabf.png)

## Step 2: Copy Files to: release
<img width="1919" height="566" alt="image" src="https://github.com/user-attachments/assets/ed7984e4-77dc-4d0f-81fc-a05bf6824fd6" />

### This will copy all the `.tf` `.tfvars` file extention into release directory
### You can also use the YAML commands for the same task
```
steps:
- task: CopyFiles@2
  displayName: 'Copy Files to: release'
  inputs:
    SourceFolder: '$(Pipeline.Workspace)/s'
    Contents: |
      *.tf*
      modules/**
    TargetFolder: '$(Pipeline.Workspace)/s/release'
    OverWrite: true


``` 

## Step 3: Copy Files to: report
<img width="1919" height="536" alt="image" src="https://github.com/user-attachments/assets/6fc0c010-a6f0-495d-9a44-2dc34cea2173" />

### This will copy all the generated logs into reports directory
### You can also use the YAML commands for the same task
```
steps:
- task: CopyFiles@2
  displayName: 'Copy Files to: report'
  inputs:
    SourceFolder: '$(Pipeline.Workspace)/s'
    Contents: '*$(Build.DefinitionName)*'
    TargetFolder: '$(Pipeline.Workspace)/s/report'

``` 

## Step 4: Cleaning Workspace Directory
<img width="1919" height="536" alt="image" src="https://github.com/user-attachments/assets/6f58702e-99c9-4088-a510-3d172cb8db04" />

### You can use the following Inline Bash Script

```bash
#!/bin/bash
set -e

echo "🧹 Cleaning up workspace..."

# Remove Terraform temp/cache files
rm -rf .terraform/ || true
rm -f terraform.tfstate terraform.tfstate.backup || true
rm -f plan.out plan.json || true

# Remove leftover temp logs (if any not copied yet)
rm -f *-tfsec-* *-lint-* *-cost-*.json *-cost-*.html *-cost-diff-* infracost-base.json || true

echo "✅ Workspace cleaned (only release/ and report/ folders from Copy tasks will remain)."

```

Additionally You can also use the following YAML code

```
steps:
- script: |
    #!/bin/bash
    set -e

    echo "🧹 Cleaning up workspace..."

    # Remove Terraform temp/cache files
    rm -rf .terraform/ || true
    rm -f terraform.tfstate terraform.tfstate.backup || true
    rm -f plan.out plan.json || true

    # Remove leftover temp logs (if any not copied yet)
    rm -f *-tfsec-* *-lint-* *-cost-*.json *-cost-*.html *-cost-diff-* infracost-base.json || true

    echo "✅ Workspace cleaned (only release/ and report/ folders from Copy tasks will remain)."
  displayName: 'Cleanup Workspace'

```
## Step 5: Publish Artifact: Release

### Publishing Release Artifact
<img width="1919" height="536" alt="image" src="https://github.com/user-attachments/assets/977cf499-f190-4c38-9402-fdec2f6a7742" />

### This Release Artifact will trigger the Release (Terraform-CD) Pipeline.
### If in case pipeline fails, Release Artifact will not be generated hence Release Pipeline will not be triggered.
### You can also use the YAML commands for the same task
```
steps:
- task: PublishBuildArtifacts@1
  displayName: 'Publish Artifact: Release'
  inputs:
    PathtoPublish: '$(Pipeline.Workspace)/s/release'
    ArtifactName: release
  condition: and(succeeded(), eq(variables['Build.SourceBranch'], 'refs/heads/main'))
``` 

## Step 6: Publish Artifact: report
<img width="1919" height="536" alt="image" src="https://github.com/user-attachments/assets/b6e8a428-b4d0-4969-aca9-cabaef30b009" />


### You can also use the YAML commands for the same task
```
steps:

- task: PublishBuildArtifacts@1

  displayName: 'Publish Artifact: report'

  inputs:

    PathtoPublish: report

    ArtifactName: report

  condition: succeededOrFailed()


``` 