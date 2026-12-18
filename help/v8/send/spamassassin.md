---
product: campaign
title: SpamAssassin
description: 瞭解如何使用SpamAssassin設定電子郵件垃圾郵件偵測
feature: Email, Deliverability
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 8be6836d-f7dc-4199-b2b2-b6a9cac9d162
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: 50d1fd2e-0fc9-5627-bbc9-02dbc9d15e08
    internal-label: Email
  - id: 63876777-85c3-57e1-a2da-81f02956c63c
    internal-label: Deliverability
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '354'
ht-degree: 2%
---
# SpamAssassin{#spamassassin}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何在[預覽]索引標籤中選取收件者，並閱讀[點數/規則/說明]區段，以便您可以對電子郵件評分，並檢視郵件是否具有被視為垃圾郵件的風險。

>[!ENDSHADEBOX]

Adobe Campaign可設定為搭配[SpamAssassin](https://spamassassin.apache.org){target="_blank"} （用於電子郵件垃圾郵件篩選的協力廠商服務）使用。 這可讓您對電子郵件評分，以判斷郵件是否在收到時遭到的反垃圾郵件工具視為垃圾郵件的風險。

SpamAssassin運用各種垃圾郵件偵測技術，包括：

* DNS型和模糊總和型垃圾郵件偵測
* 貝葉斯篩選
* 外部計畫
* 封鎖清單
* 線上資料庫

>[!NOTE]
>
>必須在Adobe Campaign應用程式伺服器上安裝和設定SpamAssassin。 如需詳細資訊，請聯絡您的Adobe代表。
>
>管控元素是否為垃圾郵件的規則，可透過SpamAssassin進行管理，並可由具有許可權的管理員編輯。

## 在Campaign中使用SpamAssassin {#using-spamassassin}

建立電子郵件傳遞並定義其內容後，請遵循下列步驟來評估風險。

如需建立和設計傳遞的詳細資訊，請參閱此[頁面](defining-the-email-content.md)。


1. 移至 **[!UICONTROL Preview]** 索引標籤。
1. Select收件者以預覽您的傳遞。

   ![開啟收件者清單的[傳遞預覽]索引標籤，以選擇反垃圾郵件檢查的收件者](assets/s_tn_del_preview_spamassassin_recipient.png)

   >[!NOTE]
   >
   >如果您未選取收件者，則無法執行反垃圾郵件檢查。

1. 警告訊息會提供測試的結果。 如果偵測到高風險等級，會顯示下列警告訊息：

   ![預覽標籤警告：反垃圾郵件檢查偵測到此電子郵件有高風險，包含更多連結](assets/s_tn_del_preview_spamassassin_ko.png)

1. 按一下警告旁的&#x200B;**[!UICONTROL More...]**&#x200B;連結。
1. 選取 **[!UICONTROL Anti-spam checking]** 索引標籤。
1. 移至&#x200B;**[!UICONTROL Points / Rule / Description]**&#x200B;區段以檢視此風險的原因。

   ![反垃圾郵件檢查索引標籤，包含垃圾郵件分數、最高授權分數以及分數/規則/說明清單](assets/s_tn_del_msg_spamassassin_ko.png)

>[!NOTE]
>
>每次您按一下&#x200B;**[!UICONTROL Anti-spam checking]**，就會呼叫SpamAssassin服務，並再次分析郵件以進行反垃圾郵件偵測。 再次執行反垃圾郵件分析前，請確定您已變更內容。
