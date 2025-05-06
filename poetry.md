# プロジェクト配下に.venvディレクトリを作る
2025/05/04

poetryは内部的にvirtualenvを使用しており、poetryで作られる仮想環境は、デフォルトでは以下の場所に作成される
- macOS: `~/Library/Caches/pypoetry/virtualenvs`
- Linux: `~/.cache/pypoetry/virtualenvs`
- Windows: `%APPDATA%\pypoetry\virtualenvs`

jupyterを動かす場合などは特に、プロジェクト配下に`.venv`ディレクトリを作った方が管理しやすい。その場合は、以下のコマンドを実行する。
```bash
poetry config virtualenvs.in-project true
```

以下のコマンドで変更されたことを確認できる。
```bash
poetry config --list | grep virtualenvs.in-project
```

特定のPythonバージョンを指定して仮想環境を作成する場合は、以下のようにする。
```bash
poetry env use python3.9
poetry install
```

python3.9にパスが通っていない場合は、以下のようにpython3.9のフルパスを指定する。
```bash
poetry env use /full/path/to/python3.9
poetry install
```