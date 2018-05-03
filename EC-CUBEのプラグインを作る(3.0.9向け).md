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

## Create other files (In advance preparation)

Create other files.
For this time, copy necessary files for study and create empty content in it.

file event.yml
```
No description
```

file PluginManager.php
```php
namespace Plugin\CategoryContent;

use Eccube\Plugin\AbstractPluginManager;

class PluginManager extends AbstractPluginManager
{

    public function install($config, $app)
    {
    }

    public function uninstall($config, $app)
    {
    }

    public function enable($config, $app)
    {
    }

    public function disable($config, $app)
    {
    }

    public function update($config, $app)
    {
    }
}
```
Also copy here, only namespace, class name is rewritten as necessary, method should be empty.

※ In future, this work is called **initialization**.

File ServiceProvider/CategoryContentServiceProvider.php

```php
<?php
namespace Plugin\CategoryContent\ServiceProvider;

use Eccube\Application;
use Silex\Application as BaseApplication;
use Silex\ServiceProviderInterface;

class CategoryContentServiceProvider implements ServiceProviderInterface
{
    public function register(BaseApplication $app)
    {
    }

    public function boot(BaseApplication $app)
    {
    }
}
```

File Resource/doctrine/Plugin.CategoryContent.Entity.CategoryContent.dcm.yml
```yml
No description
```

File Resource/template/Admin/category.twig
```twig
No description
```
file Repository/CategoryContentRepository.php

```php
namespace Plugin\CategoryContent\Repository;

use Doctrine\ORM\EntityRepository;

class CategoryContentRepository extends EntityRepository
{
}
```

file Migration/Version20160218160500.php
```php
<?php

namespace DoctrineMigrations;

use Doctrine\DBAL\Migrations\AbstractMigration;
use Doctrine\DBAL\Schema\Schema;

class Version20160218160500 extends AbstractMigration
{
    public function up(Schema $schema)
    {
    }

    public function down(Schema $schema)
    {
    }
}
```

Copy initilization here
※ Here, file name is optional, let set Version[yyyymmddHHiiss].php

file Form/Extension/CategoryContentExtension.php
```php
namespace Plugin\CategoryContent\Form\Extension;

use Symfony\Component\Form\AbstractTypeExtension;
use Symfony\Component\Form\FormBuilderInterface;
use Symfony\Component\Form\FormInterface;
use Symfony\Component\Form\FormView;

class CategoryContentExtension extends AbstractTypeExtension
{
    public function buildForm(FormBuilderInterface $builder, array $options)
    {
    }

    public function buildView(FormView $view, FormInterface $form, array $options)
    {
    }

    public function getExtendedType()
    {
    }
}
```

file Entity/CategoryContent.php
```php
<?php

namespace Plugin\CategoryContent\Entity;

class CategoryContent extends \Eccube\Entity\AbstractEntity
{
}
```

file CategoryContentEvent.php
```
No description
```

Until now, the file structure is as following. Advance preparation is now completed.

```
Plugin Root Folder
├── CategoryContentEvent.php
├── config.yml
├── Entity
│      └── CategoryContent.php
├── event.yml
├── LICENSE.txt
├── Migration
│      └── Version20160218160500.php
├── PluginManager.php
├── Repository
│      └── CategoryContentRepository.php
├── Resource
│       ├── doctrine
│       │      └── Plugin.CategoryContent.Entity.CategoryContent.dcm.yml
└── ServiceProvider
        └── CategoryContentServiceProvider.php
```

## Table Defination

Let's create database table for save content, which is the specification of the plugin.
To create database, we use the function called Migration. 
Let's define the migration file as following.


