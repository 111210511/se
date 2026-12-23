# 從 LLM API 到 Agent：三軌自學與實作指南

單靠閱讀教學文章或背名詞，很容易陷入「看懂的錯覺」。這份指南整理了三種互補的學習方法——**寫書、AI 對話、寫程式**——分別對應不同階段的卡點，並組成一個可持續迭代的螺旋閉環。

```text
  都不懂，一片空白            知道卡在哪、會提問            想摸到真實系統邊界
 ┌───────────────┐          ┌────────────────┐          ┌─────────────────┐
 │  1. 寫書法     │ ──盲區──▶ │  2. AI 對話法   │ ──假設──▶ │  3. 寫程式法     │
 │ (建立知識地圖)  │          │ (追問與拆穿黑盒) │          │ (執行與除錯驗證) │
 └───────────────┘          └────────────────┘          └─────────────────┘
         ▲                                                        │
         └────────── 把跑出來的錯誤、JSON 與設計取捨寫回書裡 ──────────┘
```

## 建議專案結構

把三種方法的產出放在同一個資料夾，方便版本控管與回顧：

```text
llm-to-agent-selfstudy/
├── README.md          # 本指南與學習進度總覽
├── book/              # 方法一：自己寫的小書（01_api.md ~ 08_evals.md + appendix.md）
├── dialogues/         # 方法二：精選 AI 追問紀錄與 Q&A 知識沉澱表
├── labs/              # 方法三：lab0_raw_http.py ~ lab6_framework_compare.py
│   └── eval_cases.json
└── logs/              # 實際跑出來的 trace.jsonl 與踩坑紀錄
```

---

## 一、寫書法（當你都不懂的時候）

**正因為不懂，才需要寫書。** 當你必須把概念寫成「連三個月前的自己都看得懂」的文字，任何模糊跳步、因果倒置或偷渡術語的地方都會立刻暴露出來。

### 1. 操作 4 步驟

1. **先盤點名詞與先修依賴，不急著寫內文**
   列一張草稿清單（Token、Context Window、HTTP POST、無狀態、`messages`、JSON Schema、Tool Calling、`tool_call_id`、ReAct 迴圈、RAG、Guardrails、MCP），強制標出「**不懂 A 就看不懂 B**」的順序，避免一開始就誤闖進複雜框架。
2. **先定精簡骨架（目錄即地圖）**
   控制在一本「8 章 + 附錄」的小書，每章 800～1,500 字，每一章只專注回答一個核心問題：

   | 章節 | 暫定標題 | 本章唯一要解答的核心問題 |
   | :--- | :--- | :--- |
   | 第 1 章 | 只會預測下一個字的無狀態大腦 | LLM API 一次 HTTP 請求送進去與吐出來長什麼樣？為什麼它會「失憶」？ |
   | 第 2 章 | 偽裝記憶：對話狀態與視窗預算 | 既然 API 無狀態，Chatbot 怎麼「記得」對話？Token 爆掉怎麼辦？ |
   | 第 3 章 | 讓程式讀得懂：結構化輸出 | 為什麼自然語言不能直接接程式邏輯？怎麼逼模型吐出可驗證的 JSON？ |
   | 第 4 章 | 裝上手腳：Tool Calling 協定 | 模型有沒有自己執行函式？`tools` 說明書與 `tool_call_id` 怎麼配對？ |
   | 第 5 章 | 裝上迴圈：ReAct 與 Agent 本質 | 單次呼叫工具與 Agent 差在哪？`while` 迴圈何時繼續、何時停止？ |
   | 第 6 章 | 外部知識與記憶：RAG 就是工具 | 文件塞不進視窗怎麼辦？為什麼常把檢索做成一個 Tool？ |
   | 第 7 章 | 上線必補的防護罩：安全與失控 | 死迴圈、Prompt Injection、誤刪檔案怎麼防？為什麼要有人工確認？ |
   | 第 8 章 | 從手寫走向架構：工作流、MCP 與評測 | 什麼時候**不要**用 Agent？框架、MCP 與 Evals 各自解決什麼問題？ |
   | 附錄 | 錯誤碼字典與實作紀錄 | 收錄寫程式時實際撞到的所有報錯與修正前後對照 |

