# tkinterとは

PythonでGUIを組み込むことのできるツールキットです  
ツールを使用することによって、PythonスクリプトをGUI形式で実行することができます。

## 基礎
**※Tは大文字、kは小文字です。**
#### ウインドウの作成
```python
import sys           # sysライブラリの読み込み
import Tkinter       # Tkinterライブラリの読み込み

root = Tkinter.Tk()  # アプリのメインウィンドウを作成する(rootは変数のため変更しても問題ありません)
root.mainloop()      # 画面を表示し続けるループ（ボタン操作などのイベントを待つ）
```

#### ウインドウサイズ変更
```python
import sys
import Tkinter

root = Tkinter.Tk()
root.title(u"×××××××")   # ウインドウ名
root.geometry("400x300") # ウインドウサイズ
root.mainloop()          
```


#### ウィジェットの種類
TkinterではGUIの部品のことをウィジェットと呼びます  
- ウィジェットの呼び出し方  
```python
root.ラベル名
```
## ウィジェット一覧（カテゴリ別）

### コンテナ系（枠・レイアウト）
| ウィジェット名 | クラス名 | 概要 |
|----------------|----------|------|
| フレーム | Frame | ウィジェットを格納する枠組みを作る |
| ラベルフレーム | LabelFrame | ラベル付きフレーム |
| ペインウィンドウ | PanedWindow | ペインウィンドウを作る |
<details>
<summary>コード</summary>

---

フレーム

```python
frame = tk.Frame(root, bg="lightblue", bd=2, relief="solid")
frame.pack(padx=10, pady=10, fill="both", expand=True)
```

---

ラベルフレーム

```python
labelframe = tk.LabelFrame(root, text="フレームタイトル", bg="lightyellow", bd=2, relief="solid")
labelframe.pack(padx=10, pady=10, fill="both", expand=True)
```
---
ペイントウインドウ

```python
paned = tk.PanedWindow(root, orient=tk.HORIZONTAL)
paned.pack(fill="both", expand=True)

left = tk.Frame(paned, bg="lightblue")
right = tk.Frame(paned, bg="lightgreen")

paned.add(left)
paned.add(right)
```

</details>

---

### 表示系（テキスト・描画）
| ウィジェット名 | クラス名 | 概要 |
|----------------|----------|------|
| ラベル | Label | 文字列やイメージを表示する |
| メッセージ | Message | 複数行の文字列を表示する |
| キャンバス | Canvas | 図形や描画を行う |
| ビットマップ | Bitmap | ビットマップを表示する |
<details>
<summary>コード</summary>

ラベル

```python
label = tk.Label(root, text="こんにちは")
label.pack()
```

</details>

---

### 入力系（ユーザー入力）
| ウィジェット名 | クラス名 | 概要 |
|----------------|----------|------|
| エントリー | Entry | 1行の文字列の入力と編集 |
| テキスト | Text | 複数行の文字列の入力と編集 |
| スピンボックス | Spinbox | 数値などを選択入力する |

---

### 操作系（ボタン・選択）
| ウィジェット名 | クラス名 | 概要 |
|----------------|----------|------|
| ボタン | Button | ボタンを作る |
| ラジオボタン | Radiobutton | 1つを選択するボタン |
| チェックボタン | Checkbutton | 複数選択可能なボタン |

---

### 選択・リスト系
| ウィジェット名 | クラス名 | 概要 |
|----------------|----------|------|
| リストボックス | Listbox | 一覧から選択する |

---

### 制御・調整系
| ウィジェット名 | クラス名 | 概要 |
|----------------|----------|------|
| スクロールバー | Scrollbar | スクロールを追加する |
| スケール | Scale | 数値をスライドで調整する |

---

### メニュー系
| ウィジェット名 | クラス名 | 概要 |
|----------------|----------|------|
| メニュー | Menu | メニューを作る |
| メニューボタン | Menubutton | メニューを開くボタン |
