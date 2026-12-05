---
title: "NetYield Docker 掛機教學：分享閒置頻寬，依流量賺取 USDC"
date: 2026-12-05
categories: [bot]
tags: [Docker, 網路賺錢, 掛機, 被動收入, 頻寬分享, NetYield, USDC, Solana]
description: "介紹 NetYield 頻寬分享服務、收益計算方式與風險，並提供 AMD64 / ARM64 Docker 部署指令。收益依實際核准流量計算，並非固定收入。"
image: /assets/images/bot/netyield/banner.webp
written_by: 機掰雞
lang: zh-TW
---

![NetYield 封面圖](/assets/images/bot/netyield/banner.webp)

**NetYield** 是一個頻寬分享服務。安裝用戶端後，NetYield 可能會在有合適需求時，將核准的網路流量經由你的裝置傳送；平台依實際驗證的流量記錄收益，符合資格的餘額可申請以 **Solana 網路 USDC** 提領。

本篇使用官方 Docker image `netyield/peer-client` 示範部署，支援 Linux AMD64 與 ARM64。

> 📢 **先了解收益與風險**
>
> 裝置保持在線不代表一定有流量或收入。需求會受地區、連線品質、網路類型與帳戶資格影響。分享頻寬也代表第三方核准流量可能經由你的網路傳送，請先確認你有權使用並分享該網路，並閱讀官方服務條款與可接受使用政策。

---

## 💰 NetYield 如何計算收益？

NetYield 依照**實際核准並驗證的傳輸流量**計算收益，而不是單純按在線時間付費。官方目前列出不同連線類型的參考費率：

| 連線類型 | 官方頁面列出的參考費率 |
| --- | ---: |
| 家用網路（Residential） | US$0.10 / GB |
| 行動網路（Mobile） | US$0.20 / GB |
| 主機／資料中心（Hosting / Datacenter） | US$0.05 / GB |

費率與實際收益可能依帳戶、連線分類、地區和政策而異，請以登入後儀表板顯示的記錄為準。官方也明確說明**不保證流量、固定收入或固定付款頻率**；沒有合適需求時，即使節點在線也可能沒有可計費流量。

---

## 📝 註冊與取得 API Key

1. 透過[我的 NetYield 下線連結](https://netyield.io/register?ref=MEMV_PZ)建立帳號並登入。
2. 在左側選單點選 **API Keys**。
3. 在 **Key name** 輸入名稱（可自行命名），再按 **Generate API key**。

![NetYield API Keys 頁面：選擇 API Keys、填寫 Key name 並產生金鑰](/assets/images/bot/netyield/img_1.webp)

4. API Key 產生後，複製並妥善保存；稍後部署時將指令中的 `YOUR_API_KEY` 換成自己的 Key。

![NetYield API Key 產生完成畫面](/assets/images/bot/netyield/img_2.webp)

API Key 等同裝置的連線憑證，請勿公開貼上或提交到程式碼倉庫。如有外洩，請至 Dashboard 撤銷並重新建立。

---

## 🔗 官方連結

- 🌐 [NetYield 官方網站](https://netyield.io/)
- 📥 [官方下載與 Docker 說明](https://netyield.io/downloads)
- ❓ [官方 FAQ](https://netyield.io/faq)
- 📈 [收益與費率說明](https://netyield.io/earn)
- 🐳 [Docker Hub：netyield/peer-client](https://hub.docker.com/r/netyield/peer-client)
- 📜 [服務條款](https://netyield.io/terms) · [可接受使用政策](https://netyield.io/acceptable-use)

---

## 🐳 Docker 部署方式

以下是官方提供的單一裝置 Peer Client 指令，適用於 Linux AMD64 / ARM64。Docker 會依主機架構選擇映像版本，不需要額外開放入站連接埠或使用 privileged 模式。

先將 `YOUR_API_KEY` 替換成 Dashboard 的 Provider API Key：

```bash
docker pull netyield/peer-client:latest

docker run -d \
  --name netyield \
  --restart unless-stopped \
  --hostname netyield-docker \
  -e NETYIELD_API_KEY=YOUR_API_KEY \
  -v netyield-data:/var/lib/netyield \
  --read-only --tmpfs /tmp:size=16m,mode=1777 \
  --cap-drop ALL --security-opt no-new-privileges:true \
  --log-opt max-size=10m --log-opt max-file=3 \
  netyield/peer-client:latest
```

查看啟動記錄：

```bash
docker logs --tail 100 -f netyield
```

`netyield-data` volume 會保留裝置身分資料。若要部署多台裝置，請替每台使用不同的 volume；不要共用同一份裝置身分。

---

## 💵 提領方式

官方說明支援透過 Dashboard 設定 Solana 錢包，再用 USDC 申請提款。申請須符合帳戶資格並經審核；最低提領額、審核條件與處理時間可能因帳戶或地區而不同。請確認錢包地址及網路正確，並以 Dashboard 最新資訊為準。

---

## ⚠️ 使用前注意事項

- **在線不等於有收益：** 收益來自符合條件的已驗證流量，需求不足時可能沒有收入。
- **你的 IP 會參與服務：** 官方隱私說明提到，服務可能處理 IP、約略網路／地理資訊、ISP／ASN、裝置連線狀態與流量記錄等資料。
- **確認網路使用權：** 只在你有權分享的網路與裝置上執行，並遵守網路服務商、所在地規範及 NetYield 可接受使用政策。
- **先小規模觀察：** 建議先用一台裝置確認連線狀態、流量分類和 Dashboard 記錄，再決定是否持續運行。
- **妥善保管憑證：** 不要將 API Key 放進公開貼文、截圖或公開倉庫。

NetYield 的收入取決於流量需求與審核結果，請將頁面上估算值視為參考，不要當作保證收益。
