# 國中生數位特徵與憂鬱變化之因果推論：一階差分與負對照暴露分析

**隊名**：你好布丁狗　**團隊成員**：謝柏陞、曾華睿、李祐君

本專案為「2026 資料科學漫步」競賽作品，**榮獲優選獎與最佳海報獎**。

本研究以 TIGPS（臺灣數位世代青少年的成長歷程追蹤研究）國中學生問卷第一波（國七，2023）與第二波（國八，2024）資料進行次級分析，探討青少年數位生活型態（網路成癮、上網學習自律、數位素養、上網時間、網路因應、網路自我、現實自尊、網路社會比較、數位近用、上網動機等）的變化，是否導致憂鬱程度的變化。

研究採 **一階差分（First difference, FD）**，將同一名學生兩波的測量相減，消去不隨時間改變的未觀測混淆因子；並以第二波的自變數作為 **負對照暴露（Negative control exposure, NCE）**，檢驗單一時間點的分析是否受到未觀測的穩定特質混淆。

## 內容

**線上閱讀**：[完整報告](https://utauorca.github.io/2026-Data-Science-Prom/plan2_report_full.html)｜[AI 使用說明](https://utauorca.github.io/2026-Data-Science-Prom/ai_assistance_statement.html)｜[海報](https://utauorca.github.io/2026-Data-Science-Prom/poster.pdf)

| 檔案 | 說明 |
|------|------|
| `poster.pdf` | 競賽海報（比賽時版本） |
| `plan2_report_full.html` | 完整報告：研究動機、資料說明與 EFA 降維、EDA、補值、FD 與 NCE 分析、結果與討論。用瀏覽器直接開啟即可閱讀，程式碼預設摺疊、可展開檢視 |
| `plan2_report_full.qmd` | 完整報告的 Quarto 原始檔，含從原始資料到最終結果的全部 R 程式 |
| `ai_assistance_statement.html` | AI 使用說明：資料處理與報告撰寫過程中，哪些部分由研究者決定、哪些由 AI 協助，以及如何查核 |

建議閱讀順序：先看 `poster.pdf` 了解研究概要，再看 `plan2_report_full.html` 的完整方法與結果。

## 海報與完整報告內容不一致的說明

完整報告是比賽結束後，針對所使用的方法以及缺失值補值的性質重新檢視並修訂的版本，因此**海報與完整報告的內容、數字不一致是正常的**。主要差異包括：

| | 海報（比賽時） | 完整報告（賽後修訂） |
|---|---|---|
| 自變數 | 19 個，含親子上網互動等家庭特徵 | 14 個數位相關特徵，不使用父母題 |
| 分析樣本 | 8,319 位兩波配對學生 | 4,237 位 wave1 有作答數位行為構念的學生 |
| 降維 | — | 以單因素 EFA 負荷與 Cronbach's α 將 55 題合成 8 個特徵 |
| 缺失處理 | 多重插補 | 重新檢視缺失的性質後，國七、國八分開進行多重插補 |

兩者有出入時，請以完整報告（`plan2_report_full.html`）為準。

## 重現分析

`plan2_report_full.qmd` 從 TIGPS 原始資料開始，依序完成兩波配對、分析樣本、EFA 降維、補值、FD 與 NCE 模型。**本 repo 不含任何資料**；要重新執行，需要：

1. 自行向中央研究院「學術調查研究資料庫」（SRDA，<https://srda.sinica.edu.tw/>）申請一般會員，下載以下兩筆資料，將學生問卷 CSV 檔（`TIGPSw1_s.csv`、`TIGPSw2_s.csv`）放在與 `plan2_report_full.qmd` 相同的資料夾：
   - 臺灣數位世代青少年的成長歷程追蹤研究：第一波（D00262），https://doi.org/10.6141/TW-SRDA-D00262-2
   - 臺灣數位世代青少年的成長歷程追蹤研究：第二波（D00268），https://doi.org/10.6141/TW-SRDA-D00268-1
2. 安裝 Quarto 與 R，以及所需的 R 套件：

   ```r
   install.packages(c("psych", "readr", "mice", "sandwich", "knitr", "rmarkdown",
                      "dplyr", "tidyr", "ggplot2", "patchwork", "scales",
                      "systemfonts", "Hmisc", "DataExplorer"))
   ```

3. 執行 `quarto render plan2_report_full.qmd`。第一次執行會進行多重插補，約需數分鐘；結果會存成 `.rds` 檔，之後再執行會直接讀取。

## 資料使用聲明

TIGPS 資料須向 SRDA 申請取得，內含未成年受訪者之敏感題項（包含憂鬱症狀）。依資料使用規範，本 repo **不包含原始資料，也不包含任何學生層級的處理後資料**；報告中僅呈現彙總統計結果。

## 資料來源

吳齊殷。臺灣數位世代青少年的成長歷程追蹤研究：第一波（D00262）、2024 第二波（wave2）（D00268）【原始數據】。取自中央研究院人文社會科學研究中心調查研究專題中心學術調查研究資料庫。
