# 🚆 台灣鐵路即時時刻查詢系統

使用 Python 開發的台鐵即時列車時刻查詢工具，整合網頁爬蟲、命令列（CLI）介面與 Tkinter 桌面圖形介面（GUI），直接向台鐵官方時刻查詢端點取得即時班次資料。

## 專案檔案結構

```text
app/
├── train.py       # 核心爬蟲模組：站點探勘與雙模 HTML 解析
├── app.py         # 命令列（CLI）互動式查詢程式
└── gui_train.py   # Tkinter 桌面圖形介面（GUI）查詢系統
```

## 環境需求與安裝

本專案使用 Python 開發，除標準函式庫（`datetime`、`time`、`threading`、`tkinter`）外，需要安裝以下第三方套件：

- `requests`
- `beautifulsoup4`
- `lxml`
- `urllib3`（通常隨 `requests` 一併安裝）

可使用以下指令安裝相依套件：

```bash
pip install requests beautifulsoup4 lxml
```

> 若在 Linux 環境執行 `gui_train.py`，請確認系統已安裝對應的 Python `tkinter` 套件。

## 使用方式

### 1. 桌面圖形介面版（GUI）

```bash
python gui_train.py
```

功能說明：
- 內建 27 個常用台鐵車站下拉選單（`STATIONS_MAP`），支援起訖站快速對調（`⇄`）。
- 預設帶入今日日期（`YYYY/MM/DD`）與全天時段（`00:00` 至 `23:59`）。
- 採用純函式（Procedural）架構與多執行緒（`threading.Thread` + `root.after`）執行網路請求，避免查詢時視窗卡死。
- 查詢進行中會自動停用查詢按鈕防呆，並於底部狀態列顯示耗時與查詢結果。
- 結果以 `ttk.Treeview` 表格呈現車次、車種、出發時間、抵達時間、行車時間與全票票價（含斑馬紋列底色）。

### 2. 命令列介面版（CLI）

```bash
python app.py
```

操作流程：
1. 程式啟動時會呼叫 `get_all_stations()` 取得可查詢站點並顯示部分範例。
2. 依序輸入**出發站點**、**到達站點**、**乘車日期**（直接按 Enter 預設今日）與**查詢起訖時間**（預設 `00:00` ~ `23:59`）。
3. 查詢結束後可選擇是否繼續查詢下一班列車，或在出發站輸入 `-1` 離開系統。

### 3. 單獨測試核心模組

```bash
python train.py
```

會執行 `get_all_stations()` 測試站點載入數量與站點代碼查詢（例如「板橋」）。

## 模組技術說明

### `train.py`
- **站點自動探勘（`get_all_stations`）**：連線至台鐵首頁（`https://www.railway.gov.tw/tra-tip-web/tip`），解析 `id="cityHot"` 選單建立中文站名與官方代碼的對照字典；若連線失敗或頁面結構不可用，則回傳內建的 22 個站點備援字典。
- **班次查詢與雙模解析（`get_train_data`）**：向 `https://www.railway.gov.tw/tra-tip-web/tip/tip001/tip112/querybytime` 發送 `POST` 請求，並依回應的 HTML 版型自動切換解析函式：
  - **表格版型（`parse_table_format`）**：偵測 `table.itinerary-controls`，解析 `tr.trip-column` 欄位。
  - **卡片版型（`parse_card_format`）**：解析 `div.bk_3_list.columns` 與 `div.bk_3bg2` 區塊。

### `gui_train.py`
- 內建獨立的爬蟲函式 `fetch_trains_from_web()`，同樣支援 `tr.trip-column` 表格版型與 `div.bk_3_list.columns` 卡片版型的雙模解析。
- 透過 `daemon=True` 背景執行緒執行連線請求，完成後再由主執行緒渲染 `Treeview` 與提示訊息。

## 注意事項

- 本專案透過即時爬取台鐵網頁取得班次資料，需具備網際網路連線；若台鐵網站改版（例如 HTML class 結構變更或 `_csrf` 驗證機制調整），可能需要同步更新 `train.py` 與 `gui_train.py` 的請求欄位與解析邏輯。
- 程式中對台鐵端點的 `requests` 請求設定了 `verify=False` 並關閉 `urllib3` 的 `InsecureRequestWarning` 警告，僅適合教學與本機測試使用。
