[:us:](https://github.com/ryotako/igor-MRU):jp:
# igor-MRU
Igor Proで「最近使ったエクスペリメント」を管理するための小さなプロシージャです．

このプロシージャは開かれたエクスペリメントファイルのパスを記録します．
Igor Proの標準の「最近使ったエクスペリメント」メニューとの違いは

- 記録できる数が多く，デフォルトでは1000件です．Mac版Igor Pro 6では，1000件の履歴すべてがメニューバーに表示されます．
- パス名を提供する関数があります．それらの関数を使って，履歴を管理するためのより高度な関数を作ることができます．
- パス名は`mru.txt`という名前の外部のファイルに保存されます．このファイルはmru.ipfが置かれているのと同じディレクトリに作成されます．

このプロシージャはIgor Pro内部にウェーブや変数を作成しません．共同研究者にエクスペリメントファイルを渡す際，余分な情報を添付してしまう心配はありません．

## インストール
`mru.ipf`ファイルを`Igor Procedures`ディレクトリにダウンロードしてください.

### 別のインストール方法
`mru.ipf`ファイルを`User Procedures`ディレクトリにダウンロードし，`Igor Procedures`ディレクトリにある別のプロシージャファイルに`#include "mru"`と書いてください．`Igor Procedures`ディレクトリを使う方が簡単ですが，その場合には履歴ファイルの`mru.txt`もまたIgor Proに自動読込みされてしまいます．それが気になる方は，この`User Procedures`ディレクトリを使う方法を試してください．

## 関数

### MRU_Wave()
最近使ったエクスペリメントのパス一覧をテキストウェーブとして返します．
```
// 使用例
Function/WAVE MRU_Grep(pattern)
  String pattern
  
  WAVE/T w = MRU_Wave()
  Extract/T/O w, w, GrepString(w, pattern)
  return w
End
```

### MRU_List()
最近使ったエクスペリメントのパス一覧を`;`区切りのリストとして返します．

### MRU_Open(path)
`path`で指定されるエクスペリメントを開きます．
これは単に，`Execute/P "LOADFILE " + path`を呼び出すだけの関数です．
