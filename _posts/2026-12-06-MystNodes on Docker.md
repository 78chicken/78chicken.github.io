---
title: "MystNodes 介紹與節點綁定教學：從註冊到認領 Node，附 Docker CLI"
date: 2026-12-06
categories: [bot]
tags: [Docker, 網路賺錢, 掛機, 被動收入, 頻寬分享, MystNodes, Mysterium, MYST, DePIN]
description: "從 MystNodes 註冊、取得 API Key，到把已運行的 Mysterium Node 認領進 Dashboard，並介紹 Polygon 錢包設定與 Linux Docker CLI 啟動方式。"
image: /assets/images/bot/mystnodes/banner.webp
written_by: 機掰雞
lang: zh-TW
---
![MystNodes 封面圖](/assets/images/bot/mystnodes/banner.webp)
**MystNodes** 是 Mysterium Network 的節點管理平台。使用者運行 Mysterium Node，提供可用的網路頻寬給網路服務使用，再透過 MystNodes.com Dashboard 綁定及查看節點狀態、流量與收益。

本文依照實際操作順序，從註冊帳號、取得 API Key 開始，接著把已運行的 Node 加入 Dashboard，最後附上 Docker CLI 啟動指令。

> 📢 **小記**
>
> MystNodes 已經運行多年，機掰雞最近才開始使用並整理這篇教學。如果你的 Node 已經啟動，從下方的 Dashboard 認領步驟開始即可；還沒啟動 Node 的話，Docker CLI 指令放在文末。

---

## 🧠 MystNodes 是什麼？

MystNodes.com 是管理 Mysterium Node 的 Dashboard。Mysterium Network 會將節點提供的頻寬用於網路服務；節點營運者可在 NodeUI 選擇可提供的服務類型，並查看連線工作階段、資料傳輸、節點健康狀態與收益。

官方列出的服務類型包含：

- **B2B VPN／資料傳輸**：企業客戶的 VPN、串流或資料傳輸流量。
- **B2B Data Scraping**：企業資料擷取流量。
- **Public**：開放給整個網路使用的流量。
- **VPN**：Mysterium VPN 使用者的流量。

收益取決於實際經過節點的流量、地區需求與連線品質，節點在線不代表保證有固定收入。服務流量類型可在 NodeUI 設定，開始前請先了解各類流量的用途與風險。

---

## 1️⃣ 註冊帳號並取得 API Key

