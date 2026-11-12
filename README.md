# Zed ActionScript
ActionScript language support for [Zed](https://github.com/zed-industries/zed).

## Configuration
In the `settings.json` file, you need to add the path to the SDK.
(If you don't set it, the extension uses the `FLEX_HOME` or `AIR_HOME` environment variable)
Additionally, you can configure formatting settings.
```jsonc
{
  "lsp": {
    "actionscript": {
      "initialization_options": {
        "sdk_path": "/path/to/sdk",
        "format": {
          "insertSpaceAfterCommaDelimiter": true,
          "insertSpaceAfterKeywordsInControlFlowStatements": true,
          "insertSpaceAfterSemicolonInForStatements": false,
          "insertSpaceAtStartOfLineComment": true,
          "insertSpaceBeforeAndAfterBinaryOperators": true,
          "insertSpaceBetweenMetadataAttributes": false,
          "placeOpenBraceOnNewLine": false
        }
      }
    }
  }
}
```

## Tree-Sitter
- https://github.com/Rileran/tree-sitter-actionscript

## Language Server
- https://github.com/BowlerHatLLC/vscode-as3mxml/tree/main/language-server