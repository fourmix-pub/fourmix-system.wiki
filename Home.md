Welcome to the fourmix-system wiki!

## ★環境設定
1. 172.16.14.44\project\Fourmixシステム\開発環境へ移動。

1. fourmix-systemディレクトリを丸ごとコピーしてローカルに落とす。

1. コピーしてきたディレクトリにVBOXを作成する。
     - `$ vagrant box add fourmix-system package.box`
     - `$ vagrant init fourmix-system`

1. 新しく作成されたVagrantfileを編集。(Vagrantfile.exampleを参考に同じ場所をコメントアウト)
     -  `40行目：　config.vm.synced_folder　"C:\ fourmix-systemが置いてある場所", "/var/www/html"`

1. vagrant up する。

1. gitからローカルにclone。
     -  `C:\Users\ユーザ名\Documents\fourmix-system\source`

1. ターミナルを開き、`$ /var/www/html/fourmix-system` へ移動する。

1.  composerのインストール、完了するまで待つ。
     -  `$ composer install` 

1. .env.example をコピーし、.envファイルを作成、編集。
     -  `$ cp .env.example .env`