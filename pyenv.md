# pyenv

## 概要

* pyenvはpythonのバージョン管理/切り替えを安易に行えるツール
* ディレクトリ毎にpythonの実行バージョンを同的に切り替えることができる

### インストール

```shell
# 依存パッケージ
% sudo apt install -y \
  gcc make build-essential libssl-dev \
  libffi-dev zlib1g-dev libbz2-dev libreadline-dev libsqlite3-dev \
  wget curl llvm libncurses5-dev xz-utils tk-dev libxml2-dev \
  libxmlsec1-dev liblzma-dev
# ユーザインストール
% git clone https://github.com/pyenv/pyenv.git ~/.pyenv
# pathを通す
% export PYENV_ROOT="$HOME/.pyenv" >> ~/.zshrc
% export PATH="$PYENV_ROOT/bin:$PATH" ~/.zshrc
% eval "$(pyenv init --path)" ~/.zshrc
% eval "$(pyenv init -)" ~/.zshrc
```

## 使い方

* `pyenv local ${version}`を実行する同ディレクトリにバージョン名を記載した`.python-version`が生成される

```shell
% pyenv install --list # インストール可能なバージョン
% pyenv install 3.6.9 # インストール
% pyenv uninstall 3.6.9 #アンインストール
% pyenv global # global(local指定されてない場所)での動作バージョンを確認
% pyenv global 3.6.9 # global(local指定されてない場所)での動作バージョンを指定 
% pyenv global 3.6.9 --unset # global(local指定されてない場所)での動作バージョンを削除 
% pyenv local # local(指定場所)での動作バージョンを確認
% pyenv local 3.6.9 # local(指定場所)での動作バージョンを指定、対象ディレクトリで実行 
% pyenv local 3.6.9 --unset # local(指定場所)での動作バージョンを削除、対象ディレクトリで実行 
% python --version # pythonのバージョンを確認
```

## Links

* <https://www.mathpython.com/ja/ubuntu-python/>
* <https://github.com/pyenv/pyenv-installer>
* <https://laboradian.com/usage-of-pyenv/>
* <https://zenn.dev/neruo/articles/install-pyenv-on-ubuntu>
* <https://qiita.com/mogom625/items/b1b673f530a05ec6b423>
* <https://www.wakuwakubank.com/posts/255-python-pipenv-pyenv/>
