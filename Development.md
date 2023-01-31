📖 **Table of Contents**

1. [Build](#build)
2. [Setup](#setup)
3. [Further Reading](#further-reading)

## Build

Clone the [bigER repository](https://github.com/borkdominik/bigER) and open the root folder in [VS Code](https://code.visualstudio.com/). Within VS Code, open the terminal and execute the following commands:

```bash
language-server/gradlew -p language-server/ build 
yarn --cwd webview
yarn --cwd extension
```

The first command builds the Xtext-based language server and copies the resulting start scripts and JAR files to the `extension/server` folder, so the extension can access it. The next command builds and bundles the webview with the client-side diagram components into the `extension/pack` folder. At last, the extension is build with a resulting `main.js` file. 

After the build, the `extension` folder should have the files as shown in the screenshot:

<img width="270" alt="Extension folder after build" src="https://user-images.githubusercontent.com/39776671/193948098-9bb870e6-4b94-4163-b878-b2812674204e.png">

## Setup

- Client-side: [VS Code](https://code.visualstudio.com/)
- Server-side: [Eclipse](https://www.eclipse.org/downloads/)

### Eclipse

If you do not have Eclipse installed, we recommend downloading the [Eclipse IDE for Java and DSL Developers](https://www.eclipse.org/downloads/packages/release/2022-12/r/eclipse-ide-java-and-dsl-developers), as it comes with Xtext already pre-installed. The [Eclipse Plug-ins for Gradle](https://projects.eclipse.org/projects/tools.buildship) are also required to import the project.

Import the Gradle project by creating a new workspace in eclipse and selecting `File` -> `Import` -> `Gradle` -> `Existing Gradle Project`.

<img width="600" alt="Import existing Gradle Project" src="https://user-images.githubusercontent.com/39776671/215780834-43dc6507-27f4-4ac1-a409-e3cbf3296ac2.png">
<br/><br/>

Click on `Next` and select the `language-server` folder as the *Project root directory*. 

<img width="600" alt="Select Project root directory" src="https://user-images.githubusercontent.com/39776671/215781897-cf39e511-d36b-48de-9f8a-e007448367fd.png">
<br/><br/>

After clicking on `Finish`, the project and its subdirectories will be imported to the workspace.



## Further Reading

Theses:
- [Developing Sprotty-based Modeling Tools for VS Code](https://model-engineering.info/publications/theses/thesis-glaser.pdf)
- [Multi-Notation Support for a Hybrid VS Code Modeling Tool](https://model-engineering.info/publications/theses/thesis-hammerschmied.pdf)

Documentation:
- [VS Code Extension API](https://code.visualstudio.com/api)
- [Xtext Documentation](https://www.eclipse.org/Xtext/documentation/index.html)
- [Xtend Documentation](https://www.eclipse.org/xtend/documentation/index.html)
- [LSP Specification](https://microsoft.github.io/language-server-protocol/specifications/lsp/3.17/specification/)
- [Sprotty Wiki](https://github.com/eclipse/sprotty/wiki)



