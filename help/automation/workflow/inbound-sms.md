---
product: campaign
title: 傳入簡訊
description: 深入瞭解傳入簡訊工作流程活動
feature: Workflows, Channels Activity
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 2c12c45b-4429-4e60-bc96-ff70a95d4c9e
TQID: 'https://experienceleague.adobe.com/ZZcWkqyokq5qWLAHGLW7TNJimNc5a9MUEQkSr0fgKgc'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: fcb46c0f-76e1-48bc-9dd0-fcf9d97526cf
    internal-label: Workflows
  - id: bce277d1-7efa-48d8-9a1b-b588bb45ba1c
    internal-label: Channels Activity
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '180'
ht-degree: 3%
---
# 傳入簡訊{#inbound-sms}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何選取簡訊路由的外部帳戶，並設定指令碼、排程和到期索引標籤，以便您可以從外部帳戶下載及處理文字訊息。

>[!ENDSHADEBOX]

**傳入SMS**&#x200B;活動可讓您從外部帳戶下載及處理文字訊息。

## 屬性 {#properties}

![包含外部帳戶欄位的傳入SMS活動、要處理連結的篩選訊息以及指令碼區域。](assets/sms_rec_edit.png)

**傳入SMS**&#x200B;活動的第一個索引標籤可讓您輸入SMS訊息的路由引數，並輸入要在接收每則訊息時執行的指令碼。 第二個索引標籤可讓您將排程指派給活動，而第三個索引標籤會定義活動的到期條件。

1. **[!UICONTROL SMS routing]**： Select要用於SMS復原的外部帳戶。 外部帳戶是透過樹狀結構的&#x200B;**[!UICONTROL Administration > Platform > External accounts]**&#x200B;節點設定。 [了解更多](../../v8/config/external-accounts.md)
1. **[!UICONTROL Script]**
1. **[!UICONTROL Schedule]**

   ![傳入SMS排程索引標籤，已檢查計畫執行，並在收到SMS時立即停止排程。](assets/sms_rec_edit_2.png)

1. **[!UICONTROL Expiration]**

[傳入電子郵件](inbound-emails.md)中詳細列出了&#x200B;**[!UICONTROL Script]**、**[!UICONTROL Schedule]**&#x200B;和&#x200B;**[!UICONTROL Expiry]**&#x200B;標籤。
