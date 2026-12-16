# FF14 潛艇航海日誌

[潛艇航海日誌原網站](https://ff14-sub-logbook.vercel.app/) 的非官方 Windows 與 Android 應用程式。查看各艘潛艇的回港時間、設定提前提醒，或用原網站的同步碼在不同裝置查看同一本日誌。

## 下載

更新後第一次開啟程式會顯示「本次更新」，只列出目前版本的變更。關閉後，同一版不會再次顯示。

Windows 更新日誌支援滾輪、拖曳內文與右側滑塊，從系統匣的「查看本次更新」可重讀。

| 平台 | 下載 | 如何選擇 |
| --- | --- | --- |
| Windows 10／11 x64 | [v1.6.4 安裝版 EXE](https://github.com/Akira8878/FF14-Submarine-Logbook/blob/windows-v1.6.4/desktop/downloads/FF14-Logbook-Setup-x64.exe?raw=true) | 一般使用者建議選這個，安裝後會建立捷徑。 |
| Windows 10／11 x64 | [v1.6.4 免安裝版 ZIP](https://github.com/Akira8878/FF14-Submarine-Logbook/blob/windows-v1.6.4/desktop/downloads/FF14-Logbook-Portable-x64.zip?raw=true) | 完整解壓縮到可寫入的資料夾，再開啟 `Logbook.exe`。 |
| Android 7.0 以上 | [Build 32 安裝檔 APK](https://github.com/Akira8878/FF14-Submarine-Logbook/blob/build-32/android/ff14-sub-logbook.apk?raw=true) | 在手機開啟 APK，依 Android 系統提示確認安裝。 |

[版本紀錄](https://github.com/Akira8878/FF14-Submarine-Logbook/releases) · [Windows SHA-256](desktop/downloads/SHA256SUMS.txt) · [Android SHA-256](android/SHA256.txt)

若連結開啟 GitHub 檔案頁，請按 **Download raw file**。請從上表下載對應的安裝檔。Windows 需安裝 .NET Framework 4.8 和 [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/)。Windows 執行檔未簽章，系統可能顯示 SmartScreen 提示。

## 程式更新

玩家版不要求輸入 GitHub Token。程式啟動及每 30 分鐘自動檢查版本，Android 限前景使用期間。收到提示後可選「立即更新」或「稍後更新」。

- **Windows**　按底部「程式更新 → 檢查更新」。開始前請先儲存編輯，更新完成會重新啟動。旁邊的「網站更新」只檢查原網站。
- **Android**　到「設定 → 程式更新 → 檢查」。安裝時請確認系統提示。若手機限制自動啟動，完成後請按「開啟」。

## 設定回港提醒

- **Windows**　到「設定 → 回港提醒」開啟系統通知或提示音。縮小至系統匣可繼續接收提醒，完全結束程式會停止提醒。
- **Android**　到「設定 → 回港提醒 → 回港通知設定」允許通知及精確鬧鐘。可複選回港時及提前 5、10、15、30 分鐘提醒。按「立即模擬回港」可試收一則通知。要測試離開 App 後的提醒，可按「30 秒後發送測試通知」再滑掉 App。

## 資料與隱私

兩版都需要連線至原網站。首次同步前請先備份有資料的日誌，並在新裝置輸入原有同步碼。知道同步碼的人可以查看和修改日誌，請勿把同步碼放在截圖或問題回報中。

Android 的「背景同步航程」預設關閉。電腦與手機連結同一本日誌後，開啟回港通知及背景同步並儲存，手機會使用同步碼約每 15 分鐘向原網站查詢一次，只更新本機提醒。關閉背景同步會刪除背景工作使用的同步碼副本。

省電模式、離線或深度休眠可能延遲同步或通知，過時提醒會略過。需要立即同步時，請開啟手機版確認航程。若從系統設定強制停止，請重新開啟 App。

若要回報問題，請附上作業系統、程式版本及重現步驟。請勿提供密碼、權杖或同步碼。

本專案由玩家製作，與原網站作者及 SQUARE ENIX 無隸屬關係。網站與遊戲素材的權利歸原權利人所有。
