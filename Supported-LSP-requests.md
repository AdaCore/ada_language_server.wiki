## Supported LSP Server Requests

### General Requests

| Request                               | Supported          |
| :------------------------------------ | :----------------: |
| `initialize`                          | :white_check_mark: |
| `initialized`                         | :white_check_mark: |
| `shutdown`                            | :white_check_mark: |
| `exit`                                | :white_check_mark: |
| `$/cancelRequest`                     | :white_check_mark: |

### Workspace Requests

| Request                               | Supported          |
| :------------------------------------ | :----------------: |
| `workspace/didChangeWorkspaceFolders` |                    |
| `workspace/didChangeConfiguration`    | :white_check_mark: |
| `workspace/didChangeWorkspaceFolders` |                    |
| `workspace/didChangeWatchedFiles`     | :white_check_mark: |
| `workspace/symbol`                    | :white_check_mark: |
| `workspace/executeCommand`            | :white_check_mark: |

### Synchronization Requests

| Request                               | Supported          |
| :------------------------------------ | :----------------: |
| `textDocument/didOpen`                | :white_check_mark: |
| `textDocument/didChange`              | :white_check_mark: |
| `textDocument/willSave`               |                    |
| `textDocument/willSaveWaitUntil`      |                    |
| `textDocument/didSave`                |                    |
| `textDocument/didClose`               | :white_check_mark: |

### Text Document Requests

| Request                               | Supported          |
| :------------------------------------ | :----------------: |
| `textDocument/completion`             | :white_check_mark: |
| `completionItem/resolve`              |                    |
| `textDocument/hover`                  | :white_check_mark: |
| `textDocument/signatureHelp`          | :white_check_mark: |
| `textDocument/definition`             | :white_check_mark: |
| `textDocument/declaration`            | :white_check_mark: |
| `textDocument/typeDefinition`         | :white_check_mark: |
| `textDocument/implementation`         | :white_check_mark: |
| `textDocument/references`             | :white_check_mark: |
| `textDocument/documentHighlight`      | :white_check_mark: |
| `textDocument/documentSymbol`         | :white_check_mark: |
| `textDocument/codeAction`             | :white_check_mark: |
| `textDocument/codeLens`               |                    |
| `codeLens/resolve`                    |                    |
| `textDocument/documentLink`           |                    |
| `documentLink/resolve`                |                    |
| `textDocument/documentColor`          |                    |
| `textDocument/colorPresentation`      |                    |
| `textDocument/formatting`             | :white_check_mark: |
| `textDocument/rangeFormatting`        |                    |
| `textDocument/onTypeFormatting`       |                    |
| `textDocument/rename`                 | :white_check_mark: |
| `textDocument/prepareRename`          | :white_check_mark: |
| `textDocument/foldingRange`           | :white_check_mark: |
| `textDocument/prepareCallHierarchy`   | :white_check_mark: |
| `callHierarchy/incomingCalls`         | :white_check_mark: |
| `callHierarchy/outgoingCalls`         | :white_check_mark: |
