 ## Software Installation Using Winget

Run the following commands in **PowerShell or Command Prompt** to install the required development tools.

### Installation Script

# 1. Visual Studio Code


### Search for Visual Studio Code in the Winget repository
```
winget search "Visual Studio Code"
```

### Display available versions of Visual Studio Code
```
winget show --id Microsoft.VisualStudioCode --versions
```

### Install a specific version of Visual Studio Code
```
winget install --id Microsoft.VisualStudioCode -e --version <VER>

```


# 2. Cursor IDE


### Search for Cursor IDE in the Winget repository
```
winget search Anysphere.Cursor
```

### Display available versions of Cursor IDE
```
winget show --id Anysphere.Cursor --versions
```
### Install a specific version of Cursor IDE
```
winget install --id Anysphere.Cursor -e --version <VER>
```


# 3. Git

### Display Git package information and available versions
```
winget show --id Git.Git --versions
```
### Install Git
```
winget install --id Git.Git
```

# 4. Python


### Display Python package information
```
winget show --id Python.Python
```

### Install Python
```
winget install --id Python.Python
```


# 5. Microsoft Azure CLI

### Install Microsoft Azure CLI for managing Azure resources
```
winget install --id Microsoft.AzureCLI
```

# 6. Amazon AWS CLI


### Install AWS CLI for managing AWS resources
```
winget install --id Amazon.AWSCLI
```

# 7. Google Cloud CLI

### Display Google Cloud CLI package information
```
winget show --id Google.CloudSDK
```

### Install Google Cloud CLI for managing Google Cloud resources
```
winget install --id Google.CloudSDK

```

# 8. Google Antigravity IDE

### Download the desktop application manually from:

[Download Antigravity Desktop App](https://antigravity.google/download/)
