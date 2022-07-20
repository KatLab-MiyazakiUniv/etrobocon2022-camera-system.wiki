>**Warning**  
>これは草稿です(2022-07-11)。

## 基本方針
- 本リポジトリにおけるPythonのコーディング規約は、[PEP8](https://pep8-ja.readthedocs.io/ja/latest/)を基本とする。
- ソースコードがコーディング規約に準拠しているかの確認は、解析ツール(Linter等)を用いてできる限り機械的に行う。
- **[PEP8](https://pep8-ja.readthedocs.io/ja/latest/)の中で無視する規約、又は規定されていないコーディング規約を導入する際は本ページに[例外](#例外)として記載し、解析ツールへの反映を試みること。**
- 機械的に確認を行えない規約のみ、レビュー時に人手で確認する。
- **機械的に確認できない規約は、本ページに記載すること。**
- 関数の引数や戻り値には、[Type Hints](https://docs.python.org/ja/3.8/library/typing.html)を付けること。

## 例外
### PEP8の中で無視する規約
Coming soon...?

### PEP8に規定されていない規約
Coming soon...?

## 人手で確認しなければいけない規約
Coming soon...?

## おまけ
### 基本的なコーディング規約
>**ToDo**  
>コーディングの際に必要となる最低限の規約をここに書く。
Coming soon...

### Type Hintsの例
>**ToDo**  
>コーディングの際に良く記述するであろうType Hintsの例をここに書く。
Coming soon...

### PEP8のエラーを無視したい場合
無視したい行に、`  # noqa`を追記する。


以下、エラーメッセージとそれを無視するための設定例。
```text
camera_system\camera_interface.py:18:1: E402 module level import not at top of file
make: *** [style] エラー 1
```

```python
import cv2  # noqa
```

#### 行毎に無視することが可能なエラーのリスト

code | sample message
-- | --
E1 | Indentation
E121 (*^) | continuation line under-indented for hanging indent
E122 (^) | continuation line missing indentation or outdented
E124 (^) | closing bracket does not match visual indentation
E125 (^) | continuation line with same indent as next logical line
E126 (*^) | continuation line over-indented for hanging indent
E127 (^) | continuation line over-indented for visual indent
E128 (^) | continuation line under-indented for visual indent
E129 (^) | visually indented line with same indent as next logical line
E131 (^) | continuation line unaligned for hanging indent
  |  
E5 | Line length
E501 (^) | line too long (82 > 79 characters)
  |  
E7 | Statement
E711 (^) | comparison to None should be ‘if cond is None:’
E712 (^) | comparison to True should be ‘if cond is True:’ or ‘if cond:’
E721 (^) | do not compare types, use ‘isinstance()’
  |  
W5 | Line break warning
W505 (*^) | doc line too long (82 > 79 characters)

参考及び引用元: [Introduction — pycodestyle 2.8.0 documentation](https://pycodestyle.pycqa.org/en/latest/intro.html?highlight=noqa#error-codes:~:text=(%5E)%20These%20checks,for%20special%20cases.)
