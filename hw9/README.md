# hello-pkg-111210511

一個已發布至 PyPI 的 Python 練習套件，提供基本的客製化打招呼功能，並透過 GitHub Actions（Trusted Publishing）實現自動化打包與發布。

## 套件資訊

| 項目 | 內容 |
| :--- | :--- |
| PyPI 套件名稱 | `hello-pkg-111210511` |
| Python 匯入名稱 | `hello_pkg` |
| 目前版本 | `0.1.0` |
| Python 版本需求 | `>= 3.8` |
| PyPI 頁面 | https://pypi.org/project/hello-pkg-111210511/ |
| 原始碼位置 | https://github.com/111210511/se/tree/main/hw9 |

## 安裝方式

```bash
pip install hello-pkg-111210511
```

## 功能介紹

### `say_hello(name: str = "World") -> str`

根據傳入的名稱回傳一句打招呼文字；若未指定名稱，預設向 `World` 打招呼。

* **參數 `name`**（`str`，選填）：要打招呼的對象名稱，預設值為 `"World"`。
* **回傳值**（`str`）：格式為 `"Hello, {name}! This is 111210511's package."` 的問候字串。

## 使用範例

```python
from hello_pkg import say_hello

# 使用預設參數
print(say_hello())
# 輸出：Hello, World! This is 111210511's package.

# 傳入自訂名稱
print(say_hello("老師"))
# 輸出：Hello, 老師! This is 111210511's package.
```

## 專案結構與自動化發布

```text
se/
├── .github/
│   └── workflows/
│       └── publish.yml          # GitHub Actions 自動打包與發布腳本
└── hw9/
    ├── pyproject.toml           # 套件設定檔（hatchling）
    ├── README.md                # 套件說明文件
    └── src/
        └── hello_pkg/
            └── __init__.py      # 主程式碼（say_hello 函式）
```

透過 GitHub Actions 的 `Publish to PyPI` 工作流程手動觸發（`workflow_dispatch`），自動將 `hw9` 資料夾內的套件打包，並以 PyPI Trusted Publishing（OIDC，無須手動管理 Token）上傳至 PyPI。
