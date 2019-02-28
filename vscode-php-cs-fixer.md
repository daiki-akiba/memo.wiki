# PHP-CS-Fixer - 保存時にphpcsを実行して整形
- いれる
  - [php cs fixer - vscodeの拡張機能](https://marketplace.visualstudio.com/items?itemName=Sophisticode.php-formatter)
  - [PHP CS Fixer - 本体](https://github.com/FriendsOfPHP/PHP-CS-Fixer)
    - Composerなり、ダウンロードなり。
- やってみる
  - settings.jsonに下記を記載
```
        "php-cs-fixer.executablePath": "{PHP CS Fixer - 本体のパス}",
        "php-cs-fixer.rules": "@PSR2",
        "php-cs-fixer.formatHtml": false,
        "php-cs-fixer.onsave": true,
```
- 保存後に整形される
  - が、再度上書き保存はしてくれないので、  
  - 保存したのに未保存状態になったりする
  - あと割と遅い
- PHP-CS-Fixer用のルールファイル(.php-cs)が必要。
- 「phpcs.xml」などのファイルを参照することはできなそう
  - [vscode-multi-command](https://github.com/ryuta46/vscode-multi-command)で下記コマンドを作成して、phpの場合に「Ctrl+S」押下時に実行するようにしたら割と快適

settings.json
```
    "multiCommand.commands": [
        "command": "formatAndSave",
        "sequence": [
            "editor.action.formatDocument",
            "workbench.action.files.save"
        ]
    ]
```
keybindings.json
```
    {
        "key": "ctrl+s",
        "command": "formatAndSaveForPhp",
        "when": "editorTextFocus && editorLangId == php"
    }
```