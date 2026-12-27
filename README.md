# 12 週計畫儀表板｜Twilight Pixel OS

結合《12 週做完一年工作》（*The 12 Week Year*）方法論的**復古點陣星夜風格**單檔離線儀表板與 AI Agent Skill 範本。  
不需安裝任何套件、不需後端伺服器、不需手動匯入／匯出 JSON，開啟瀏覽器就能直接自訂目標並開始執行。

## 功能特色

- **點陣復古視窗 × 星夜暮雲配色**：復古 OS 視窗框架、像素月雲插畫、分段像素進度條與底部狀態列；內建 **星夜暮雲（深色）** 與 **晨曦像素（淺色）** 雙主題一鍵切換。
- **「12 週目標」手風琴摺疊編輯**：點擊目標標題列平滑展開／收合（`easeInOutCubic` 動效、星光藍高亮框線與 180° 旋轉箭頭），直接編輯目標名稱、面向、落後指標、達成度滑桿與 1–3 項領先指標。
- **內建「AI Agent 提示詞助手」**：無需設定 API 金鑰，提供 3 種情境提示詞一鍵複製，貼給自己慣用的 AI Agent（ChatGPT、Claude、Gemini、Antigravity 等）討論後填入儀表板：
  1. **從零開始訪談**：引導 Agent 每次只問 1–3 題，從願景收斂到 12 週目標與戰術。
  2. **已有想法快速產出**：填入主題、角色與每週時間，動態組裝專屬規劃提示詞。
  3. **本週復盤診斷**：自動帶入當週執行分數與戰術完成狀態，產出四象限診斷提示詞。
- **完整 12 週執行與第 13 週結算**：
  - 每週戰術清單（含「低能量替代版」與 85% 基準線）及三種時間塊規劃（策略塊／緩衝塊／抽離塊）。
  - 每週復盤四象限診斷與「下週只改一件事」。
  - 分心想法停泊區（集中記錄新點子，第 13 週再評估）。
  - 12 週點陣打卡日曆（像素小花／星星／葉子印章與每日小筆記）與第 13 週執行率趨勢圖、輪次封存。
- **純本機儲存、零追蹤**：所有資料僅儲存於使用者自己的瀏覽器 `localStorage`，無後端上傳、無追蹤腳本。

## 快速開始

### 方式一：本機離線直接使用（最簡單）

1. 下載本專案（或點擊 GitHub 右上角 `Code` → `Download ZIP` 解壓縮）。
2. 直接雙擊開啟根目錄的 [index.html](index.html)。
3. 可先點擊示範目標體驗手風琴操作，或按下 **「清空範例開始自訂」**／**「✦ AI Agent 提示詞助手」** 建立屬於自己的 12 週計畫。

### 方式二：一鍵部署至 GitHub Pages

1. 將本專案 Fork 或上傳至自己的 GitHub Repository。
2. 進入 Repository 的 **Settings → Pages**。
3. 在 **Build and deployment → Source** 選擇 `Deploy from a branch`，Branch 選 `main`、資料夾選 `/ (root)` 並儲存。
4. 稍待約 1 分鐘即可透過 `https://<你的帳號>.github.io/<專案名稱>/` 線上使用（資料同樣僅存在你自己的瀏覽器本機）。

### 方式三：搭配個人 AI Agent Skill 使用

`skill/` 資料夾提供完整的 `twelve-week-plan` Skill 規範與 Markdown 範本（願景與目標訪談、每週復盤、方法來源說明），可直接匯入支援 Skill 機制的 AI Agent 工作流中協作規劃。

## 專案結構

```text
.
├── index.html                    # 12 週計畫點陣儀表板（單檔離線網頁／GitHub Pages 入口）
├── README.md                     # 專案說明文件
├── LICENSE                       # MIT 授權條款
├── .gitignore                    # Git 忽略清單
└── skill/                        # 12 週計畫 AI Agent Skill 範本
    ├── SKILL.md                  # 五階段執行守則與觸發口令
    ├── references/
    │   └── methodology.md        # 原書與延伸方法來源區分
    └── templates/
        ├── plan.md               # 12 週計畫 Markdown 範本
        └── weekly-review.md      # 每週復盤 Markdown 範本
```

## 方法論與致謝

- **核心方法論**：改編自 Brian P. Moran、Michael Lennington 所著《12 週做完一年工作》（*The 12 Week Year*）。延伸實作細節與來源區分詳見 [skill/references/methodology.md](skill/references/methodology.md)。
- **手風琴動效規格參考**：目標摺疊動畫參數參考自 [Motion Prompt #052 (Accordion)](https://showheyohtaki.github.io/motion-prompt/#052)（MIT License, Copyright (c) 2026 Shohei Ohtaki）。
- **字型**：使用 Google Fonts `Silkscreen`、`DotGothic16` 與 `Noto Sans TC`（離線時自動回退至系統無襯線字型）。

## 授權條款

本專案採用 [MIT License](LICENSE) 釋出，歡迎自由修改、自用與分享。
