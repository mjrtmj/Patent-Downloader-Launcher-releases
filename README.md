# 專利下載器啟動器 — 發佈頁

一個小視窗，列出你電腦上已安裝的專利下載器，顯示各自的版本與是否有新版，
一鍵啟動；尚未安裝或有新版的工具，也可以直接在視窗裡下載並開啟安裝精靈。

**本 repo 只提供安裝檔下載與使用說明**，不含程式原始碼。

> 本軟體為免費軟體、非官方工具，與歐洲專利局（EPO）、美國專利商標局（USPTO）、
> 經濟部智慧財產局（TIPO）、日本特許廳（JPO）無任何隸屬、贊助或背書關係。

---

## 下載

到 **[Releases](../../releases/latest)** 頁面下載最新版的
`Patent-Downloader-Launcher_vX.Y.Z_setup.exe`，雙擊依精靈安裝即可
（安裝後程式名稱顯示為「專利下載器啟動器」；GitHub 附件不支援中文檔名，故下載檔名為英文）。

- 支援 Windows 10 / 11，不需系統管理員權限（安裝到 `%LOCALAPPDATA%\Programs\專利下載器啟動器`）。
- 安裝精靈可勾選「建立桌面捷徑」；開始功能表一定會有捷徑。
- 若出現藍色「Windows 已保護您的電腦」畫面：點「其他資訊」→「仍要執行」。
  這是 Windows 對未購買數位簽章之新程式的預設警告，非病毒偵測；
  每個 Release 頁面均附安裝檔 SHA-256 供自行核對。
- 之後有新版時，啟動器視窗上方會出現「更新啟動器」按鈕；也可以直接下載新版安裝檔覆蓋安裝。

## 支援的工具

| 工具 | 發佈頁 |
|---|---|
| EPO引證案下載器 | [EPO-Downloader-releases](https://github.com/mjrtmj/EPO-Downloader-releases) |
| USPTO審查卷宗下載器 | [USPTO-Patent-FW-Downloader-releases](https://github.com/mjrtmj/USPTO-Patent-FW-Downloader-releases) |
| TIPO審查歷程下載器 | [TIPO-S092-Downloader-releases](https://github.com/mjrtmj/TIPO-S092-Downloader-releases) |
| JPO 卷宗下載器 | [JPO-FW-Download-simulator-releases](https://github.com/mjrtmj/JPO-FW-Download-simulator-releases) |
| GPSS檢索系統 | [GPSS-Search-System-releases](https://github.com/mjrtmj/GPSS-Search-System-releases) |

各工具需用其安裝檔安裝，啟動器才偵測得到（免安裝版不會出現在清單上）。
其他以相同方式安裝的工具，可用附加清單自行加入（只能啟動），見[使用說明](使用說明.md)。

## 主要功能

- **一覽**：每列顯示工具圖示、已安裝版本、最新版狀態（已是最新／有新版／可安裝／無法檢查）。
- **一鍵啟動**：按「啟動」開啟該工具，啟動器本身繼續開著。
- **安裝與更新**：未安裝顯示「安裝」，有新版顯示「更新」；按下先跳確認框，
  確認後下載安裝檔、驗證通過才開啟該工具的安裝精靈（不會靜默安裝，每一步你都看得到）。
- **查詢不打擾**：查詢結果保留 30 分鐘；不會在背景自動輪詢。

詳細操作見 [使用說明.md](使用說明.md)。

## 安全與隱私

- 啟動器**沒有任何金鑰或帳號**，也不讀取、不修改各下載器的設定與金鑰。
- 對外連線只有兩種，皆為未認證的公開請求：向 GitHub 查詢各工具的最新版、下載安裝檔。
  不送出任何使用者資訊，不蒐集使用紀錄。
- 下載的安裝檔必須同時符合 GitHub 發佈頁提供的**位元組數與 SHA-256**，
  且來源網址必須是該工具自己的發佈頁，任何一項不符就刪檔、不執行。
- Windows 登錄檔只讀取（用來找已安裝的工具與版本），不寫入。

## 已知限制

- 只認得以 Inno Setup「每位使用者安裝」方式裝好的工具；手動複製或免安裝版不會被偵測到。
- GitHub 未認證查詢每小時限 60 次，短時間狂按「重新檢查」可能暫時顯示「無法檢查」，約一小時後恢復。
- 安裝檔未購買程式碼簽章，首次執行可能出現 SmartScreen 警告（見上方「下載」）。

## 授權

免費使用；著作權與再散布限制見 [LICENSE.txt](LICENSE.txt)，
內含之第三方元件見 [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt)。
