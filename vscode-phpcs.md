# phpcs.xmlを見てphpcsをエディタで自動実行

## 何ができるか
- 「`build\phpcs.xml`」など、phpcs用のxmlを参照して、保存時にチェックすること
- `PROBLEMS` にも表示される

# 手順
- (windows)
- phpとcomporser入れる
  - 下記URL の `Windows編`「Composer をインストールする」までやる
    - http://bashalog.c-brains.jp/15/12/21-100000.php

- 下記の「②Composerを使ってphpcsパッケージ(php_codesniffer)をインストール」をやる
  - https://aipercent.net/vscode/install-phpcs/

- vscodeに[phpcs](https://marketplace.visualstudio.com/items?itemName=ikappas.phpcs)というエクステンション入れる

- settings.jsonに下記を追加

```
"phpcs.standard": "build\\phpcs.xml",  
"phpcs.executablePath": "C:\\Users\\{$user_name}\\AppData\\Roaming\\Composer\\vendor\\bin\\phpcs",  
```

