# ACE-Music-V1-Flash × ComfyUI 免費 Google Colab T4 一鍵實戰

> **AI . FREE Lecture（自由團隊）** 教學專案：零顯卡門檻、免付月費訂閱，用免費版 Google Colab Tesla T4（15 GB VRAM）直接跑最新版原生 ComfyUI ＋ 開源 **ACE-Music-V1-Flash**，生成 **48 kHz 立體聲、最長 10 分鐘、支援 30 種語言人聲與純背景音樂**！

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/AI-FREE-Team/Lecture_Notebooks/blob/main/ACE_Music_V1_Flash_ComfyUI_Free_T4.ipynb)

> 💡 **官方總庫**：本筆記本收錄於 [AI-FREE-Team/Lecture_Notebooks](https://github.com/AI-FREE-Team/Lecture_Notebooks)（若上傳至子資料夾，請同步於徽章網址補上資料夾名稱）；搭配完整實測影片請見 YouTube 頻道：[AI . FREE Lecture (@AI.FreeTeam)](https://www.youtube.com/@AI.FreeTeam)！

---

## 快速上手（3 步驟，免寫程式）

1. 點擊上方 **Open in Colab** 按鈕（或將本 Repo 的 `ACE_Music_V1_Flash_ComfyUI_Free_T4.ipynb` 上傳至 Google Colab）。
2. 點選 Colab 上方選單：**`執行階段 (Runtime)` → `變更執行階段類型 (Change runtime type)` → 選擇 `T4 GPU`** → 儲存。
3. 依序點擊儲存格左側的播放鍵 ▶️：
   - **步驟 1**：自動檢查 T4 GPU、安裝最新版原生 ComfyUI（免裝任何第三方外掛）、下載單一 `6.92 GB` INT8 模型檔（約 2 分 20 秒）。
   - **步驟 2**：在背景啟動 ComfyUI 引擎（約 15 秒，免隧道零限流）。
   - **步驟 3**：在互動式表單選擇內建 3 大曲風範例（或填寫你自己的風格與歌詞），一鍵生成 **48 kHz 立體聲 `.mp3`** 並直接在瀏覽器內試聽與下載！

---

## 真實免費 Tesla T4 實測數據

以下數據皆由 **AI . FREE Lecture** 於真實免費版 Google Colab **NVIDIA Tesla T4（15,360 MiB VRAM）** 實機驗證：

| 實測範例曲目 | 歌曲長度 | T4 實測生成耗時 | T4 峰值 VRAM | 說明 |
|---|---|---|---|---|
| 華語流行輕搖滾（中文人聲） | 45 秒 | **97.9 秒**（含首次載入） | **8,537 MB / 15,360 MB** | 咬字自然、副歌情感飽滿 |
| 日系熱血動漫 OP（日文人聲） | 45 秒 | **63.1 秒** | **9,025 MB / 15,360 MB** | 高速雙吉他＋熱血動漫女聲 |
| Lo-Fi 咖啡廳純音樂（免版權 BGM） | 45 秒 | **59.0 秒** | **9,025 MB / 15,360 MB** | 歌詞欄留白即輸出純器樂 |

- **安裝與下載總耗時**：約 **141 秒**（約 2 分 20 秒）。
- **記憶體安全餘裕**：峰值僅約 **8.5–9.0 GB**，在 15 GB 的免費 T4 上保留超過 **6 GB** 餘裕，穩定零 OOM！

---

## 商用授權與避雷提醒

- **商用條款（ACE Music v1 Flash Community License）**：
  - ✅ 個人創作者、YouTuber、Podcast 與年營收 50 萬美元以下中小企業，**可商業使用**生成之音樂作品。
  - ⚠️ 年營收超過 50 萬美元之企業，需依官方授權條款於 30 天內書面通知授權方。
  - ❌ 禁止直接包裝成對外收費之公開 AI 音樂產生平台（SaaS）。
- **目前官方限制（開誠布公）**：
  - 目前尚未支援聲音複製（Voice Clone）、參考音軌風格遷移、局部重唱（Repaint）與分軌匯出（Stems）。
  - `Caption`（曲風說明）與 `Lyrics`（歌詞）合計不得超過 **4,096 字元**；請勿把歌詞寫進 Caption 欄位。
  - 若使用選用的視覺化 ComfyUI 介面，請勿對 `AceMusicFlashGenerateABC` 節點按 `Ctrl+B` 繞過（會造成工作流報錯）。

---

## 官方參考與交流社群

- ComfyUI 官方教學文件：https://docs.comfy.org/tutorials/audio/ace-music/ace-music-v1-flash
- 模型權重來源（HuggingFace）：https://huggingface.co/Comfy-Org/ACE-Music-V1-Flash
- 歡迎加入交流社群：**AI . FREE Team - Community 自由團隊 學習社群**
- 頻道理念：**傳道、授業、解惑——以 AI 為師，讓每個人都能自由掌握最前沿的開源生產力。**
