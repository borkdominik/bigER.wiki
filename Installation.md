📖 **Table of Contents**

1. [Prerequisites](#prerequisites)
2. [Install in VS Code](#install-in-vs-code)
3. [Install from VSIX File](#install-from-vsix-file)

## Prerequisites

Before installing bigER, make sure the following installation requirements are met:

- VS Code 1.46.0 or later
- Java JDK 11 or later


## Install in VS Code

The easiest way to install the extension is by going to the **Extensions View** (<kbd>Ctrl/⌘</kbd>+<kbd>Shift</kbd>+ <kbd>X</kbd>) in VS Code and searching for 'bigER'. Click on the `Install` button and once the installation is finished, the extension is ready for use.

<img width="700" alt="bigER extension in VS Code" src="https://user-images.githubusercontent.com/39776671/194072875-7ade1fe1-1d57-44cd-aa2c-4a0a302e78b0.png">


## Install from VSIX File

Another option is to install the extension is by using a `.vsix` file, which is available for every [release of bigER]((https://github.com/borkdominik/bigER/releases)) on GitHub. The VSIX can be installed by executing the `Extensions: Install from VSIX` command or by navigating to the **Extensions View** and clicking on `Install from VSIX...` in the dropdown.

<br>
<img width="500" alt="Install VSIX in VS Code" src="https://user-images.githubusercontent.com/39776671/194075101-df928fc1-7fd6-4ac8-a6cf-36f20e5dd450.png">
</center>
<br><br>

Alternatively, the VSIX file can also be installed from the CLI: 

```bash
code --install-extension bigER-0.1.0.vsix
```

<br>

> See the [Extension Marketplace Guide](https://code.visualstudio.com/docs/editor/extension-marketplace) in the VS Code documentation for more information about installing and managing extensions.