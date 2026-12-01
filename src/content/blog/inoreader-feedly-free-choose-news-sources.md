---
title: "受夠被演算法餵新聞？我用 Inoreader、Feedly 免費版自己挑新聞來源"
description: '現成的新聞聚合工具其實也很好用，比起自己從頭製作相似工具。'
author: '' # 留空會自動用 site.toml 的 profile.name，只有代筆/共筆才需要填
date: "2026-12-01T08:39:10.695Z" # 發布日

### Optional
### 會顯示在發布日期後面，並寫進 article:modified_time 與 JSON-LD 的 dateModified，
### 讓讀者與 AI/搜尋引擎判斷新鮮度
updatedDate: ''
draft: false
sticky: false
heroImage: '../../assets/figure/blog/inoreader-feedly-free-choose-news-sources/cover.jpg'
ogImage: '' # 社群分享用的預覽圖，留空會自動 fallback 用 heroImage，兩者都沒有才用全站預設圖
showHeroImage: false

### 只有「這篇文章曾經/同時發在別的平台」時才填，
### 填入那個原始網址，會覆蓋這頁的 <link rel="canonical">，告訴搜尋引擎正本在那邊。
### 自己原創、只發在這裡的文章留空即可（會自動指向這頁自己）
canonicalUrl: ''
tags: ["RSS", "Inoreader", "Feedly"]
categories: ["生活議題"]
series: []
comments: true
sidebar:
  enable: true

  ### TOC 對 AEO 特別關鍵，因為 AI 摘要工具（Google AI Overview、Perplexity 等）很依賴標題階層去切出「這段在回答什麼問題」，
  ### 之後正文一定要搭配 H2/H3 才有用，光開啟 toc 沒用。
  toc: true
  relatedPosts: true
---
## Edge 的新聞摘要與期望有落差

我是個習慣使用 Edge 作為個人瀏覽器之用的使用者，過去上班期間，常透過「msn 索引」頁面瀏覽新聞。但我習慣依照個人偏好有意識地選擇資料來源，因此會有些管道理論上在 Edge 提供的「封鎖的清單」完成設定後，不應該再出現，但有時候設定會跑掉，以前封鎖的資訊管道又捲土重來。在出現這類狀況約 3 次之後，一開始是打算找 AI 協作靠自己建立個人新聞篩選工具，但我發現其實市面上已經有成熟商品可以滿足我的需求。比方說 Inoreader, Feedly。

![明明在edge的msn新聞摘要裡篩選掉東森新聞了卻依然出現](../../assets/figure/blog/inoreader-feedly-free-choose-news-sources/01-1.png)

![edge msn 的使用者封鎖來源清單](../../assets/figure/blog/inoreader-feedly-free-choose-news-sources/2.png)

## Inoreader, Feedly 是什麼？

若以 Copilot AI 的回答，它們是內容管理、新聞聚合工具。

> 支援 Web 與行動端的 RSS/Atom 新聞聚合與內容管理工具，可將來自不同網站、社群媒體、YouTube、Podcast 等多元資訊源，藉由 RSS 訂閱，整合到一個統一介面，並提供過濾、分類、自動化與協作等功能。

簡單來說，現在資訊管道有太多太多地方了，舉凡新聞媒體、YouTube、Podcast、政府網站，當然，也有社群軟體（X, Facebook, Threads, Instagram, etc.），資料來源四散各地，但我很懶，只想有個地方直接整合進來，同時也想讓**我的注意力由我自己主導**，資料來源由我自己安排，而不是被動接收資訊。新聞聚合工具便誕生以達成需求。

## RSS 是什麼？

> 全名為 RDF Site Summary 或 Really Simple Syndication，中文譯作簡易資訊聚合，也稱聚合內容，是一種訊息來源格式規範，用以聚合多個網站更新的內容並自動通知網站訂閱者。參考自維基百科

白話來說，就是將我有興趣的資訊管道與我的電腦之間建立一位郵差，只要資訊管道有最新資訊，郵差就會盡力在第一時間將資訊傳到我的電腦。

## Feedly 免費版侷限

![Feedly 的免費板可用範圍](../../assets/figure/blog/inoreader-feedly-free-choose-news-sources/3.png)