file Migration/Version20160218160500.php
```php
<?php

namespace DoctrineMigrations;

use Doctrine\DBAL\Migrations\AbstractMigration;
use Doctrine\DBAL\Schema\Schema;

class Version20160218160500 extends AbstractMigration
{
    public function up(Schema $schema)
    {
        $this->createPluginTable($schema);
    }

    public function down(Schema $schema)
    {
        $schema->dropTable('plg_category_content');
    }

    protected function createPluginTable(Schema $schema)
    {
        $table = $schema->createTable("plg_category_content");
        $table->addColumn('category_id', 'integer');
        $table->addColumn('content', 'text', array('notnull' => false));
        $table->setPrimaryKey(array('category_id'));
    }
}
```

## Create Plugin Manager
After migration file is created, let's define a plugin manager to create table.
file PluginManager.php

```php
<?php
namespace Plugin\CategoryContent;

use Eccube\Plugin\AbstractPluginManager;

class PluginManager extends AbstractPluginManager
{
    // インストール時にマイグレーションの「up」メソッドを実行します
    public function install($config, $app)
    {
        $this->migrationSchema($app, __DIR__.'/Migration', $config['code']);
    }

    // アンインストール時にマイグレーションの「down」メソッドを実行します
    public function uninstall($config, $app)
    {
        $this->migrationSchema($app, __DIR__.'/Migration', $config['code'], 0);
    }

    // プラグイン有効時に、指定の処理 (ファイルのコピーなど) を実行できます。(今回はなし)
    public function enable($config, $app)
    {

    }

    // プラグイン無効時に、指定の処理 ( ファイルの削除など ) を実行できます。(今回はなし)
    public function disable($config, $app)
    {

    }

    // プラグインアップデート時に、指定の処理を実行できます。(今回はなし)
    public function update($config, $app)
    {

    }
}
```

## Create Table
Start up the console, execute install plugin by command. At that time, the table is created via the plugin manager.

```
$cd EC-CUBE3 root directory
$php app/console plugin:develop install --code CategoryContent
```

## Confirm Table
Acccess to Database, confirm table [plg_category_content] is created.

## Entity Definition
For regist/update form information, we use the database, but the database information is operated through the entity.

File Entity/CategoryContent.php
```php
<?php
namespace Plugin\CategoryContent\Entity;

class CategoryContent extends \Eccube\Entity\AbstractEntity
{
    private $id;

    private $content;

    public function getId()
    {
        return $this->id;
    }

    public function setId($id)
    {
        $this->id = $id;

        return $this;
    }

    public function getContent()
    {
        return $this->content;
    }

    public function setContent($content)
    {
        $this->content = $content;

        return $this;
    }
}
```

Define the item of the database to be created as property (private) and describe the getter/setter for it.


## dcm.yml definition
To save the data held in Entity to the Database, define information related to database in file dcm.yml

File Resource/doctrine/Plugin.CategoryContent.Entity.CategoryContent.dcm.yml

```yml
Plugin\CategoryContent\Entity\CategoryContent:
    type: entity
    table: plg_category_content
    repositoryClass: Plugin\CategoryContent\Repository\CategoryContentRepository
    id:
        id:
            type: integer
            nullable: false
            unsigned: false
            id: true
            column: category_id
            generator:
                strategy: NONE
    fields:
        content:
            type: text
            nullable: true
    lifecycleCallbacks: {  }
```

# Construction of Plugin
## Create Event
Add a form item so that you can enter content in Product Management > Category Registration on the admin screen.
From here, in version 3.0.9 we use newly defined hook point (event).
To use hook point, we define as following.
```
- Specify class name of event class in file config.yml
- In file event.yml, specify the hook point to use and method of event class.
- Create Event Class
```

## Modify config.yml
In file config.yml, modify the event class name.

```yml
name: カテゴリコンテンツプラグイン
code: CategoryContent
version: 1.0.0
event: CategoryContentEvent ★ Specify event class
```
## Create file event.yml
In controller of Category Registration of Admin Screen, the following hook points are defined.

```yml
- admin.product.category.index.initialize
- admin.product.category.index.complete
```
This time, since we add form item, we use ininitalize method.

file event.yml
```yml
admin.product.category.index.initialize: ★Hook point of Category Controller
    - [onAdminProductCategoryInit, NORMAL]  ★Method Name
```

