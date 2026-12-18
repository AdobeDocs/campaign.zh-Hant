---
product: campaign
title: 篩選重複的收件者
description: 瞭解如何篩選重複的收件者
feature: Workflows
role: User
version: Campaign v8, Campaign Classic v7
exl-id: cfa1f45c-e1ac-4055-996c-6e8d041889bb
TQID: 'https://experienceleague.adobe.com/jwnm0saAGOFD4FjCniKHBm6xDd8H2QggSy3UvrMAb-E'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: fcb46c0f-76e1-48bc-9dd0-fcf9d97526cf
    internal-label: Workflows
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '245'
ht-degree: 2%
---
# 篩選重複的收件者 {#filtering-duplicated-recipients}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何使用存在（例如運運算元）查詢收件者傳遞記錄，以及使用AND合併每個傳遞的一個條件，以便您可以復原在傳遞中出現兩次或更多次的收件者。

>[!ENDSHADEBOX]

在此範例中，我們要篩選在傳送中出現兩次或更多次的收件者，以復原重複的設定檔。

若要建立此範例，請套用下列步驟：

1. 在工作流程中拖放&#x200B;**[!UICONTROL Query]**&#x200B;活動並開啟活動。
1. 按一下&#x200B;**[!UICONTROL Edit query]**&#x200B;並將目標和篩選維度設定為&#x200B;**[!UICONTROL Recipients]**。

   ![已選取收件者的查詢活動的目標定位和篩選維度步驟，篩選條件已反白顯示。](assets/query_recipients_1.png)

1. 定義下列篩選條件，以定位存在於傳遞記錄的收件者。 在&#x200B;**運算式**&#x200B;資料行中選擇&#x200B;**收件者傳遞記錄(broadlog)**，在&#x200B;**運運算元**&#x200B;資料行中選擇&#x200B;**存在，例如**。

   ![篩選條件為收件者傳遞記錄(broadLog)和運運算元存在的步驟，例如](assets/query_recipients_2.png)

1. 定義下列篩選條件來鎖定您的傳送。 在運算式資料行中選擇&#x200B;**[!UICONTROL Internal name]**，在運運算元資料行中選擇&#x200B;**[!UICONTROL equal to]**。
1. 在值欄中，新增目標傳送的內部名稱。

   ![傳遞的內部名稱篩選條件，等於summer_delivery_sales值，在下列專案存在：](assets/query_recipients_3.png)

1. 使用&#x200B;**[!UICONTROL AND]**&#x200B;運運算元，重複相同的作業以鎖定其他傳遞。

   ![存在兩個條件，例如And加入的條件，目標為summer_delivery_sales和summer_delivery_new_collection。](assets/query_recipients_4.png)

您的出站轉變包含傳遞中鎖定的重複收件者。