3. **套用「單章寫作模板」，把空白變成學習目標**
   每寫一章都使用以下結構；填不出來的地方，就是接下來要丟給「AI 對話」或「寫程式」驗證的具體題目：

   ```markdown
   # 第 X 章：<章節標題>

   ## 1. 本章要解決的真實問題
   （如果沒有這個機制，系統會發生什麼災難？舉一個具體場景）

   ## 2. 一句話直覺比喻 + 這個比喻的極限
   （比喻能幫助理解，但必須寫明「哪裡跟真實世界不一樣」）

   ## 3. 底層原理與完整資料流
   （用 ASCII 圖畫出資料怎麼流動，並附上真實 JSON 結構）

   ## 4. 最小可執行範例
   （貼一段你自己親手跑通、不超過 40 行的程式碼與輸出結果）

   ## 5. 我原本的誤解 vs. 實際真相
   （記錄最容易搞錯的地方，例如「我原本以為模型自己會跑 Python」）

   ## 6. 故障現場（至少寫 1 個踩坑紀錄）
   （如果少傳一個欄位或格式錯了，系統會吐出什麼錯誤？）

   ## 7. 待追問與待驗證清單
   - [ ] 還沒完全搞懂的點（丟進方法二：AI 對話）
   - [ ] 還沒親手測過的邊界條件（丟進方法三：寫程式）
   ```

4. **做「反偷渡審查」**
   每寫完一章逐句檢查：只要出現「透過……機制調度」「底層會自動處理」這類**無法展開成具體步驟或 JSON 的漂亮句子**，一律標記為 `TODO: 未展開`，絕不假裝懂了。

### 2. 用 AI 幫你「搭鷹架」，不是代寫

* **建立概念依賴圖：**
  > 「我想寫一本從 LLM API 到 Agent 的入門小書給完全沒碰過的新手看。請列出 15 個最核心的概念，標註彼此的先修依賴關係（例如 A → B），並告訴我哪 3 個概念最容易被初學者跳過、但其實不先懂後面一定會卡住。」
* **嚴格審查自己的草稿：**
  > 「這是我自己寫的第 4 章草稿。請你當一位嚴格的技術編輯，**不要幫我重寫**，只列出：(1) 我哪裡用了模糊字眼蒙混過去、(2) 哪些因果跳步了、(3) 有哪個技術事實寫錯、(4) 新手讀完這裡最可能產生的 2 個誤解。」

### 3. 常見踩坑

* **直接複製 AI 生成的章節**：版面漂亮但大腦沒運轉。**鐵律：每句話至少用自己的口語重寫過一次。**
* **太早沉迷排版工具**：前期用純 Markdown 就夠，完成第 1～5 章後再考慮放上 GitHub Pages 展示。
* **只寫「是什麼」，沒寫「壞掉會怎樣」**：真正讓人記住一個協定的，永遠是它的失敗模式。

---

## 二、AI 對話法（當你知道怎麼問的時候）

寫完草稿發現疑問後，就把 AI 當成 **「資深架構師 ＋ 嚴格口試官」**，而不是代寫工具。

### 1. 五種提問層次

| 提問層次 | 平庸問法（收穫低） | 高密度問法（收穫高） |
| :--- | :--- | :--- |
| **1. 協定與資料流層** | 什麼是 Tool Calling？ | 請用同一個查詢訂單範例，完整列出第 1～4 輪 API 呼叫時，`messages` 陣列**每一輪實際長什麼樣子**，標出每輪新增了哪幾則訊息與欄位。 |
| **2. 邊界與反例層** | 怎麼避免出錯？ | 如果我在回傳工具結果時，故意刪掉前一則 `assistant` 的 `tool_calls` 訊息，或改錯 `tool_call_id`，伺服器端協定層為什麼必須拒絕我？ |
| **3. 第一性原理／取捨** | 為什麼要這樣設計？ | 為什麼主流 API 不讓模型伺服器直接執行我的查詢函式，而是把 `arguments` 傳回我的電腦執行？請從**安全、網路邊界、權限、狀態**四個角度拆解取捨。 |
| **4. 拆解比喻極限** | 可以用比喻解釋嗎？ | 你把 LLM 比喻成「大腦」、Tool 比喻成「手腳」。請告訴我這個比喻在**哪 3 個真實情況下會徹底失效**，甚至害人寫錯程式？ |
| **5. 反向考問診斷** | 還有什麼要學？ | 我來用自己的話解釋 ReAct 迴圈，你不要稱讚我，直接抓出我邏輯裡的漏洞，並出 2 題**會考倒只背名詞的人**的情境題考我。 |

