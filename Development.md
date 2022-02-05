
## Prerequisites

The minimum requirements to to build and run the project are:

- [Node.js](https://nodejs.org/en/) runtime
- [yarn](https://yarnpkg.com/) package manager
- [Java](http://jdk.java.net/) (11+)
- [VS Code](https://code.visualstudio.com/) (v1.50+)

To build the extension open the root directory within VS Code and within the terminal execute:
```
language-server/gradlew -p language-server/ build   
yarn --cwd webview  
yarn --cwd extension
```

Once the process is finished the fastest way to run the extension is to press <kbd>F5</kbd> (or in the menu: <kbd>Run -> Start Debugging</kbd>). This starts a new extension host with the launch configuration, provided in the `.vscode/launch.json` file. 

## Recommended Setup

The code is split into a **client side** (extension with webview) and a **server side** (language with LSP and diagram server). It is recommended to use  **VS Code** for the client code, written in *TypeScript* and **Eclipse** for the server side, based on *Java*. Eclipse must be compatible with Xtext and Xtend (e.g. [Eclipse IDE for Java and DSL Developers](https://www.eclipse.org/downloads/packages/release/juno/sr2/eclipse-ide-java-and-dsl-developers) and it is best to start with a new workspace to avoid configuration issues. Within the workspace import the language server as a Gradle project (<kbd>File -> Import -> Existing Gradle Project</kbd>) and override the workspace settings.




