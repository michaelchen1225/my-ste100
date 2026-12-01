# my-ste100

本 repo 記錄我在 Claude Code 使用的輸出與寫作風格。

目標：換新電腦時，快速用回同樣的風格。

## 使用的 skill

| Skill | Repo | 簡介 |
|---|---|---|
| ste-zht | <https://github.com/dualface/ste-zht> | 依 ASD-STE100 原則，用繁體中文寫回覆。 |
| asd-ste100 | <https://github.com/danyuchn/asd-ste100-skill> | 把英文改寫成簡化技術英語（Simplified Technical English）。 |

### ste-zht

- 首句寫關鍵資訊。
- 一句只寫一件事。
- 狀態只用 10 個固定詞。完整清單見 ste-zht 的 `references/terminology.md` 第 4 節。
- 不確定的事實寫「未確認」，並寫出確認方法。
- 只規定回覆。寫文件時，必須在訊息中指定。

### asd-ste100

- 只處理英文。
- 輸入一段英文，輸出改寫後的文字，不附說明。
- 想看改了哪些規則時，在訊息加上 "show the diff"。

## 日常流程

以下流程的前提：`~/.claude/CLAUDE.md` 已設定 ste-zht 段落。

### 對話

每個 session 自動套用 ste-zht。

| 情況 | 輸入 |
|---|---|
| 一般對話、請 Claude 解釋 | 直接輸入。 |
| 用英文對話 | 直接用英文輸入。回覆用英文，依 ste-zht 的英文規則。 |
| 上一則回覆太複雜 | 「重講」或「再解釋一次」。 |
| 暫停規則 | 「停止 ste」。本 session 之後的回覆不套用規則。 |
| 恢復規則 | 「開啟 ste-zht」。 |

### 文件

文件不自動套用規則。必須在訊息中提到 ste-zht 或 ste100。

| 文件 | 輸入範例 |
|---|---|
| 中文，從頭寫 | 寫 `docs/x.md`，用 ste-zht |
| 中文，修改草稿 | 用 ste-zht 改 `@docs/x.md` |
| 英文，從頭寫 | 寫 `README.md`，最後用 ste100 改一次 |
| 英文，修改草稿 | 用 ste100 改 `@README.md`，寫回檔案 |

有範例時，用 `@` 把範例附在同一則訊息。

### 注意事項

- 訊息中出現 `ste100` 時，Claude 載入 asd-ste100。大小寫都算，「ASD-STE100」也會觸發。
- context 壓縮時，對話早期的指令有遺失的風險。「停止」的指令也包含在內。遺失時，再輸入一次「停止 ste」。

### 更新 skill

在 PowerShell 執行：

```powershell
git -C "$HOME\.claude\skills\ste-zht" pull
git -C "$HOME\.claude\skills\asd-ste100" pull
```
