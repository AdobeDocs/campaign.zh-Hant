---
product: campaign
title: 資料載入 (RDBMS)
description: 深入瞭解資料載入(RDBMS)工作流程活動
feature: Workflows, Data Management Activity
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 2d650573-f630-4aba-bd40-2db88ef1c346
TQID: 'https://experienceleague.adobe.com/3FkutZSFu-yv9yuqmqQoxVrGaEVJrVuErmEC95JbVTM'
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
  - id: 97f7b899-98c8-5133-9446-bfaf99a51b9f
    internal-label: Data Management Activity
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '270'
ht-degree: 2%
---
# 資料載入 (RDBMS){#data-loading-rdbms}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何選取資料來源和資料表、選擇要收集的資料以及定義篩選器，以便您可以直接存取外部資料庫並僅收集定位所需的資料。

>[!ENDSHADEBOX]

**[!UICONTROL Data loading (RDBMS)]**&#x200B;活動可讓您直接存取此外部資料庫，並僅收集定位所需的資料。

若要改善效能，我們建議使用查詢活動（可在其中使用外部資料庫的資料）。 如需詳細資訊，請參閱[存取外部資料庫(FDA)](accessing-an-external-database-fda.md)。

操作如下：

1. 從清單中Select資料來源，並輸入包含要擷取之資料的表格名稱。

   ![資料載入(RDBMS)活動，已選取共用外部資料來源且資料表名稱為nmsrecipient。](assets/s_advuser_wf_sgbd_sample_1.png)

   在對應欄位中輸入的表格名稱會作為範本使用，以便在外部資料庫中收集資料。 工作流程處理的表格名稱，可由資料載入活動的入站轉變計算或傳送。 若要選取要使用的資料表，請按一下&#x200B;**[!UICONTROL Advanced..]**。 連結並選取&#x200B;**[!UICONTROL Specified in the transition]**&#x200B;或&#x200B;**[!UICONTROL Explicit]**&#x200B;選項。

   ![資料表名稱選取的進階引數：與範本相同，已在轉變中指定，明確。](assets/s_advuser_wf_sgbd_sample_5.png)

1. 按一下&#x200B;**[!UICONTROL Select the columns to extract...]**&#x200B;連結以選擇要收集到資料庫中的資料。

   ![Select額外資料行視窗列出可用的欄位，以及選取用於擷取的輸出資料行。](assets/s_advuser_wf_sgbd_sample_2.png)

1. 您可以在此資料上定義篩選器。 若要這麼做，請按一下&#x200B;**[!UICONTROL Edit query....]**&#x200B;連結。

   如此收集的資料可在整個工作流程生命週期中使用。
