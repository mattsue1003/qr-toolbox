# QR 工具箱

產生「掃描後直接完成一件事」的 QR code。單一 HTML 檔，不連網也能用，資料只在瀏覽器裡處理，不會上傳。

網站：https://mattsue1003.github.io/qr-toolbox/

| 用途 | 掃描後 |
|---|---|
| 通訊錄 | 把聯絡人加進手機 |
| 撥電話 | 跳出撥號畫面，按一下就撥出 |
| 行事曆 | 把活動排進手機內建行事曆（可設提醒），或改成用 Google 日曆開啟；另可下載 .ics 檔 |
| Wi-Fi | 加入無線網路，不用念密碼 |
| 地圖導航 | 打開地圖並找到這個地點 |
| 網址 | 打開網頁 |

每一種都可以放大給對方掃、下載成 PNG、列印。除了 Wi-Fi 密碼，填過的資料會留在這台裝置的瀏覽器，方便下次使用。

## 使用提醒

- 不要填病人資料、身分證字號或個人密碼。
- Wi-Fi 的 QR code 內含密碼，只貼在該讓人連線的地方。
- 行事曆有兩種：「手機內建的行事曆」iPhone 相機最順，部分 Android 相機掃不出來；「Google 日曆」Android 最順，要連網並登入 Google 帳號，提醒時間用對方 Google 日曆的預設值。都不行時用「下載行事曆檔」。

## 來源與授權

- QR code 產生：[qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator)（MIT 授權），已內嵌在 `index.html`。
- 設計：鍾孟修 職能治療師（愛迪樂）
