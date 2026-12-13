# 台灣開發者 Claude Code / Cursor / Codex 接入指南（免海外卡、NT$30 起・雙金鑰省錢配置）

這份繁體中文指南整理給經常使用 **Claude Code**、**Cursor**、**Cherry Studio** 與 **OpenAI Codex** 的台灣工程師：如何透過單一台灣友善的統一閘道端點（[api.zarc.tw](https://api.zarc.tw)），解決以下三個日常痛點：

1. 原廠月費方案在高強度重構與自動測試期間頻繁撞到速率／額度上限。
2. 綁定原廠 API 須通過海外信用卡與 AVS 風控驗證，且額外負擔國外交易手續費。
3. 同時使用 Claude、GPT、Gemini、Grok 時，帳號與儲值餘額分散在四個不同後台，難以控管整體預算。

<img width="2000" height="1000" alt="圖片1" src="https://github.com/user-attachments/assets/156c6145-3d3a-4ff7-b30e-893ee0159126" />

## 核心規格與三層分流對照


| 項目 | 規格說明 |
| :--- | :--- |
| 支援模型 | 48+ 歐美主流大模型（Claude、GPT、Gemini、Grok、Codex） |
| 儲值方式 | 台灣綠界台幣（信用卡、ATM 轉帳、超商代碼），最低 NT$30 起 |
| lite 測試專線 | 官價 2.8 折（0.28x），適合單元測試、原型試跑、自動化腳本 |
| default 主力專線 | 官價 4.8 折起（不降智），適合 Claude Code 與 Cursor 長時間主力開發 |
| enterprise 企業線 | 官價 8.8 折，適合團隊共用與高併發穩定調度 |
| 預算保護機制 | 單一控制台可開多把獨立 Key，各自設定台幣額度上限 |

## 3 分鐘快速接入方式

<img width="2000" height="1240" alt="圖片5" src="https://github.com/user-attachments/assets/f057b08a-57aa-41e6-8efc-63f6e1a66b62" />


### 1. Claude Code（Anthropic 原生協議，不要加 /v1）

macOS / Linux（bash / zsh）：

```bash
export ANTHROPIC_BASE_URL="https://api.zarc.tw"
export ANTHROPIC_AUTH_TOKEN="sk-你的金鑰"
claude
```

Windows PowerShell：

```powershell
$env:ANTHROPIC_BASE_URL="https://api.zarc.tw"
$env:ANTHROPIC_AUTH_TOKEN="sk-你的金鑰"
claude
```

### 2. Cursor / Cherry Studio / OpenAI 相容端點（需要加 /v1）

```ini
Base URL = https://api.zarc.tw/v1
API Key  = sk-你的金鑰
```

## 常見檢查重點

- **為什麼 Claude Code 不加 `/v1`？**  
  Anthropic 官方 SDK 會自動在 Base URL 後拼接 `/v1/messages`，若多填一次 `/v1` 反而會導致路徑重複報 404。
- **如何防止 Agent 迴圈誤燒額度？**  
  建議在 [https://api.zarc.tw](https://api.zarc.tw) 後台開立兩組獨立金鑰：一組 `lite` 設較低台幣額度上限跑自動測試，另一組 `default` 專供主力開發使用。

## 相關資源

- 官方網站與公開模型即時狀態：https://api.zarc.tw
- 完整圖文教學與費用比較：[Claude Code / Cursor 改接 api.zarc.tw 實戰指南](https://api.zarc.tw/articles/claude-code-cursor-api-28-discount-tw
