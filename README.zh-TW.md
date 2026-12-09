# 課堂錄音全自動化處理系統

課堂錄音結束後，打開信箱就能看到結構化筆記。

[English](README.md) | [繁體中文](README.zh-TW.md)

## 動機

上完課沒時間整理筆記，但又不想讓錄音只是躺在手機裡。這個系統做的事情很簡單：錄音完成後自動轉文字、自動生成筆記和測驗題、自動存進 Obsidian、自動寄到 Gmail。全程不需要手動介入。

## 系統架構

```
recorder.py (Windows)
    ↓  MKV 錄製 → 轉封裝 m4a
audio_input/
    ↓  Syncthing 同步（手機 / 筆電皆可）
n8n Schedule Trigger（每分鐘輪詢）
    ↓  find 偵測新音檔
.processing 旗標（防止重複處理）
    ↓
FFmpeg 切片（10 分鐘 WAV segments）
    ↓
Loop → Whisper ASR（本地 GPU）→ 幻覺過濾 → 結果累積
    ↓
Gemini 2.5 Flash（生成筆記 + 測驗題）
    ↓
Obsidian 寫入 + Gmail 寄送
    ↓
清除 .processing 旗標
```

```mermaid
flowchart TD
    A[recorder.py\nWindows Host] -->|MKV 錄製後轉 m4a| B[audio_input/]
    B -->|Syncthing 同步| B
    C[n8n Schedule Trigger\n每分鐘輪詢] --> B
    B --> D[.processing 旗標檢查\n180min 自動超時]
    D -->|BUSY| Z[停止]
    D -->|空閒| E[FFmpeg 切片\n600s WAV segments]
    E --> F[初始化 wfStatic]
    F --> G[Loop splitInBatches]
    G -->|每個切片| H[Whisper ASR]
    H -->|On Error: Continue| I[幻覺過濾 + 結果累積]
    I --> G
    G -->|Done| J[組合完整逐字稿]
    J --> K[Gemini 2.5 Flash]
    K --> L[寫入 Obsidian]
    K --> M[Gmail 寄送]
    L --> N[清除 .processing 旗標]
    M --> N
```

## 技術棧

| 元件 | 用途 |
|------|------|
| n8n（自建 Image，含 FFmpeg 7.0.2） | 自動化流程引擎 |
| fedirz/faster-whisper-server:latest-cuda | 本地 GPU ASR 服務 |
| Systran/faster-whisper-large-v3 | ASR 模型 |
| Gemini 2.5 Flash | 筆記與測驗題生成 |
| Obsidian（本地 Vault） | 筆記儲存 |
| Gmail（n8n OAuth2） | 筆記寄送 |
| Syncthing | 跨裝置音檔同步 |
| Docker + Docker Compose + WSL2 | 容器化部署 |
| Python 3（tkinter + ffmpeg dshow） | 錄音前端 |

## 環境需求

- Windows 10/11 + WSL2（Ubuntu）
- Docker Desktop，需啟用 WSL2 Integration
- NVIDIA Driver 580.88+
- NVIDIA GPU，支援 CUDA（開發環境：RTX 4060 8GB）
- RAM 16GB 以上
- 磁碟空間：模型快取約 3GB

## 快速開始

```bash
# 1. Clone 專案
git clone <repo-url>
cd lecture-autopilot

# 2. 建立必要目錄
mkdir -p n8n_data audio_input whisper_models

# 3. 複製並修改設定
cp docker-compose.example.yml docker-compose.yml
# 編輯 docker-compose.yml，修改 Obsidian Vault 路徑

# 4. 建置並啟動（首次會下載 FFmpeg 靜態檔，約需 1-2 分鐘）
docker compose up -d --build

# 5. 確認容器狀態
docker compose ps

# 6. 預載 Whisper 模型（首次必做，避免第一次呼叫 timeout）
# 瀏覽器開啟 http://localhost:9000/docs
# 執行 POST /api/ps/Systran%2Ffaster-whisper-large-v3
# 回傳 409 "Model already loaded" 表示成功

# 7. 開啟 n8n
# 瀏覽器開啟 http://localhost:5678
# 匯入 workflow.json，並連結 Gmail 和 Gemini credentials
```

