## 仮想環境
- 作成
  - python -m venv .venv
- 仮想環境への切り替え
  - windows
    - .venv\Scripts\activate.bat
  - linux
    - source .venv/bin/activate
- 仮想環境終了
  - deactivate
- VSCodeで
  - コマンドから、Python: Select Interpreter で仮想環境を指定するか、下記を設定する
  - linux
  ```
  {
      "python.defaultInterpreterPath": "${workspaceFolder}/.venv/bin/python",
      "python.analysis.diagnosticMode": "workspace"
  }
  ```
  - windows
  ```
  {
      "python.defaultInterpreterPath": "${workspaceFolder}/.venv/Scripts/python.exe",
      "python.analysis.diagnosticMode": "workspace"
  }
  ```

## パッケージ
- インストール済みパッケージ確認
  - pip freeze
- パッケージ一括復元
  - pip freeze > requirements.txt
  - pip install -r requirements.txt
- パッケージ一括アンインストール
  - pip freeze > requirements.txt
  - pip uninstall -y -r requirements.txt
- 依存パッケージをスキャンする
  - pipreqs --encoding UTF8 .
  - pipreqsの特定のバージョンでは
    pipreqs.pipreqs --encoding UTF8 .
    とする。
  - ※完全にはスキャンされない

## Python Launcher
- インストールされているpython一覧を確認する
  - py --list
- 規定バージョンでpythonを実行
  - py t.py
- 特定のバージョンでpythonを実行
  - py -3.9 t.py
- デフォルトバージョンを指定する
  - set PY_PYTHON=3.9
- pipを使用する
  - py -m pip install xxxx
- 使用されたpythonを確認するコード
  ```
  import sys
  print(sys.executable)
  ```
