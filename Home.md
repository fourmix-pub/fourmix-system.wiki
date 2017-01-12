Welcome to the fourmix-system wiki!

## ★環境設定
### ◇ vagrant設定
1. 172.16.14.44\project\Fourmixシステム\開発環境へ移動。

1. fourmix-systemディレクトリを丸ごとコピーしてローカルに落とす。

1. コピーしてきたディレクトリにVBOXを作成する。
     - `$ vagrant box add fourmix-system package.box`
     - `$ vagrant init fourmix-system`

1. 新しく作成されたVagrantfileを編集。(Vagrantfile.exampleを参考に同じ場所をコメントアウト)
     -  `40行目：　config.vm.synced_folder　"C:\ fourmix-systemが置いてある場所", "/var/www/html"`
     -  `51行目：　vb.memory = "2048"`

1. vagrant up する。

--

### ◇ サーバ立ち上げまで
1. gitからローカルのsourceフォルダにclone。
     -  `C:\..\fourmix-system\source`

1. ターミナルを開き、`$ /var/www/html/fourmix-system` へ移動する。

1.  composerのインストール。
     -  `$ composer install` 

1. .env.example をコピーし、.envファイルを作成、編集。その他環境を整える。
     -  `$ cp .env.example .env`
     -  `$ vim .env` で、以下の通り編集。

     >DB_DATABASE=fourmix-log  
     >DB_USERNAME=root    
     >DB_PASSWORD=123456

     -  `$ php artisan key:generate` 
     -  `$ php artisan migrate` 

1. Nodeのインストール。
     -  参考サイト：https://laravel.com/docs/5.3/elixir#installation
※リンク先英語

     -  `$ npm install --global gulp-cli`
     -  `$ npm install --no-bin-links`

   **※インストールに成功しない時**
     * `$sudo` をつけて上記のコマンドを再度流す。
     * 何かのファイルが足りていない場合、　`npm rebuild -no-bin-links 欲しいファイル名`     と打ってみる。

     >  例)　npm rebuild -no-bin-links node-sass
     * 上記の方法全て複合させる。
     * それでも駄目ならグーグル先生に聞く。

1. 5.が全て成功したら `$ gulp --production` と打つ。表が出たら成功。

1. 表に書いてあるCSSファイルを開き、特殊なコードに圧縮変換されていれば成功。

1. `$ gulp` と入力し、再度CSSファイルを確認。普段使用しているCSSの書き方に戻っていれば成功。

1. composer　のアップデートを行う。
     -  `$ composer update` 

 ※失敗した場合
     -  `$ sudo chown -R $USER $HOME/.composer` と流してから、もう一度上記のコマンドを流す。

1. 最後に `$ php artisan serve --host 192.168.33.10` と打って、URLからブラウザに無事遷移したら、環境設定完了。