## 設定說明

### docker-compose.yml

將 `YOUR_OBSIDIAN_VAULT_PATH` 替換為本機 Obsidian Vault 的實際路徑：

```yaml
volumes:
  - "YOUR_OBSIDIAN_VAULT_PATH:/data/obsidian_vault"
```

其餘設定通常不需要修改。各環境變數說明：

| 參數 | 說明 | 建議值 |
|------|------|--------|
| `user: "root"` | 穿透 WSL2 掛載 Windows 磁碟的 ACL 權限限制 | `"root"` |
| `N8N_USER_FOLDER` | 切換 root 後必須明確指回資料目錄，否則 Workflow 消失 | `/home/node` |
| `NODES_EXCLUDE` | 顯示 Execute Command 等預設隱藏節點 | `[]` |
| `N8N_RESTRICT_FILE_ACCESS_TO` | n8n 可存取的路徑白名單 | `/root/.n8n-files` |
| `N8N_GRACEFUL_SHUTDOWN_TIMEOUT` | 確保 SQLite WAL 有時間 checkpoint，避免重啟資料遺失 | `30`（秒） |

### recorder.py

開啟檔案，修改頂部的以下變數：

```python
# 取得裝置名稱：在 CMD 執行以下指令，查看輸出中 (audio) 旁邊的名稱
# ffmpeg -list_devices true -f dshow -i dummy > devices.txt 2>&1
MIC_DEVICE = "YOUR_MIC_DEVICE_NAME"
SYSTEM_DEVICE = "YOUR_SYSTEM_AUDIO_DEVICE_NAME"

# 音檔儲存路徑
base_save_path = r"C:\YOUR_PATH\audio_input"

# Obsidian Vault 路徑（新增課程類別時自動建立資料夾用）
# 在 add_category 函式中修改
obsidian_vault_path = r"C:\YOUR_OBSIDIAN_VAULT"
```

### n8n Workflow 匯入後的設定

匯入 `workflow.json` 後，需要手動處理以下事項：

1. **連結 Gmail credentials**：找到所有 Gmail 節點，連結你的 Gmail OAuth2 帳號。
2. **連結 Gemini credentials**：找到所有 Gemini 節點，填入 Google PaLM API Key。
3. **修改收件人信箱**：所有 Gmail 節點的 `sendTo` 欄位改為你的信箱。
4. **啟用 Workflow**：右上角切換為 Active。

## 核心機制說明

### 防重複處理旗標

系統用 `/root/.n8n-files/.processing` 作為處理鎖，避免同一音檔被重複觸發。旗標有 180 分鐘自動超時，防止流程中斷後永久卡住。

手動清除：

```bash
# Windows（雙擊 clear_flag.bat）
# 或在 WSL 中執行：
docker exec n8n_core rm -f /root/.n8n-files/.processing
```

### 為什麼用 MKV 錄音

m4a 的索引表（moov atom）寫在檔案結尾，ffmpeg 中途被中斷就沒機會寫入，整個檔案損壞無法修復（錯誤碼 `0xC00D3707`）。MKV 是串流寫入格式，中途斷電最多只損失最後幾秒。錄音結束後再用 `-c copy` 轉封裝為 m4a，純封裝不重新編碼，三小時的檔案約 10-30 秒完成。

### Whisper 幻覺抑制

靜音或環境雜音片段可能讓 Whisper 進入重複迴圈，輸出大量無意義文字。雙層防禦：

**API 參數：**
```
vad_filter=true
condition_on_previous_text=false
temperature=0
compression_ratio_threshold=2.4
```

**JavaScript 後處理：**
```javascript
function cleanHallucinations(text) {
  let cleaned = text.replace(/(.{2,10}?)\1{3,}/g, '$1');
  cleaned = cleaned.replace(/(.)\\1{5,}/g, '$1');
  return cleaned.trim();
}
```

### 為什麼不用 Local File Trigger

