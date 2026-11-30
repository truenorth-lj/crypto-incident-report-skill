# 加密資產報案整理

[English](README.md) · 繁體中文

把錢包被盜、交易所帳戶遭接管或虛擬貨幣詐騙的零散資料，整理成繁中或英文的**一頁報案摘要與證據附件**。可以跟著地區選正式報案入口，也能查穩定幣的發行方與聯絡方式。

若在台灣，可先就近到派出所報案，資料可以後續補交。疑似詐騙可向 165 諮詢，緊急需警方處理可打 110。[台灣及境外報案方式](skills/taiwan-crypto-incident-report/references/reporting-jurisdictions.md)

## 安裝

適用於支援 Agent Skills 的 Codex、Claude Code、OpenClaw 等工具。技能本身由 Markdown 與參考資料組成，無執行腳本或套件依賴。僅在當事人同意且工具可用時才做公開鏈上查詢。

```sh
# skills CLI
npx skills add truenorth-lj/taiwan-crypto-incident-report-skill --skill taiwan-crypto-incident-report

# OpenClaw / ClawHub（該版本通過平台掃描後可安裝）
clawhub install taiwan-crypto-incident-report
```

[skills.sh 安裝頁](https://skills.sh/truenorth-lj/taiwan-crypto-incident-report-skill/taiwan-crypto-incident-report) · [ClawHub 安裝頁](https://clawhub.ai/truenorth-lj/skills/taiwan-crypto-incident-report)

也可下載 GitHub 專案，把 `skills/taiwan-crypto-incident-report/` 整個資料夾放進專案的 `.agents/skills/`（Codex）、`.claude/skills/`（Claude Code）或 `skills/`（OpenClaw 工作區）。

## 使用

> 我的錢包疑似被盜，準備在台灣報案。我有錢包通知、交易雜湊和截圖。請用加密資產報案整理技能，先用現有資料做摘要及附件，標記缺少的欄位。先用我提供的資料離線整理。

可先提供發現時間、錢包或交易所名稱，以及一筆交易雜湊（TxID）、平台工單或截圖。助記詞、私鑰、驗證碼與完整身分證號請勿貼進對話。報案與補件由當事人透過正式管道辦理。

```mermaid
flowchart LR
    A[發現異常] --> B[先向警方報案]
    A --> C[保留原始紀錄]
    C --> D[依來源整理並標註待查]
    D --> E[帶摘要與附件報案或補件]
    B --> E
```

- [報案資料模板](skills/taiwan-crypto-incident-report/references/report-template.md)
- [虛構案例原始材料](examples/fictional-case-input.md)與[整理結果](examples/fictional-case-report.md)
- [各地報案入口](skills/taiwan-crypto-incident-report/references/reporting-jurisdictions.md)
- [USDT、USDC 等穩定幣的發行方與執法聯絡窗口](skills/taiwan-crypto-incident-report/references/stablecoin-contacts.md)

靈感來自區塊勢許明恩分享 Fluidkey 被盜後協助報案的經歷，以及該貼文下提出的 Agent Skill 構想。[原始貼文](https://substack.com/profile/917722-8a31660e6069/note/c-397250830)

本專案採 [MIT-0](LICENSE)。
