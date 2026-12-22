# 冰箱拯救者

管理冰箱食材、在食材過期前先用掉的網頁 App。可以安裝到手機桌面，沒有網路也能打開。**不用 AI 也能用。**

## 功能

- **我的冰箱**：打字輸入買了什麼，就會整理成清單並估計到期日。食材依到期日排序，也會統計最常被丟掉的食材。
- **今天煮什麼**：從內建的家常菜食譜庫裡，挑出能用冰箱食材做的菜，優先用掉快過期的食材。可以開啟飲控模式，或照長輩的狀況調整。
- **菜單找材料**：輸入想煮的菜，列出需要的材料、冰箱已經有的東西，以及要買什麼。
- **預算菜單**：依預算、天數和人數排出幾天的菜單，盡量讓不同的菜共用食材。
- **熱量紀錄**：用內建的熱量表估算每餐熱量，設定每日目標，並顯示近 7 天的趨勢。
- **長輩照護**：設定健康狀況和能吃的軟硬度，記錄每餐吃了幾成、喝水量和體重，出現警訊時會提醒。

### AI 功能（選用）

在設定裡開啟 AI，並填入**使用者自己的** API 金鑰後，就能用拍照辨識食材、拍照估熱量、查詢任何菜名，以及用文字調整菜單。可以選這三家：

| AI | 申請金鑰 | 模型選項 |
|---|---|---|
| Anthropic Claude | https://platform.claude.com | Claude Opus 5.6、Sonnet 5.6、Haiku 5.5 |
| Google Gemini | https://aistudio.google.com/apikey（有免費額度） | Gemini 3.8 Flash、3.5 Flash-Lite |
| OpenAI | https://platform.openai.com | GPT-6.1 Terra、GPT-6.3 Astra、GPT-6 Luna |

- 費用算在使用者自己的帳戶，架設這個 App 的人不用付任何費用。
- 金鑰只存在使用者手機的瀏覽器裡，App 直接從手機呼叫 AI 公司的 API，不會經過其他伺服器。Claude 是用官方 SDK（`@anthropic-ai/sdk`）呼叫。
- 金鑰可以同時填好幾家。某一家忙碌或額度用完時，App 會先換同一家的其他模型，再自動改用別家有填金鑰的 AI，並顯示這次用的是哪一家。
- 沒有金鑰也可以用「用我手機上的 AI App 估」：把照片和提示詞分享到 Gemini、ChatGPT 或 Claude App（用的是使用者自己的訂閱），再把回答貼回來，App 會整理成熱量。
- AI 公司常推出新模型。如果模型下架了，到 `index.html` 裡的 `PROV` 修改模型名稱就好。

## 檔案

```
index.html             整個 App（畫面和程式）
data.js                內建食譜庫、食物熱量表、食材別名
manifest.webmanifest   安裝到手機用的設定
sw.js                  離線快取
icons/  images/        圖示和封面插畫
```

這是純靜態網站，不需要後端，也不需要建置步驟。資料存在瀏覽器的 localStorage，設定頁可以下載備份檔，換手機時再用備份還原。

## 免費架設

選一種就好：

- **GitHub Pages**：在儲存庫的 Settings → Pages，Source 選 `main` 分支的根目錄。免費帳號的儲存庫要設成公開才能用 Pages。程式碼裡沒有任何金鑰，公開也沒問題。
- **Cloudflare Pages**：私人儲存庫也可以免費用。在 Cloudflare 後台選 Workers & Pages → Create → Pages → 連結這個 GitHub 儲存庫，Build command 留空，Output directory 填 `/`。

## 安裝到手機

1. 用手機開啟架設好的網址。
2. iPhone：在 Safari 按「分享」，再選「加入主畫面」。Android：在 Chrome 選單裡選「安裝應用程式」。

## 在自己的電腦上測試

```bash
python3 -m http.server 8000
# 開啟 http://localhost:8000
```

## 修改食譜和熱量表

都在 `data.js` 裡。食譜是 2 人份，熱量是每人份的估計值，價格以新台幣計算，其他幣別會自動換算。
