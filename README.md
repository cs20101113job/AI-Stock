# AI Stock Currency

以 Streamlit 建立的台股買賣紀錄、價格監控與台幣換匯工具。交易紀錄和匯率資料儲存在 Google 試算表；Google Apps Script（GAS）提供資料 API，並負責排程 Telegram 通知。

> 本工具提供資料整理與參考匯率，不構成投資建議。行情及匯率可能延遲，換匯頁面的 API 匯率不等於銀行牌告或實際成交匯率。

## 功能

- **股票交易紀錄**：新增交易、載入並更新進行中的交易，記錄預計與實際買賣價格、數量、費用及日期。
- **股票行情與分類**：透過 Yahoo Finance 查詢行情，並從臺灣證交所／櫃買中心取得公司名稱；股票類股及種類由程式設定的參照試算表提供。
- **交易檢視與分析**：依交易狀態篩選紀錄；圖表彙整每月實際買入金額、賣出金額及現金流，亦可查看個股月度買賣金額。
- **股票價格通知**：可在介面手動檢查 Yahoo Finance 價格；GAS 另可於台股交易時段排程監控並透過 Telegram 通知。
- **台幣換匯**：查詢 ExchangeRate-API 匯率、查看所選幣別近半年兌新台幣趨勢、設定外幣目標匯率、記錄換匯及下載目標／紀錄 CSV。
- **匯率通知**：GAS 定期檢查已啟用的匯率目標，達標時傳送 Telegram 訊息。

## 專案檔案

```text
.
├── app.py                       # Streamlit 介面、交易流程、圖表與手動通知
├── requirements.txt             # Python 套件
└── google_apps_script/
    └── Code.gs                  # 試算表 API、資料表管理與排程通知
```

## 環境需求

- Python 3.9 或更新版本
- Google 試算表及 Google Apps Script
- Telegram Bot（若要使用通知）
- ExchangeRate-API 金鑰（若要使用換匯及匯率監控）

## 設定與啟動

### 1. 安裝 Python 套件

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Windows PowerShell 可使用 `.venv\Scripts\Activate.ps1` 啟用虛擬環境。

### 2. 設定 Streamlit secrets

在專案根目錄建立 `.streamlit/secrets.toml`，填入以下設定：

```toml
APP_PASSWORD = "請設定登入密碼"
GAS_WEB_APP_URL = "https://script.google.com/macros/s/部署識別碼/exec"
TELEGRAM_BOT_TOKEN = "Telegram Bot Token"
TELEGRAM_CHAT_ID = "Telegram Chat ID"
```

- `APP_PASSWORD`：Streamlit 介面登入密碼；若未設定，程式目前會使用預設值 `admin`，正式使用前請務必設定。
- `GAS_WEB_APP_URL`：部署 GAS Web App 後取得的 `/exec` 網址。
- `TELEGRAM_BOT_TOKEN`、`TELEGRAM_CHAT_ID`：供介面中的 Telegram 測試及手動價格通知使用。私人對話需先對 Bot 傳送 `/start`。

部署到 Streamlit 託管服務時，請在該服務的 Secrets 設定中填入相同 TOML 設定，不要將密碼或 Token 提交至 Git。

### 3. 建立並部署 Google Apps Script

1. 建立或選取一份 Google 試算表，開啟 **擴充功能 → Apps Script**。
2. 將 [`google_apps_script/Code.gs`](google_apps_script/Code.gs) 的內容貼入 Apps Script 專案並儲存。
3. 在 Apps Script 的 **專案設定 → 指令碼屬性** 設定：

   | 屬性 | 用途 |
   | --- | --- |
   | `TELEGRAM_BOT_TOKEN` | GAS 背景通知使用的 Telegram Bot Token |
   | `TELEGRAM_CHAT_ID` | GAS 背景通知要傳送到的對話 ID |
   | `EXCHANGERATE_API_KEY` | ExchangeRate-API 金鑰 |

4. 選擇 **部署 → 新增部署 → 網頁應用程式**，設定以你的帳戶執行，並選擇符合使用者及 Streamlit 執行環境的存取權限。
5. 將部署取得的 Web App `/exec` URL 設定到 Streamlit 的 `GAS_WEB_APP_URL`。
6. 首次部署或更新 GAS 程式後，在編輯器手動執行一次 `installPriceMonitor()`，依提示授權。若不再需要背景通知，可執行 `removePriceMonitor()`。

