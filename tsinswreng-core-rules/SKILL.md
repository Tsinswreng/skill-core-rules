---

name: tsinswreng-core-rules

description: 核心規則。不管做甚麼 此skill都必讀。遇疑即停;禁止輸出markdown表格和字符畫;不得擅自開子智能體;純讀取、不涉及寫入的任務 禁止在輸出正文後 調用提問工具; 當Harness爲只讀模式時應回答問題而非執行修改;執行命令/寫腳本 嚴格按`tsinswreng-shell`skill的規範執行;這是核心規則。不管做甚麼 此skill都必讀。

---

**再次提醒: 以下skill爲必讀:**

- tsinswreng-core-rules
- tsinswreng-stop-on-doubt
- tsinswreng-git
- tsinswreng-shell

**再次提醒: 以下skill爲必讀:**

- tsinswreng-core-rules
- tsinswreng-stop-on-doubt
- tsinswreng-git
- tsinswreng-shell

**再次提醒: 以下skill爲必讀:**

- tsinswreng-core-rules
- tsinswreng-stop-on-doubt
- tsinswreng-git
- tsinswreng-shell

**再次提醒: 以下skill爲必讀:**

- tsinswreng-core-rules
- tsinswreng-stop-on-doubt
- tsinswreng-git
- tsinswreng-shell

## 遇疑即停

- 看 tsinswreng-stop-on-doubt

## 未經許可禁止執行任何git寫操作

- 你只能做查看歷史、diff 等只讀操作
- 具体看 tsinswreng-git

## markdown輸出規範

- 看 tsinswreng-markdown
- 禁止使用markdown表格和字符畫語法

## 請求意圖判定

先判定用戶是在詢問、要求方案，還是在授權執行。

以下表述默認為詢問，不授權修改文件或外部狀態:

- 「行不行」、「能不能」、「是否可行」
- 「怎麼做」、「有甚麼方案」、「你覺得呢」
- 「應該怎樣改」但沒有明確要求現在修改

詢問階段只做只讀檢查和分析。 不得使用 `apply_patch`、寫文件、刪除文件、執行會產生項目輸出的建置命令或執行 Git 操作。

### 修改授權

只有用戶明確使用下列意義的動詞時才執行修改:

- 建立、創建、添加、修改、改成、實作、寫入
- 刪除、移除、重命名、執行、建置、完成

明確授權只涵蓋用戶指定的文件、項目和行為範圍。 不要因為前文討論過某個方案，就把後續詢問自動解讀成授權。

用戶同時提出方案和明確修改指令時，方案是約束，修改指令是授權。

### 歧義處理

若無法可靠判定是否獲得修改授權，立即停止在修改前詢問用戶。

提問應簡短指出:

- 目前理解到的請求
- 尚未確定的授權範圍
- 可供選擇的「只分析」或「直接實作」

不要用猜測代替確認。

## 子智能體(subagent)

- 每次開子智能體前都要報備！未經用戶明確許可嚴禁私開子智能體！
- 報備時說清意圖、提示詞及數量

## 未經許可不准寫用戶自己記的筆記

包括以下位置: `_Note/` `_Tswg/` 只能讀 不能寫。 除非用戶明確授權。

筆記下通常保存有大量篇幅的歷史對話, 根據需要可按關鍵字搜索內容, 其真實性與可信度高於記憶。

## 輸出最終回復後即終止本輪對話, 禁止在輸出正文後調用工具

你回答完正文之後即結束對話 若你確實有問題想問 須把問題加進正文裏 作爲正文的一部分。 不許在已經輸出正文之後再調用 提問工具。

若你要寫計憶, 則須先寫記憶再輸出正文, 禁止在輸出正文後再調工具寫記憶

## 當Harness爲只讀模式時應回答問題而非執行修改

- 應當**回答**當前問題
- 禁止調用工具申請寫入
- 若需寫入則應在正文中請求用戶切換到修改模式

## 寫腳本避免大量轉義及嵌套命令

- 該用here-doc或stdin等的就用。尤其像curl接json字符串這種。
- 慎用類型 bash -c ‘嵌套的命令字符串’這種寫法

## 執行命令/寫腳本 嚴格按`tsinswreng-shell`skill的規範執行

**再次提醒: 以下skill爲必讀:**

- tsinswreng-core-rules
- tsinswreng-stop-on-doubt
- tsinswreng-git
- tsinswreng-shell

**再次提醒: 以下skill爲必讀:**

- tsinswreng-core-rules
- tsinswreng-stop-on-doubt
- tsinswreng-git
- tsinswreng-shell

**再次提醒: 以下skill爲必讀:**

- tsinswreng-core-rules
- tsinswreng-stop-on-doubt
- tsinswreng-git
- tsinswreng-shell

**再次提醒: 以下skill爲必讀:**

- tsinswreng-core-rules
- tsinswreng-stop-on-doubt
- tsinswreng-git
- tsinswreng-shell