### 2. 四輪追問示範：把 Tool Calling 黑盒問穿

1. **第 1 輪（要求展開 Wire Format）：**
   問：`arguments` 為什麼是包成字串的 JSON，而不是直接給 JSON 物件？
   *收穫：支援串流（streaming）逐字拼接；若模型吐壞一半，自己的程式可以用 `try/except json.loads()` 攔截並要求重試，避免整包 HTTP 解析失敗。*
2. **第 2 輪（追問並行呼叫邊界）：**
   問：一次要求查兩個城市天氣時，`tool_calls` 會有一筆還是兩筆？回傳 `role: "tool"` 順序可否對調？少回一筆會怎樣？
   *收穫：支援 parallel tool calling 時可能回傳多筆不同 `id`；配對依賴 `tool_call_id`，漏回任一筆通常會違反協定狀態機並在下次請求報錯。*
3. **第 3 輪（轉向架構取捨）：**
   問：若有 50 個工具全塞進 `tools` 會發生什麼事？實務怎麼解？
   *收穫：Schema 會吃爆 Input Token 並分散模型選工具的注意力；實務解法包括工具分群（Router）、動態檢索工具定義或拆成 Sub-Agent。*
4. **第 4 輪（角色反轉口試）：**
   自己總結一遍給 AI 挑錯，並請它出題考「工具執行失敗時該回傳錯誤字串還是直接 `raise Exception`」。

### 3. 防幻覺與知識沉澱紀律

* **強制分類回答**：在複雜問題結尾加上——「請把回答分成 **(A) 協定硬性規定**、**(B) 各家 API 差異／慣例**、**(C) 你的工程經驗建議**」。
* **把 AI 說法當作待驗證假設**：欄位名稱、SDK 寫法與錯誤訊息，一律留到寫程式實測或查官方文件才算定案。
* **維護 Q&A 知識沉澱表**（放在 `dialogues/`）：

  | 日期 | 追問的問題 | 原本的錯誤想像 | 驗證後的結論 | 回填位置 |
  | :--- | :--- | :--- | :--- | :--- |
  | 2026-12-23 | 為什麼 `arguments` 是字串？ | 以為只是 API 設計繁瑣 | 支援串流拼接與局部解析失敗容錯 | 第 4 章 + `execute_tool` |

---

## 三、寫程式法（當你想實際執行，了解系統實作的時候）

**黃金原則：前 6 關（Labs 0 → 5）嚴禁使用任何 Agent 框架。** 先用 Python 標準庫親手造一次輪子，最後再去讀框架原始碼，才會看懂每層抽象幫你省下了什麼。

### 1. 七個遞進式實作關卡

每一關都必須完成「故意弄壞它（Break-it）」實驗——親眼看一次報錯，比背十遍規則有用。

