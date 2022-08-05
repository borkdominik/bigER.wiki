> ⚠️ Page is still in progress!

This document contains the test plan for the bigER modeling tool and is continuously being updated.


## Core Language

Module: `org.big.erd`

Tools: [JUnit 5](https://junit.org/junit5/docs/current/user-guide/) ([Xpect](https://github.com/eclipse/Xpect)?)

Type: **Unit Tests**

| Component   |  Description | 
|---|---|
| Parsing | Check if model elements are correctly parsed, including possible errors that can occur | 
| Validation | Check that the individual model elements are correctly being validated |



## Language Server

Module: `org.big.erd.ide`

Tools: [JUnit 5](https://junit.org/junit5/docs/current/user-guide/)


- LSP Components
   - Diagnostics
   - Code Completion
   - Hover


## Diagram Server

Module: `org.big.erd.ide`

Tools: [JUnit 5](https://junit.org/junit5/docs/current/user-guide/)

- Diagram Generator
- PopupProvider
- Actions


## Extension

Module: `extension`

Tools: [Mocha](https://mochajs.org/)

See [Guide for testing VS Code Extensions](https://code.visualstudio.com/api/working-with-extensions/testing-extension)




