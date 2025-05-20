# PowerShellでコマンドのパスを確認したいときはwhereに.exeをつける
2025/05/06

Linuxでは`which`コマンドを使うが、Windowsでは`where`コマンドを使う。

Linuxの場合
```
$ which python3
/usr/bin/python3
```

Windows（コマンドプロンプト）の場合
```
C:\Users\username> where python
C:\Users\username\AppData\Local\Programs\Python\Python39\python.exe
C:\Users\username\AppData\Local\Microsoft\WindowsApps\python.exe
```

しかし、PowerShellでは`where`コマンドは`where.exe`を使う必要がある。
```
PS C:\Users\username> where.exe python
C:\Users\username\AppData\Local\Programs\Python\Python39\python.exe
C:\Users\username\AppData\Local\Microsoft\WindowsApps\python.exe
```

何故かというと、PowerShellの`where`コマンドは`Where-Object`のエイリアスであるため。

PowerShellはコマンドプロンプトとは異なり、オブジェクトを受け渡すことができる。`Where-Object`は以下のようにパイプラインから受け取ったオブジェクトのフィルタリングに使用される。

基本的な構文は以下のようになる。
```powershell
コマンドレット | Where-Object { <条件式> }
```

エイリアスを使うと、以下のように書くこともできる。
```powershell
コマンドレット | where { <条件式> }
コマンドレット | ? { <条件式> }
```

例えば、以下のようにして、`Get-Process`コマンドレットで取得したプロセスの中から、`Name`プロパティが`python`であるものだけをフィルタリングすることができる。
```powershell
Get-Process | Where-Object { $_.Name -eq 'python' }
```

# コマンドプロンプトからPowerShellを起動する
2022/10/05

例えば、文字数カウントをしたい場合

メモ帳などで以下のコマンドを入力し、「名前を付けて保存」からファイル名を「count.cmd」にして「C:\Users\<ユーザー名>」フォルダに保存
```
@echo off 
powershell -command "gcb | measure -Character" 
pause
```

文字数をカウントしたい文章をクリップボードにコピーした状態で「Windowsキー+Rキー」の同時押しで「ファイル名を指定して実行」を呼び出し、「count」と入力してEnterキーを押せばコマンドプロンプトが開いて文字数をカウントしてくれる。