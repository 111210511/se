# 用 AI 與極簡引理庫（minilib / Lean 4 核心）學習形式化數學證明

這份筆記記錄了我搭配 **AI 助理** 與 **極簡定理庫概念**（不依賴龐大的 `Mathlib`，直接從 Lean 4 內建 `Init` 核心與自建小引理起步）學習 Lean 4 的心得，核心聚焦在兩個問題：

1. **我看懂了 Lean 證明什麼？**
2. **為何程式跑過之後，那樣就算「證明完畢」？**

---

## 一、我看懂了 Lean 證明什麼？

傳統寫在紙上的數學證明，給**人類**看，靠的是大家默認的跳步與「顯然易見」；Lean 的數學證明，則是寫給**型別檢查器（Type Checker）**看的程式。

讀完與實作完最小範例後，最重要的三個核心觀念如下：

### 1. 命題即型別，證明即程式（Curry–Howard 同構）

在 Lean 裡，**「寫一個數學定理」跟「寫一個型別正確的函式」是同一件事**：

| 數學世界 | 程式（Lean 4）世界 | 實際範例 |
| :--- | :--- | :--- |
| 命題（Proposition） | 型別（`Prop`） | `P ∧ Q`、`0 + n = n` |
| 已知條件／假設 | 函式參數 | `(h : P ∧ Q)` |
| 證明（Proof） | 符合該型別的「值」或「程式」 | `And.intro h.right h.left` |
| 定理成立 | 該表達式通過型別檢查 | 編譯器零錯誤 |

換句話說，Lean 不是用自然語言「說服」你某件事是真的，而是要求你**真正構造出一個合法的資料物件，塞進這個命題對應的型別裡**。構造不出來（例如想證明 `1 + 1 = 3`），這個型別就是空的，你永遠交不出合法的值。

### 2. 三個逐步看懂的 Lean 4 實例（純核心，零外部依賴）

#### 實例 A：邏輯交換律 —— 看懂「證明就是組裝資料」

```lean
-- Term 模式：直接交出「證明物件」
theorem and_comm_term (P Q : Prop) (h : P ∧ Q) : Q ∧ P :=
  And.intro h.right h.left

-- Tactic 模式：用互動指令一步步把物件組裝出來
theorem and_comm_demo (P Q : Prop) (h : P ∧ Q) : Q ∧ P := by
  constructor
  · exact h.right
  · exact h.left
```

* **Lean 證明了什麼：** 只要拿到任意命題 `P`、`Q` 以及一個 `P ∧ Q` 的證據 `h`，就一定能拆出 `Q`（`h.right`）和 `P`（`h.left`），並重新組裝成 `Q ∧ P`。
* **我原本的誤解 vs. 真相：** 一開始以為 `by constructor` 是在跑某種神祕的自動推論；後來才看懂 **Tactic 只是幫我寫 `And.intro h.right h.left` 這行程式的輔助編輯器**。
* **Proof State（證明狀態）變化：**
  1. 進入 `by` 時，目標是 `⊢ Q ∧ P`。
  2. 執行 `constructor` 後，拆成兩個子目標：`⊢ Q` 與 `⊢ P`。
  3. 兩個 `· exact ...` 分別填入對應的證據後，目標歸零。

#### 實例 B：自然數加法 —— 看懂「定義方向」與「機器不會腦補」

```lean
-- n + 0 = n：在 Lean 的定義裡，直接展開就相等
theorem add_zero_demo (n : Nat) : n + 0 = n := rfl

-- 0 + n = n：必須用數學歸納法，不能直接 rfl
theorem zero_add_demo (n : Nat) : 0 + n = n := by
  induction n with
  | zero =>
    rfl
  | succ k ih =>
    exact congrArg Nat.succ ih
```