> GAS 的 `doGet`／`doPost` API 沒有額外的應用程式登入驗證。若部署權限允許任何人存取，持有 Web App URL 的人可能讀取或修改試算表資料；請謹慎管理 URL 和部署權限，不要公開含敏感資料的試算表。

### 4. 股票類股／種類參照資料

`app.py` 會讀取程式內設定的股票參照試算表 CSV（B:E 欄），欄位順序需為「股號、股名、類股、種類」。該資料需允許應用程式讀取；若修改來源，請更新 `app.py` 中的參照試算表 URL。查不到股號或無法載入參照資料時，新增交易按鈕會停用。

### 5. 執行

```bash
streamlit run app.py
```

登入後可從側邊欄切換「股票買賣記錄與即時監控系統」及「台幣換匯系統」。

## Google 試算表資料結構

請在連結的試算表中建立名稱為 `股票買買` 的股票工作表；GAS 不會自動建立這張主工作表，但會在缺少標題列時補上標題。`匯率目標` 與 `換匯紀錄` 則會在使用換匯功能時由 GAS 自動建立。

| 工作表 | 用途 | 欄位 |
| --- | --- | --- |
| `股票買買` | 股票交易資料（名稱依程式設定） | 股號、股名、類股、種類、交易狀態、預計買股金額／數量／花費金額、實際買股日期／金額／數量／花費金額、買股手續費、預計賣股金額／數量／所得金額、實際賣股日期／金額／數量／所得金額、賣股手續費、英文股名、當天收盤價／現價 |
| `匯率目標` | 外幣目標匯率及啟用狀態 | 幣別代碼、幣別名稱、期望匯率（台幣／外幣）、啟用 |
| `換匯紀錄` | 換匯及參考匯率記錄 | 換匯日期、幣別代碼、幣別名稱、換匯匯率（台幣／外幣）、外幣金額、台幣金額、匯率資料日期 |

程式依實際買入數量是否等於實際賣出數量且大於零，判斷交易狀態為「結案」；否則為「進行中」。儲存進行中交易時會更新原列，並檢查股號及狀態是否仍符合載入時內容，以避免更新到已變動的交易。

每月圖表的現金流為「實際賣出金額 − 實際買入金額」，不包含手續費，也不是已實現損益。實際買賣金額若空白或為零，圖表會以成交價乘數量補算。

## 通知與資料來源

- **GAS 股票監控**：`installPriceMonitor()` 建立每分鐘股票檢查及每 5 分鐘匯率檢查的觸發器。股票檢查限週一至週五台北時間 09:00–13:30，並略過證交所休市日；行情使用證交所行情服務。買入條件為現價不高於預計買價，且尚未填入實際買入數量；賣出條件為現價不低於預計賣價。每個條件最多通知 5 次，條件解除後計數重設。
- **GAS 匯率監控**：使用 ExchangeRate-API 的 TWD 基準匯率換算「每單位外幣兌台幣」；現值小於或等於目標值時通知。相同幣別、目標及匯率資料日期只通知一次。
- **介面手動股票通知**：使用 Yahoo Finance 的行情，按下檢查按鈕時才執行，不是背景排程。
- **換匯參考值**：換匯頁面顯示的是 ExchangeRate-API 參考匯率，並記錄匯率資料日期及台北時區的換匯日期。
- **匯率趨勢圖**：換匯頁面依所選外幣顯示 Yahoo Finance 提供的近半年每日兌新台幣歷史匯率；市場休息日不一定有資料。歷史行情與 ExchangeRate-API 當日參考匯率為不同來源，兩者皆不代表銀行牌告或實際成交匯率。

## 常見問題

- **讀不到股票紀錄**：確認 `GAS_WEB_APP_URL` 為目前有效的 `/exec` URL，並確認 Web App 權限允許 Streamlit 發出請求。
- **無法儲存或更新交易**：確認 GAS 已部署包含目前程式的版本；更新時若試算表中的交易股號或狀態已變更，請重新載入資料再操作。
- **股票分類讀取失敗**：確認參照試算表 B:E 欄順序正確，且允許應用程式讀取。查無股號後可按「重新載入股號對照資料」清除快取。
- **沒有收到排程 Telegram 通知**：確認 GAS 指令碼屬性中的 Bot Token 和 Chat ID 正確，已執行 `installPriceMonitor()` 並完成授權，且 Apps Script 的觸發器沒有執行錯誤。
- **換匯資料無法載入**：確認設定 `EXCHANGERATE_API_KEY`，並確認 GAS Web App 已重新部署最新程式。
