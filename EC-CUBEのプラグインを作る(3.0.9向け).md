URL : https://qiita.com/chihiro-adachi/items/6318642120f67faedf0b


# Introduction
In version 3.0.9, the mechanism of Plugin has changed significantly. Since there is backward compatibility, plugin version 3.0.8 still working. Because it's peculiar, I will try making plugin in new mechanism.

# Reference Material
● プラグイン仕様書 (Plugin Specification)

● カテゴリコンテンツプラグイン (Category Content Plugin)

# Develop Plugin in version 3.0.9
Before version 3.0.9, plugin is created by the following procedure:
1. 必須ファイルの作成 (Creating required files )
2. パッケージング Packaging (圧縮 - Compress)
3. 本体管理画面からインストール (install from management screen)
4. プラグインを有効にして、デバッグしながら、プラグインを仕上げる。(after enable plugin, then debug and complete plugin )

In version 3.0.9, to improve development efficiency, the following functions is added.

1. Display list of not-installed pluggin.
2. General operation install plugin by console command.


With the above functions, Plugin Creation can proceed with development just by placing the Plugin nessesary files at the predetemined position.

### Installation Place

EC-CUBE3 root directory > app > Plugin

```
EC-CUBE3ルートディレクトリ
├──    app
│       ├── cache
│       ├── config
│       ├── console
│       ├── log
│       ├── Plugin ★Install Folder
│       │      ├── CategoryContent  ☆Folder Plugin create this time
```

