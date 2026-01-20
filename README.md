# **PowerMill Macro Syntax Highlight for VSCode**

Autodesk's CAM software <b>"PowerMill" </b> has a powerful macro language.

For detailed language specifications, please see [Autodesk PowerMill Macro Programming Guide](https://knowledge.autodesk.com/sites/default/files/file_downloads/PM-Macro_Programming_Guide.pdf).


If you wish to develop with .NET, please use here.
['PowerShape and PowerMill API'](https://github.com/Autodesk/PowerShapeAndPowerMillAPI)


## Installation 
- Install the 'PowerMillMacro-x.x.x.vsix' file into VSCode.

## Features
+ syntaxes
    + Functions in Powermill 2020 'Parameter Reference'.
    + Language specification control statements.

+ snippets
    + function
    + if , if..else , if..elseif
    + switch
    + foreach
    + while
    + message info

## Build
To build a VSIX:  
```bash
pnpm dlx @vscode/vsce package
```

alternatively using npm

```
npx @vscode/vsce package
```

## Known Issues
+ The parameter at the time of function declaration does not syntax highlight correctly.

## Theme note (why scopes may “not highlight”)
Your grammar can be correct (you’ll see scopes in `Developer: Inspect Editor Tokens and Scopes`) but your **current color theme may not assign visible colors** to scopes like `variable.other`, `support.function`, or `entity.name.function` for `source.pmillmacro`.

### How to inspect a token's scope
- Open a `.mac` / `.inc` file.
- Put your cursor on the token you want to check (example: `tokens`, `string`, `$myVar`, a function name).
- Open the Command Palette: `Ctrl+Shift+P`
- Run: `Developer: Inspect Editor Tokens and Scopes`
- In the popup, look for:
  - **TextMate scopes** (this extension provides these), e.g. `source.pmillmacro`, `support.function.pmill`, `variable.other.dollar.pmill`
  - **Foreground** (the current color your theme gives it)

### How to force colors (tokenColorCustomizations)
If you want these tokens to always be colored, add token color customizations to your VS Code `settings.json`.

- Open the Command Palette: `Ctrl+Shift+P`
- Run **one** of these:
  - `Preferences: Open User Settings (JSON)` (applies everywhere)
  - `Preferences: Open Workspace Settings (JSON)` (only this project)
- Paste/merge the snippet below (or copy from `examples/tokenColorCustomizations.json`):

```json
"editor.tokenColorCustomizations": {
  "textMateRules": [
    {
      "name": "PowerMill Macro - types",
      "scope": ["source.pmillmacro storage.type", "source.pmillmacro support.type"],
      "settings": { "foreground": "#4EC9B0" }
    },
    {
      "name": "PowerMill Macro - functions",
      "scope": ["source.pmillmacro entity.name.function", "source.pmillmacro support.function"],
      "settings": { "foreground": "#DCDCAA" }
    },
    {
      "name": "PowerMill Macro - variables",
      "scope": ["source.pmillmacro variable.other", "source.pmillmacro variable.other.dollar"],
      "settings": { "foreground": "#9CDCFE" }
    }
  ]
}
```

- Save `settings.json`
- If it doesn’t apply immediately: `Ctrl+Shift+P` → `Developer: Reload Window`

## License
+ MIT

## Acknowledgments

+ This is a copy of the original grammar by Kantoku [github](https://github.com/kantoku-code/PowerMill-Macro-Syntax-Highlight-for-VSCode.git)  
+ Thank you [everyone in the forum](https://forums.autodesk.com/t5/powermill-forum/bd-p/280).


## 日本語環境で使用する (Using it in a Japanese environment)
+ 日本語言語でマクロを作成する際、エンコード "Shift-JIS" にする必要があります。setting.jsonに以下を追記すると便利です。 
+ When creating macros in Japanese, you need to use the `Shift-JIS` encoding. It's convevinent to add the following to `settings.json`  

``` json
    "files.associations": {
        "*.mac": "pmillmacro",
        "*.inc": "pmillmacro"
    },
    "[pmillmacro]": {
        "files.encoding": "shiftjis"
    }
```