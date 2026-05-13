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

| ウィジェット名   | クラス名    | 概要                               |
| ---------------- | ----------- | ---------------------------------- |
| フレーム         | Frame       | ウィジェットを格納する枠組みを作る |
| ラベルフレーム   | LabelFrame  | ラベル付きフレーム                 |
| ペインウィンドウ | PanedWindow | ペインウィンドウを作る             |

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

| ウィジェット名 | クラス名 | 概要                       |
| -------------- | -------- | -------------------------- |
| ラベル         | Label    | 文字列やイメージを表示する |
| メッセージ     | Message  | 複数行の文字列を表示する   |
| キャンバス     | Canvas   | 図形や描画を行う           |
| ビットマップ   | Bitmap   | ビットマップを表示する     |

<details>
<summary>コード</summary>

## ラベル

```python
label = tk.Label(root, text="こんにちは")
label.pack()
```

---

メッセージ

```python
msg = tk.Message(root, text="長い文章を表示するウィジェット", width=200)
msg.pack()
```

---

ビットマップ

```python
label = tk.Label(root, bitmap="info")
label.pack()
```

---

</details>

---

### 入力系（ユーザー入力）

| ウィジェット名 | クラス名 | 概要                       |
| -------------- | -------- | -------------------------- |
| エントリー     | Entry    | 1行の文字列の入力と編集    |
| テキスト       | Text     | 複数行の文字列の入力と編集 |

<details>
<summary>コード</summary>

エントリー

```python
entry = tk.Entry(root)
entry.pack()

```

---

テキスト

```python
text = tk.Text(テキスト)
text.pack()
```

</details>

---

### 操作系（ボタン・選択）

| ウィジェット名 | クラス名    | 概要                 |
| -------------- | ----------- | -------------------- |
| ボタン         | Button      | ボタンを作る         |
| ラジオボタン   | Radiobutton | 1つを選択するボタン  |
| チェックボタン | Checkbutton | 複数選択可能なボタン |

<details>
<summary>コード</summary>

ボタン

```python
button = tk.Button(root, text="クリック", command=on_click)
button.pack()
```

---

ラジオボタン

```python
var = tk.StringVar()

r1 = tk.Radiobutton(root, text="A", variable=var, value="A")
r2 = tk.Radiobutton(root, text="B", variable=var, value="B")

r1.pack()
r2.pack()
```

---

チェックボタン

```python
# 各チェックボタンの状態を保持する変数
var1 = tk.BooleanVar()
var2 = tk.BooleanVar()
var3 = tk.BooleanVar()

# チェックボタンの作成
tk.Checkbutton(root, text="A", variable=var1).pack()
tk.Checkbutton(root, text="B", variable=var2).pack()
tk.Checkbutton(root, text="C", variable=var3).pack()

def show_values():
    print("項目A:", var1.get())
    print("項目B:", var2.get())
    print("項目C:", var3.get())

# 確認ボタン
tk.Button(root, text="確認", command=show_values).pack()

```

</details>

---

### 選択・リスト系

| ウィジェット名 | クラス名 | 概要             |
| -------------- | -------- | ---------------- |
| リストボックス | Listbox  | 一覧から選択する |

<details>
<summary>コード</summary>

リストボックス

```python
listbox = tk.Listbox(root, selectmode=tk.MULTIPLE)

items = ["A", "B", "C", "D"]
for item in items:
    listbox.insert(tk.END, item)

listbox.pack()

def show_selection():
    selected = [listbox.get(i) for i in listbox.curselection()]
    print(selected)

tk.Button(root, text="確認", command=show_selection).pack()

```

リストボックス　selectmode一覧

- 単一選択：`tk.SINGLE`
- 複数選択：`tk.MULTIPLE`
- 一つ選択(マウス選択)：`tk.BROWSE`
- Shift/Ctrlで複数選択：`tk.EXTENDED`

</details>

---

### 制御・調整系

| ウィジェット名 | クラス名  | 概要                     |
| -------------- | --------- | ------------------------ |
| スクロールバー | Scrollbar | スクロールを追加する     |
| スケール       | Scale     | 数値をスライドで調整する |

<details>
<summary>コード</summary>

スクロールバー

```python
scrollbar = tk.Scrollbar(root)
listbox = tk.Listbox(root, yscrollcommand=scrollbar.set)
scrollbar.config(command=listbox.yview)

for i in range(30):
    listbox.insert(tk.END, f"項目{i}")

listbox.pack(side=tk.LEFT, fill=tk.BOTH)
scrollbar.pack(side=tk.RIGHT, fill=tk.Y)
```

---

スケール

```python
# 値を保持する変数
var = tk.IntVar()

# スケール作成
scale = tk.Scale(root, from_=0, to=100, orient=tk.HORIZONTAL, variable=var)
scale.pack()

# 値確認
def show_value():
    print(var.get())

tk.Button(root, text="確認", command=show_value).pack()

```

スケール向き(orient)一覧

- 横向き：`tk.HORIZONTAL`
- 縦向き：`tk.VERTICAL `

</details>

---

### メニュー系

| ウィジェット名 | クラス名   | 概要                 |
| -------------- | ---------- | -------------------- |
| メニュー       | Menu       | メニューを作る       |
| メニューボタン | Menubutton | メニューを開くボタン |

<details>
<summary>コード</summary>
メニュー

```python
# メニューバー作成
menubar = tk.Menu(root)

# メニュー（ファイル）
file_menu = tk.Menu(menubar, tearoff=0)
file_menu.add_command(label="新規")
file_menu.add_command(label="開く")
file_menu.add_separator()
file_menu.add_command(label="終了", command=root.quit)

# メニューバーに追加
menubar.add_cascade(label="ファイル", menu=file_menu)

# ウィンドウに設定
root.config(menu=menubar)

```

---

メニューボタン

```python
# メニューボタン作成
menubutton = tk.Menubutton(root, text="選択", relief=tk.RAISED)

# メニュー作成
menu = tk.Menu(menubutton, tearoff=0)

menu.add_command(label="項目A")
menu.add_command(label="項目B")
menu.add_command(label="項目C")

# メニューボタンに設定
menubutton.config(menu=menu)

menubutton.pack()
```

</details>

---