* **Lean 證明了什麼：** 對**所有**自然數 `n : Nat`（無限多個，不是只測 `n = 1, 2, 3`！），`0 + n` 都嚴格等於 `n`。
* **為什麼 `n + 0 = n` 只要 `rfl`，而 `0 + n = n` 不行？**
  因為 Lean 內建的 `Nat.add` 是對**第二個參數**做遞迴定義（`a + 0 => a`、`a + succ b => succ (a + b)`）：
  * `n + 0` 按定義直接化簡成 `n`，兩邊一模一樣，所以 `rfl`（反身性）一擊解決。
  * `0 + n` 因為 `n` 是未知變數，卡住無法展開，必須靠 `induction n` 分成「`n = 0`（基底）」與「假設 `0 + k = k`（歸納假設 `ih`），推出 `0 + (k + 1) = k + 1`（歸納步驟）」兩案證明。
  * `congrArg Nat.succ ih` 的意思非常直白：**「既然 `0 + k = k`，那兩邊同時套用 `+ 1`（`Nat.succ`）當然也相等」**；又因為 `0 + (k + 1)` 依定義會展開成 `Nat.succ (0 + k)`，剛好對上目標。

#### 實例 C：極簡引理庫精神（`minilib` 思維）—— 小定理堆出大定理

```lean
-- 1. 自己定義概念：「偶數」表示存在某個自然數 k，使得 n = 2 * k
def IsEven (n : Nat) : Prop := ∃ k : Nat, n = 2 * k

-- 2. 具體實例：拿出見證者 k = 2，驗證 4 = 2 * 2
theorem four_is_even : IsEven 4 := ⟨2, rfl⟩

-- 3. 抽象性質：兩個偶數相加仍然是偶數
theorem even_add (a b : Nat) (ha : IsEven a) (hb : IsEven b) : IsEven (a + b) := by
  cases ha with
  | intro k1 hk1 =>
    cases hb with
    | intro k2 hk2 =>
      exact Exists.intro (k1 + k2) (by rw [hk1, hk2, Nat.mul_add])
```

* **Lean 證明了什麼：** 不只驗證「4 是偶數」，還證明了「不管哪兩個偶數 `a`、`b`，只要它們各能寫成 `2 * k1` 與 `2 * k2`，就一定能提出新見證者 `k1 + k2`，讓 `a + b = 2 * (k1 + k2)` 成立」。
* **這就是 `minilib`（極簡定理庫）的意義：** 不必一開始就把幾 GB 的 `Mathlib` 搬出來用；每看懂一個基礎引理，就自己定義、自己證完放進小庫裡，讓下一條定理踩在上一條的肩膀上。

---

## 二、為何那樣就算「證明完畢」？

這是初學者最容易心虛的地方：「電腦怎麼知道沒有漏掉某個漏洞？」答案在於 Lean 採用了 **小核心驗證架構（de Bruijn 原則）** 與**三道硬性驗收門檻**。

```text
  [ 人類 / AI 助理 ]
          │  寫出猜想與 Tactic 策略（允許亂猜、允許犯錯）
          ▼
  [ Tactic 展開器 / Elaborator ]
          │  把好讀的步驟，編譯成底層嚴格的證明項（Proof Term）
          ▼
  [ Lean Kernel（核心型別檢查器） ]  ◀── 唯一需要信任的小裁判
          │  只檢查每條推論規則是否合法、型別是否完全吻合
          ▼
    ✅ 通過編譯 ＋ 無 sorry ＋ 公理乾淨  ＝  證明完畢
```

### 1. 目標歸零（`No goals`）
在編輯器裡寫 `by ...` 時，每個尚未填上的推導缺口都會顯示為 `⊢ ...`。只有當**所有分支的子目標都被合法證據關掉**，Lean 才會收起 `unsolved goals` 錯誤。

### 2. 真正蓋章的是 Kernel，不是 AI，也不是 Tactic
* `Tactic`（或 AI 生成的長串步驟）再花俏，都**沒有權力**直接宣稱「這題過了」。
* 它們最後都必須翻譯成最底層的 **Proof Term**，交給程式碼規模極小、邏輯規則極少的 **Lean Kernel** 逐條核對。
* 就算 AI 寫出一百行看起來很像數學大師的證明，只要中間有任何一步偷渡、漏掉邊界條件或型別對不上，Kernel 都會立刻打回票。