👉 [使用我的 MystNodes 推薦連結註冊，成為我的下線](https://mystnodes.co/?referral_code=cx03SIPrEBnstJG4VTPLFCGcI61wZqo4fhQZedEw)

註冊完成後，登入 [MystNodes Dashboard](https://my.mystnodes.com/)，前往 **Settings → General**。在這裡可以複製 **API Key**，稍後貼到 NodeUI；同一頁也能設定 **Wallet Address**。

![MystNodes Dashboard 的 Settings 頁面，可複製 API Key 並設定 Wallet Address](/assets/images/bot/mystnodes/img_1.webp)

API Key 是帳號連結憑證，請妥善保管。Wallet Address 請使用支援 Polygon 網路的地址；下方會再說明錢包選擇。

---

## 2️⃣ 把已運行的 Node 加入 Dashboard

### 步驟一：開啟 NodeUI

在瀏覽器輸入節點所在主機的位址：

- Node 就在目前這台電腦：`http://localhost:4449`
- 從同一個區域網路連線：`http://<節點的區域網路 IP>:4449`，例如 `http://192.168.1.20:4449`

Docker Node 需要有發布 `4449` 連接埠，才能開啟 NodeUI。若連接埠綁定在 `127.0.0.1`，只能從節點主機本機開啟；要從區域網路使用，需綁定區域網路介面並限制防火牆來源。遠端管理可使用 VPN 或 SSH Tunnel，不要把管理介面直接暴露在未受保護的公網上。

### 步驟二：認領 Node 並設定結算錢包

1. 打開 NodeUI 的 **Settings**。
2. 將 Dashboard 的 API Key 貼到 **API key** 欄位，按 **Claim on my.mystnodes.com**。
3. 在同一個 Settings 頁確認 **Settlement wallet**，填入要接收該 Node 結算收益的 Polygon-compatible 錢包地址。
4. 回到 [MystNodes Dashboard](https://my.mystnodes.com/)，重新整理節點列表，確認該 Node 已顯示在帳號中。

若 Dashboard 尚未顯示節點，先確認 NodeUI 的 Node 狀態正常、API Key 無誤，再稍候重新整理。第二張截圖也標出 API key、認領按鈕和 Settlement wallet 的位置。

![MystNodes NodeUI Settings 頁面，可貼上 API Key、認領 Node 並設定 Settlement wallet](/assets/images/bot/mystnodes/img_2.webp)

---
## 3️⃣ Docker CLI：啟動 Myst Node

如果你還沒有運行中的 Node，可以在 Linux 主機執行以下指令。`myst-data` 是用來保存節點設定與身分資料的 Docker named volume；更新或重建容器時請沿用相同 volume。指令將 NodeUI 綁定在本機 `127.0.0.1`，不會直接對外開放。

`--agreed-terms-and-conditions` 代表同意官方服務條款。執行前請先閱讀並確認條款；Node 啟動後，回到上方步驟開啟 NodeUI，輸入 API Key 並認領到 Dashboard。

```bash
docker pull mysteriumnetwork/myst:latest

docker run -d \
  --cap-add NET_ADMIN \
  --name myst \
  --restart unless-stopped \
  -p 127.0.0.1:4449:4449 \
  -v myst-data:/var/lib/mysterium-node \
  docker.io/mysteriumnetwork/myst:latest \
  service --agreed-terms-and-conditions
```
---
## 👛 Wallet 怎麼選？

節點結算使用 **Polygon 網路上的 MYST**。請使用你自己能控制、支援 Polygon／ERC-20 的錢包地址，並確認 Dashboard 的 **Wallet Address** 與 NodeUI 的 **Settlement wallet** 都設定正確。如果希望兩處收益都進同一個錢包，可在兩個欄位填入同一個 Polygon 地址。

官方列出的選項包括 **MetaMask、Trust Wallet、MEW、MyCrypto、Trezor、Ledger** 等支援 ERC-20 的錢包。**OKX Web3 Wallet** 也支援 Polygon 網路，可作為自主管理錢包使用；若錢包沒有顯示 MYST，請先切換到 Polygon，再參照[官方 MYST 代幣資訊](https://help.mystnodes.com/en/articles/8004186-adding-myst-token-to-metamask-on-the-polygon-mainnet)加入代幣。

設定前後請再次核對地址與網路；不要將助記詞或私鑰交給任何人。建議先確認一筆小額結算成功，再長期使用該地址。

---

## 💰 收益與結算

NodeUI 與 MystNodes Dashboard 都可查看節點表現及收益。實際收益會隨需求、流量、地區及連線狀況變化，沒有固定保證。

官方說明目前以 **MYST** 計算節點收益；未結算收益累積到 5 MYST 時會自動結算，也可在 NodeUI 手動結算。官方說明列有結算服務費及 Polygon 網路交易費，細節可能調整，請以官方 Dashboard 與說明中心最新資訊為準。


## ⚠️ 執行前注意事項

- **頻寬分享會使用你的網路出口 IP：** 了解所選服務類型，並確認符合你的網路服務商條款與所在地規範。
- **從保守設定開始：** 官方提供不同流量類型，也建議偏好較保守流量的使用者先考慮已驗證的 B2B 服務；啟用 Public 或 VPN 前，請先評估自己的風險承受度。
- **保護 NodeUI：** 管理介面使用 `4449` 連接埠，不要在防火牆未限制的情況下直接公開到網際網路。
- **備份節點資料：** Node 身分與設定存放在資料目錄中。重建容器或搬移主機前，先備份並沿用原本的資料。
- **收益不固定：** 節點運行時間不等於固定報酬，流量需求與節點品質都會影響實際收益。

---

## 🔗 官方連結

- 🌐 [MystNodes 官方網站](https://www.mystnodes.com/)
- 📊 [MystNodes Dashboard](https://my.mystnodes.com/)
- 🗝️ [Dashboard 個人頁／API Key](https://my.mystnodes.com/me)
- 📖 [官方說明中心：MystNodes.com 與節點連結](https://help.mystnodes.com/en/articles/8005398-what-is-mystnodes-com)
- 🖥️ [官方說明中心：NodeUI 管理與登入方式](https://help.mystnodes.com/en/articles/8006125-node-ui-management)
- 👛 [官方說明中心：支援的 Polygon 錢包與變更方式](https://help.mystnodes.com/en/articles/8050789-how-to-change-your-wallet-address)
- 🪙 [官方說明中心：Polygon 上的 MYST 代幣資訊](https://help.mystnodes.com/en/articles/8004186-adding-myst-token-to-metamask-on-the-polygon-mainnet)
- 🐳 [官方說明中心：Linux Docker Node](https://help.mystnodes.com/en/articles/3777670-running-a-mystnodes-as-docker-image-on-linux-host)
- 🦊 [OKX Web3 Wallet 支援網路](https://www.okx.com/en-us/help/how-do-i-manage-my-wallet-web)
- 🪙 [OKX 的 MYST 資訊頁](https://www.okx.com/en-us/price/mysterium-myst)
- 🐳 Docker image：[mysteriumnetwork/myst](https://hub.docker.com/r/mysteriumnetwork/myst)