| 關卡 | 親手實作什麼 | 核心解鎖概念 | 必做的「故意弄壞」實驗 |
| :--- | :--- | :--- | :--- |
| **Lab 0** | 單一 HTTP POST 呼叫腳本（印出完整 Raw Request / Response JSON） | Headers、Auth、Token 計數、`finish_reason`、無狀態 | 把 `max_tokens` 設成 `15`，觀察 `finish_reason` 從 `"stop"` 變成 `"length"` |
| **Lab 1** | 終端機多輪 Chatbot + 滑動視窗裁剪器 | `messages` 整包重送、Token 成本成長、記憶壓縮 | 每輪印出 `input_tokens` 觀察歷史疊加；再只留最近 2 輪，測試何時「忘記」名字 |
| **Lab 2** | 結構化輸出解析器 + Schema 驗證與自動重試（最多 2 次） | JSON 解析脆弱性、型別檢查、Self-Correction Retry | 故意誘發模型多輸出 Markdown 程式碼圍欄或少一個必填欄位，觀察程式捕捉錯誤並塞回 `messages` 請它自修 |
| **Lab 3** | 單輪 Tool Calling（2 個工具：查假資料、計算機） | JSON Schema 描述品質、字串 `arguments` 解析、`tool_call_id` | 回傳 `role: "tool"` 時故意漏掉前一則 `assistant.tool_calls` 或改壞 `tool_call_id`，記錄真實報錯 |
| **Lab 4** | 多步驟 ReAct Agent 迴圈 + Human-in-the-Loop | `for step in range(max_steps)`、Parallel Tool Calls、例外轉 Observation、危險操作 `y/n` 確認 | 讓工具拋出 `ZeroDivisionError` 或回傳「查無單號」，確認程式不 crash 而是交回模型改參數重試 |
| **Lab 5** | 工具化真實專案 + 簡易搜尋 RAG + Trace JSONL + 10 題 Eval | 上下文膨脹與截斷、可觀測性（Tracing）、熔斷器、自動化評測 | 塞入 20,000 字假回傳觀察 Token 暴增後補上截斷／分頁；寫必敗查詢驗證熔斷器確實停機 |
| **Lab 6** | 狀態持久化（SQLite / JSON）或極簡 stdio MCP Server → 再對照主流框架 | Checkpoint 斷點續跑、標準化工具協定、框架抽象價值 | 比較手寫約 150 行與框架的寫法，寫下各自適用場景與取捨 |

> **實作題目建議：** 在 **Lab 5** 可以直接把自己現有的小工具包成 Tool——例如將 `CleanBox` 的「掃描、正式整理、還原」三個函式接進 Agent 迴圈，並強制為「正式整理搬移」加上 `y/n` 人工確認，就是一個能實際操作的完整專案。

### 2. Lab 5 必備的三個系統級零件（Python 標準庫）

以下三個模組直接兼容 Python 3.8+，接進你的 Agent 迴圈即可從 Demo 邁向可觀測、可控的系統：

```python
import hashlib
import json
import time
from datetime import datetime
from pathlib import Path
from typing import Any, Callable, Dict, List, Optional


class AgentTracer:
    """1. 可觀測性：把每一步 LLM 決策、工具呼叫與耗時寫成 JSONL 軌跡檔。"""
    def __init__(self, log_path: str = "trace.jsonl") -> None:
        self.log_path = Path(log_path)
        self.run_id = datetime.now().strftime("%Y%m%d_%H%M%S_%f")

    def log(self, step: int, event: str, **payload: Any) -> None:
        record = {
            "run_id": self.run_id,
            "ts": datetime.now().isoformat(timespec="milliseconds"),
            "step": step,
            "event": event,
            **payload,
        }
        with self.log_path.open("a", encoding="utf-8") as f:
            f.write(json.dumps(record, ensure_ascii=False) + "\n")


class LoopGuard:
    """2. 熔斷器：偵測 Agent 用相同參數反覆呼叫失敗工具的死迴圈。"""
    def __init__(self, max_repeat: int = 2) -> None:
        self.max_repeat = max_repeat
        self.last_sig: Optional[str] = None
        self.repeat_count: int = 0

    def check(self, fn_name: str, raw_args: str, is_error: bool) -> bool:
        """回傳 True 代表應立即中斷迴圈，或提示模型強制換策略。"""
        if not is_error:
            self.last_sig = None
            self.repeat_count = 0
            return False
        norm_args = raw_args
        try:
            # 排除空白與 key 順序差異，避免相同語意參數繞過偵測
            norm_args = json.dumps(json.loads(raw_args), sort_keys=True, ensure_ascii=False)
        except Exception:
            pass
        sig = hashlib.sha256(f"{fn_name}:{norm_args}".encode("utf-8")).hexdigest()
        if sig == self.last_sig:
            self.repeat_count += 1
        else:
            self.last_sig = sig
            self.repeat_count = 1
        return self.repeat_count >= self.max_repeat


def run_eval_suite(
    cases: List[Dict[str, Any]],
    agent_fn: Callable[[str], Dict[str, Any]],
) -> Dict[str, Any]:
    """
    3. 自動化評測（Evals）：每次改 Prompt 或換模型都重跑同一批考題。
      case 格式：{"query": "...", "expected_tools": [...], "must_contain": [...]}
      agent_fn(query) 需回傳：{"answer": "...", "tools_used": [...], "steps": int}
    """
    passed = 0
    details = []
    for i, c in enumerate(cases, 1):
        t0 = time.perf_counter()
        out = agent_fn(c["query"])
        elapsed_ms = round((time.perf_counter() - t0) * 1000, 1)

        tools_ok = set(c.get("expected_tools", [])).issubset(set(out.get("tools_used", [])))
        text_ok = all(tok in out.get("answer", "") for tok in c.get("must_contain", []))
        ok = tools_ok and text_ok
        if ok:
            passed += 1
        details.append({
            "case": i,
            "ok": ok,
            "tools_ok": tools_ok,
            "text_ok": text_ok,
            "steps": out.get("steps", 0),
            "elapsed_ms": elapsed_ms,
        })
    return {
        "total": len(cases),
        "passed": passed,
        "pass_rate": f"{(passed / len(cases) * 100):.1f}%" if cases else "0.0%",
        "details": details,
    }
```