### 3. 沒有偷渡「作弊公理」（`#print axioms` 檢查）
**這是「表面沒紅字」與「真正證明完畢」的分水嶺。**

如果在證明中途寫下 `sorry`，Lean 會把它當成「先欠著的證明」並允許檔案繼續往下編譯（只給警告，不報錯）。因此，驗收一份證明必須用 `#print axioms` 確認它依賴了哪些前提：

```lean
#print axioms zero_add_demo
-- 輸出：'zero_add_demo' does not depend on any axioms

#print axioms even_add
-- 輸出：'even_add' does not depend on any axioms

-- 反例：用 sorry 蒙混過關
theorem fake_proof : 1 + 1 = 3 := by
  sorry

#print axioms fake_proof
-- 輸出：'fake_proof' depends on axioms: [sorryAx]
```

> **我的判定標準：** 唯有同時滿足 **(1) 編譯零錯誤、(2) 無 `unsolved goals`、(3) `#print axioms` 不含 `sorryAx`（也不含自己亂加的 `axiom`）**，這份定理才算真正證明完畢。

### 補充：Lean「不」保證什麼？
「證明完畢」保證的是**「從你寫下的定義出發，推論 100% 嚴謹無誤」**；但它**不保證你寫的定義符合人類原本想問的問題**（Formalization Bug）。

例如：如果我不小心把 `def IsEven (n : Nat) : Prop := n = n` 寫歪了，雖然 `even_add` 還是能零錯誤通過 Kernel，但它證明的是錯誤的定義。所以人類最重要的工作之一，仍然是**親自核對定理敘述（Specification）有沒有寫對**。

---

## 三、搭配 AI 與極簡庫的學習工作流

用 AI 學 Lean 的最大好處是：**AI 很會產生草稿，而 Lean 是絕對不會被話術騙過的裁判。** 兩者互補，能把「看懂的錯覺」壓到最低。

```text
1. 人類先確認問題與型別（確保「命題寫對了」）
       │
       ▼
2. 請 AI 提出證明策略或最小引理（要求不准用 sorry）
       │
       ▼
3. 放進 Lean 編譯，把真實錯誤訊息與 Proof State 丟回給 AI 修正
       │
       ▼
4. 確認 #print axioms 乾淨後，再用自己的話註解每一步為什麼成立，收進極簡庫
```

### 常用的三個提問 Prompt

* **看懂 Proof State：**
  > 「請不要只給我 Lean 4 答案。請逐行列出每執行一個 tactic 後，Local Context 與 Goal（`⊢`）各自變成什麼樣子，以及這一步對應到底層哪個邏輯規則。」
* **拆解成極簡引理：**
  > 「請不要依賴 `Mathlib` 裡的大絕招 tactic（例如一鍵化簡）。只用 Lean 4 內建 `Init` 與基礎引理重寫，並告訴我中間哪一段最適合抽成 `minilib` 裡可重用的小定理。」
* **防作弊與除錯：**
  > 「這是 Lean 回報的錯誤訊息與目前的 `⊢` 狀態：`<貼上錯誤>`。請解釋為什麼 Kernel 拒絕這一步，並給出不依賴 `sorry` 或額外 `axiom` 的修正方式。」

---

## 四、自我驗收清單

- [ ] 能用白話說明「命題 = 型別、證明 = 構造出的合法值」。
- [ ] 能解釋為何在 Lean 裡 `n + 0 = n` 可以 `rfl`，而 `0 + n = n` 必須做 `induction`。
- [ ] 能解釋「Tactic 只是寫證明的助手，真正蓋章的是 Lean Kernel」。
- [ ] 知道如何用 `#print axioms` 抓出隱藏的 `sorryAx` 與自訂公理。
- [ ] 能辨識「推導無誤」與「定義寫歪（規格錯誤）」的差別。