- 收費與權限：[Feedly](https://feedly.com/i/pro?utm_source=feedly&utm_campaign=profile_popup)
- RSS Feed 使用可達 100 個
- Folder 設定達 3 類

起初我選擇使用 Feedly，因為是最有名（或說廣告打最兇），介面整潔乾淨。一開始使用都很方便，我只要能找到資訊來源的 RSS，或甚至直接提供來源的關鍵字、網址連結，就能順利建立取得資訊的橋樑。

![Feedly 的使用介面](../../assets/figure/blog/inoreader-feedly-free-choose-news-sources/4.png)

但當我想建立第四個類別時，免費版已經不敷需求，必須往上升級成付費版才能建立更多類別。於是我開始尋找其他類似工具 — Inoreader。

![Feedly 在欲增加第四類時會被告知需升級為付費版](../../assets/figure/blog/inoreader-feedly-free-choose-news-sources/5.png)
Feedly 在欲增加第四類時會被告知需升級為付費版

## Inoreader 免費版

- 收費與權限：[Inoreader](https://www.inoreader.com/upgrade/feature/from_tree) 查於 2026/12/1
- RSS Feed 上限：150 個
- Folder 設定數量：無上限

![Inoreader 的使用介面](../../assets/figure/blog/inoreader-feedly-free-choose-news-sources/6.png)

## 免費版的最大差別

|  | Feedly | Inoreader |
| --- | --- | --- |
| RSS 使用數量 | 100 | 150 |
| Folder 設定上限 | 3 | 無限 |
| 介面美感 | ★★★★☆ | ★★★☆☆ |
| UI/UX | ★★★★☆ | ★★☆☆☆ |

如果你不想花錢但想得到最多功能，Inoreader 是你的唯一選擇。

## 習慣改變後的收穫

### 選擇資訊管道的依據

因應每個人的資訊閱讀偏好而變，我自己是期望議題可以獲得更具有深度討論，因此我加入了「報導者、上下游新聞」；同時也擔心會錯過具有時效性的最新新聞，所以也搭配「公視」彌補即時新聞的漏洞；為了獲得科技趨勢與新知，所以我又找了主流的幣圈新聞媒體「動區動趨和鏈新聞」，至於 INSIDE 和數位時代則是我個人偏好，對於這兩家的新聞有一定的信任度而收錄進來。至於 CoinDesk, Farnam Street 則是英文圈的資訊獲取管道（雖然不常點閱，但放著慢慢習慣它們的存在，依然會偶點閱讀順便練習閱讀能力啦哈哈）。

### 分類類別的定義

我建立了五種種類：

1. Event：從政府官網取得第一手活動資訊
2. Tech：科技新聞，包含加密貨幣、科技類別
3. News：綜合新聞，也包含深度報導的媒體
4. Blog：收錄理想創作者的部落格
5. UI/UX：個人想特別了解的 UI/UX 領域資訊

其中 Tech 和 News 是有調整過新聞來源的，一開始數位時代和 INSIDE 是放在 News，但發現他們的新聞更多是討論科技與趨勢相關，基於我個人的解讀與閱讀習慣，最後是將數位時代和 INSIDE 這兩類放入 Tech 類別。

![我個人在 Inoreader 的使用畫面](../../assets/figure/blog/inoreader-feedly-free-choose-news-sources/7.png)

### 使用新聞聚合工具的好壞

**壞處是：資訊爆炸，其實會有點消化不良**。尤其若你跟我一樣不喜歡有**未讀 +99** 的提示字眼。這部分的話我會告訴自己選擇有興趣的文章細讀，其他新聞至少瀏覽過標題也無妨，適當放過自己。

**好處是：我能自己決定接收資訊的媒體**，當個人的媒體識讀設定完成後，相較於以往得時時刻刻有意識地篩選資訊，現在可以以更有安全感的心態點擊新聞。由於我個人的媒體偏好，因此媒體撰寫的新聞也較少對挑起我不必要的情緒，可能是氣憤、恐懼、憤怒。而是相對以理智的方式思考議題（當然，我認為沒有絕對中立的媒體，也會有少數文章使我不理性）。

這是社群媒體的演算法操作下相違背的結果，但我認為這也是作為公民可以思考的面向，即資訊提供與接收，我們要以什麼心態獲得？主動接收與篩選，或者由社群軟體的演算法，使我們被動接收資訊呢？

![真人撰稿](../../assets/figure/Authored-By-Human-Not-By-AI-Badge-white.png)