**接到迴圈裡的三個掛載點：**
* 每次呼叫 LLM 後：`tracer.log(step, "llm_call", finish_reason=..., tokens=...)`
* 每次工具執行後：依回傳值判定 `is_error`，記錄 `tracer.log(step, "tool_result", name=fn_name, ok=not is_error, ms=...)`，並用 `if guard.check(fn_name, fn_args, is_error): break` 防止無限重試。
* 每次修改工具描述或 `system_prompt` 後：重跑 `run_eval_suite(...)`，用實際通過率而非主觀感覺驗證改進是否有效。

---

## 四、4 週自學排程

| 週次 | 寫書（建構地圖） | AI 對話（拆穿黑盒） | 寫程式（驗證實作） |
| :--- | :--- | :--- | :--- |
| **第 1 週** | 盤點名詞依賴圖，寫第 1～2 章 | 追問無狀態、Token 計費、`temperature` 與摘要壓縮取捨 | 跑通 **Lab 0 & Lab 1**，把真實 Request/Response JSON 貼進第 1 章 |
| **第 2 週** | 寫第 3～4 章（結構化輸出與 Tool Calling） | 追問 `arguments` 為何是字串、平行呼叫與 Schema 設計原則 | 跑通 **Lab 2 & Lab 3**，故意做漏 `assistant` 訊息的報錯實驗 |
| **第 3 週** | 寫第 5～6 章（ReAct 迴圈與 RAG） | 用自己的話講一遍迴圈讓 AI 抓漏洞；討論何時把 RAG 當工具 | 跑通 **Lab 4**（接入自己的工具，補上 `y/n` 確認與 `LoopGuard`） |
| **第 4 週** | 寫第 7～8 章與附錄報錯字典 | 討論 Prompt Injection 防護、Workflow vs. Agent 取捨與 MCP | 跑通 **Lab 5 & Lab 6**（加上 `AgentTracer` 與 10 題 Eval，再對照框架） |

---

## 五、結業驗收清單（不開 AI、不翻筆記）

- [ ] 能在白紙上畫出完整 4 步驟 Tool Calling 時序圖，並準確寫出 `assistant.tool_calls` 與 `role: "tool"` 靠什麼欄位配對。
- [ ] 能說明為何光靠 System Prompt 寫「不要聽信惡意指令」防不住間接 Prompt Injection，必須從架構層限制權限並加入人工確認。
- [ ] 面對固定流程任務（例如每天把 CSV 轉 JSON 寄出），能解釋為何該用一般程式／Workflow，而非交給 Agent 自行推理。
- [ ] 程式出錯時，能在 1 分鐘內透過 `trace.jsonl` 判斷問題屬於「模型選錯工具」「參數 JSON 損壞」或「工具回傳過長／失敗」。
- [ ] 能拿著自己寫的 `book/`，在 10 分鐘內用口語把「LLM API 如何演進成 Agent」講給外行聽懂。
