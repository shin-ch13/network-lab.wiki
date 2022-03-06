# pipenv

## 概要

* pyenvのモジュール (pyenvが必要)
* pipenvはpythonのバージョンおよびパッケージ管理/実行環境の維持に優れている
* virtualenvと呼ばれる仮想環境で実行されているが、ホストファイルの操作レベル等は変わりない
* Pythonのバージョンおよびパッケージのスペックファイルである`Pipfile`がvirtualenv起動時に生成される
* モジュールをインストールした場合は`Pipfile.lock`がメタ情報として生成される
* `Pipfile`と`Pipfile.lock`を共有することで同じPython実行環境を再現できる

## インストール

```shell
# pip3のインストール
% apt update && apt install -y python3-pip
# pienvのインストール
% pip3 install pipenv
```

## 使い方

```shell
% pyenv local 3.6.9 # local(指定場所)での動作バージョンを指定、対象ディレクトリで実行 
% pipenv --python 3.6.9 # pythonバージョンを指定してvirtualenvの起動
% pipenv shell　# virtualenvへログイン
% exit　# virtualenvからログアウト
% pipenv --rm # virtualenvの削除
% pipenv install pyyaml # virtualenvへモジュールのインストール
% pipenv install --dev pyyaml # virtualenvへモジュールのインストール(開発で使うモジュールとしてタグ付け)
% pipenv uninstall pyyaml # virtualenvへモジュールのインストール
```

## サンプル

```shell
% pyenv local 3.6.9 
% pipenv --python 3.6.9
% pipenv install pyyaml

% cat .python-version
3.6.9
% cat Pipfile
[[source]]
url = "https://pypi.org/simple"
verify_ssl = true
name = "pypi"

[packages]
pyyaml = "*"

[dev-packages]

[requires]
python_version = "3.6"
```

## Links

* <https://doku-pro.com/%E3%80%90python%E3%80%91%E4%BB%AE%E6%83%B3%E7%92%B0%E5%A2%83%E3%81%AE%E4%BD%9C%E3%82%8A%E6%96%B9%E3%80%90venv%E3%80%91%E3%80%90pipenv%E3%80%91/>
* <https://www.wakuwakubank.com/posts/255-python-pipenv-pyenv/>
* <https://www.m3tech.blog/entry/python-packaging#%E3%83%97%E3%83%AD%E3%82%B8%E3%82%A7%E3%82%AF%E3%83%88%E3%81%AB%E5%90%AB%E3%82%81%E3%82%8B%E3%81%B9%E3%81%8D%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB>
