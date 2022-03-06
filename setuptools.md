# setuptools

## 概要

* setuptoolsを使うことでpythonコードのパッケージ化ができる
* `setup.py`でsetuptoolsを読み込み実行する
* `setup.py`の内容は`setup.cfg`にリレーションしてコンフィグ形式で記述することもできる
* `setup.py`でパッケージ化を行う際には必要なモジュールのインストール、pythonバージョンの確認、エントリポイントの設定、各種メタデータの設定ができる
* `setup.py`のライブラリにはパッケージインストール、パッケージの圧縮ファイルのダウンロードなど用途に合わせた様々なリリース方式を適用できる

### インストール

```shell
% apt update && apt install -y python-setuptools
```

## 使い方

`setup.py`を記述する。(`setup.cfg`での記載も可能だが今は割愛)

```python
import setuptools

with open('requirements.txt') as requirements_file:
    install_requirements = requirements_file.read().splitlines()

with open("README.md", "r", encoding="utf-8") as fh:
    long_description = fh.read()

setuptools.setup(
    name="example-package-YOUR-USERNAME-HERE",
    version="0.0.1",
    author="Example Author",
    author_email="author@example.com",
    description="A small example package",
    long_description=long_description,
    long_description_content_type="text/markdown",
    url="https://github.com/pypa/sampleproject",
    project_urls={
        "Bug Tracker": "https://github.com/pypa/sampleproject/issues",
    },
    package_dir={"": "src"},
    packages=setuptools.find_packages(where="src"),
    python_requires=">=3.6",
    install_requires=install_requirements,
    entry_points={
        "console_scripts": [
            "<name> = [<package>.[<subpackage>.]]<module>[:<object>.<object>]",
        ]
    },
    classifiers=[
        "Programming Language :: Python :: 3",
        "License :: OSI Approved :: MIT License",
        "Operating System :: OS Independent",
    ]
)
```

`setup.py`を実行してインストールを行う

* `sudo`をつけてインストールを行うと、`/usr/local/bin/`にパッケージがインストールされる。
* `sudo`をつけない場合はユーザインストールになるため、ユーザディレクトリにパッケージがインストールされる。

```shell
# ビルドチェック
% python3 setup.py check
# ビルド
% python3 setup.py build
# 通常インストール
% python3 setup.py install
# 通常アンインストール(アンインストールコマンドはない、pip3 uninstall ${パッケージ名}で消えるかも)
% python setup.py install --record files.txt
% cat files.txt | xargs rm -rf
# 開発者用インストール
# .egg-linkが生成されプロジェクトディレクトリとのリンクが貼られる。プログラムの変更がパッケージにも反映される。
% python3 setup.py develop
# 開発者用アンインストール
% python3 setup.py develop -u
```

`setup.py`ではインストール以外にも、圧縮パッケージの生成をすることもできる。

```shell
% python3 setup.py bdist # ビルド済みのファイルを配布 (whl)
% python3 setup.py sdist # ソースコードを配布 (tar.gz)
% sudo pip install dist/myapp-0.0.1.tar.gz # 上記をインストールもできる(sudo python3 setup.py install相当)
```

## Links

* <https://packaging.python.org/en/latest/tutorials/packaging-projects/#creating-setup-py>
* <https://techblog.asahi-net.co.jp/entry/2018/06/15/162951>
* <https://blog.n-t.jp/tech/python-wheel-bdist-sdist-pip/>
* <https://qiita.com/pn11/items/b093db4afec335a17449>
* <https://www.nooozui.com/entry/20191117/1574002134>
* <https://qtatsu.hatenablog.com/entry/2021/01/03/171032>
* <https://dev.classmethod.jp/articles/pip-install-via-github-command/>
* <https://setuptools.pypa.io/en/latest/userguide/quickstart.html#automatic-package-discovery>
* <https://setuptools.pypa.io/en/latest/userguide/entry_point.html>
* <https://setuptools.pypa.io/en/latest/pkg_resources.html#entry-points>
* <https://setuptools.pypa.io/en/latest/userguide/declarative_config.html>
