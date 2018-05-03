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

1. Display list of not-installed Plugin.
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

For that reason, Im this time, I will create a plugin folder in that above folder and do the business in side of it.

# Plugin created in this tutorial

Try to make Category Content.
Specification as below
```
Admin Screen: Product Management > In Category Management Screen, add item form that can input content.
Font : In screen list product, in case of Category that is created, display content.
```

# Plugin Creating Flow
Create by the following procedure

### Plugin Installation (folder of installation) Preparation

#### Basic Configuration
1. Create directory.
2. create config.yml
    ※ confirm display
3. Create other file (prepare in advance)

#### Creating of Defination of Table
1. Create migration file.
2. Create plugin manager.
3. Create table (Execute file migration)
     ※ confirm database

4. Create Entity.
5. Create file dcm.yml

## Plugin Construction

#### Create event
1. Modify file config.yml
2. Create file event.yml
3. Create event class.

     ※ action confirm

## Try create form
1. add item to form
2. modify file event.yml
3. modify event class (add registration process)
4. create service provider.
5. modify file config.yml
6. data registration

     ※ action confirm

## Display on Product list
1. modify file event.yml
2. modify event class (add process display in front screen)
3. create file Twig.

     ※ display confirm

# Until Installation

## Create required files and configuration file
Let's do it.

At first, create Plugin Directory and file config.yml

File config.yml as following

```yml
name: カテゴリコンテンツプラグイン
code: CategoryContent
version: 1.0.0
```

## Confirm Display
Once created, open the owner store > Plugins > Plugin List of EC-CUBE 3 Management Screen.
Un-registered Plugin is displayed, and "Category Content should be displayed in it"