WSL2 的 Docker Volume 在 Windows 端寫入檔案時，不會觸發 Linux 的 inotify 事件，所以 n8n 的 Local File Trigger 節點完全失效。改用 Schedule Trigger 每分鐘執行 `find` 指令掃描，沒有任何依賴，完全可靠。

## 啟動腳本

每次重開機後執行 `start_automation.bat`，會自動：

1. 確認 Docker Desktop 是否執行，若沒有則啟動。
2. 在正確的專案目錄下執行 `docker compose up -d`。
3. 輪詢確認 n8n 是否就緒。
4. 自動開啟瀏覽器到 `http://localhost:5678`。

> **注意**：啟動腳本必須先 `cd` 到專案目錄再執行 `docker compose`。若直接在其他目錄執行，Docker 會掛載到錯誤路徑，建立新的空資料庫，導致所有 Workflow 消失。

## 檔案結構

```
lecture-autopilot/
├── Dockerfile                  # 自建 n8n 映像，內含靜態 FFmpeg
├── docker-compose.yml          # 服務編排（需修改 Obsidian 路徑）
├── docker-compose.example.yml  # 範本
├── recorder.py                 # Windows 錄音前端（需修改裝置名稱）
├── workflow.json               # n8n Workflow 匯出檔
├── start_automation.bat        # 一鍵啟動腳本
├── start_automation.sh         # 啟動邏輯（被 bat 呼叫）
├── clear_flag.bat              # 手動清除 .processing 旗標
├── categories.txt.example      # 課程類別範本
├── .gitignore
└── README.md
```

目錄（不進版本控制）：

```
├── n8n_data/                   # n8n 資料庫與設定
├── audio_input/                # 音檔輸入目錄
├── whisper_models/             # Whisper 模型快取
└── backups/                    # SQLite 自動備份
```

## Troubleshooting

**Whisper API 回傳 500**

模型尚未預載，或傳入完全靜音片段。先透過 Swagger UI 執行 `POST /api/ps/Systran%2Ffaster-whisper-large-v3` 預載模型。靜音片段 crash 是正常行為，在 n8n Whisper 節點 Settings → On Error 改為 **Continue (using error output)** 即可跳過。

**ASR 輸出大量重複文字**

`compression_ratio_threshold` 設定過低（不能是 `1.0`，應為 `2.4`），或 n8n 內部 Binary 欄位名稱不固定。在 Code 節點加入：
```javascript
binary: { data: Object.values(item.binary)[0] }
```

**find 偵測不到 Syncthing 同步的檔案**

Syncthing 保留原始修改時間，新同步的檔案時間戳可能比參考點更舊。改用 `-mmin` 而非 `-newer`：
```bash
find /root/.n8n-files -name "*.wav" -not -path "*/temp_chunks/*" -mmin -2 | head -1
```

**重開機後 Workflow 全部消失**

確認 `docker-compose.yml` 有 `N8N_USER_FOLDER=/home/node`，且啟動腳本有先 `cd` 到專案目錄。對比容器內的 `database.sqlite` 大小，幾百 MB 才是正確掛載，幾百 KB 表示建了新的空資料庫。

**Whisper 容器 CUDA 錯誤**

WSL2 重啟後 GPU context 需要完整重開機（不是休眠後喚醒）才能恢復。重開後在 Docker Desktop 重新確認 WSL Integration 設定。

**麥克風有訊號但錄音靜音**

多半是筆電的硬體隱私快捷鍵（Fn + 麥克風鍵）被誤觸，在系統層級切斷麥克風輸入。重新按一次快捷鍵解除。

## 已知限制

- 靜音或強雜音片段仍可能有殘餘幻覺，即使雙層過濾後。
- Schedule Trigger 每分鐘掃描一次，最長有 60 秒等待才開始處理。
- Gemini 節點重試間隔最短 5 秒（受 n8n 實例限制，建議值 60 秒無法設定）。
- 會議模式無講者識別（Speaker Diarization）。
- 強依賴 NVIDIA GPU，無 GPU 環境無法使用。

## 授權

Apache-2.0 license — 詳見 [LICENSE](LICENSE)。