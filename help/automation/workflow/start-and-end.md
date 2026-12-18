---
product: campaign
title: 開始和結束
description: 進一步瞭解開始和結束工作流程活動
feature: Workflows
version: Campaign v8, Campaign Classic v7
exl-id: 1de622bc-967b-403b-86e0-2ad32cb432e3
TQID: 'https://experienceleague.adobe.com/Y6nuELN3qjtuXhruC9MgmyqxzptNTJgfZ0XLGleQ3A4'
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
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '208'
ht-degree: 2%
---
# 開始和結束{#start-and-end}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何使用「開始」和「結束」活動標示工作流程的開始和結束、中斷進行中的工作，以及停用最後一個轉換以避免不必要的載入。

>[!ENDSHADEBOX]

**[!UICONTROL Start]**&#x200B;和&#x200B;**[!UICONTROL End]**&#x200B;活動可讓您以圖形方式標示工作流程的開始和結束。 這些活動沒有功能影響，因此是選用的。

* **[!UICONTROL Start]**

  執行工作流程會從沒有入站轉變的活動和開始型別活動開始。

  ![具有開始活動、傳遞、核准、傳遞控制和兩個結束活動的工作流程，每個核准結果一個。](assets/s_user_segmentation_start_stop.png)

* **[!UICONTROL End]**

  您可以設定&#x200B;**[!UICONTROL End]**&#x200B;活動以中斷所有進行中的工作。 若要這麼做，請連按兩下活動以顯示其屬性，並核取適當的選項。

  ![已選取[停止所有進行中的工作]選項，結束活動內容。](assets/s_user_segmentation_end.png)

  啟用結束活動時，工作表中的資料會自動刪除。 如果不需要這樣做，且為了避免不必要的載入，您可以選擇在最後一個活動輸出時停用轉變。 例如，在傳送輸出中，如果未排程任何程式，請取消核取相關選項，如下所示：

  ![傳送活動屬性，其產生外站轉變選項已清除。](assets/s_advuser_delivery_option_no_output.png)
