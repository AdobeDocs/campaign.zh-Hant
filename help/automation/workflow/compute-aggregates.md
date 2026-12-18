---
product: campaign
title: 執行彙總計算
description: 瞭解如何在查詢中執行彙總計算
feature: Workflows
role: User, Developer
version: Campaign v8, Campaign Classic v7
exl-id: 00e564b5-3c8e-45d4-b240-c872a8b8ccb6
TQID: 'https://experienceleague.adobe.com/ubtfw1irqKiD8mrRqD2L3UI-kGwhdBiSmBTjIfp-4NE'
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
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '317'
ht-degree: 0%
---
# 執行彙總計算 {#performing-aggregate-computing}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何在資料中定義計數和群組以擷取、依條件篩選資料以及預覽結果，以便您根據欄位（例如性別）計算收件者。

>[!ENDSHADEBOX]

在此範例中，我們要根據性別計算生活在倫敦的收件者人數。

* 需要選取哪個表格？

  收件者資料表(**nms:recipient**)

* 在輸出欄中應該選取哪些欄位？

  主索引鍵（含計數）和性別

* 篩選資訊所根據的條件為何？

  根據居住在倫敦的收件者

若要建立此範例，請套用下列步驟：

1. 在&#x200B;**[!UICONTROL Data to extract]**&#x200B;中，定義主索引鍵的計數（如上一個範例所示）。 在輸出欄中新增&#x200B;**[!UICONTROL Gender]**&#x200B;欄位。 檢查&#x200B;**[!UICONTROL Gender]**&#x200B;欄中的&#x200B;**[!UICONTROL Group]**&#x200B;選項。 如此一來，收件者就會依性別分組。

   ![要使用count （主索引鍵）和Gender欄擷取的資料，且Gender的Group設為Yes。](assets/query_editor_nveau_27.png)

1. 在&#x200B;**[!UICONTROL Sorting]**&#x200B;視窗中，按一下&#x200B;**[!UICONTROL Next]**：這裡不需要排序。
1. 設定資料篩選。 在此，您要將選取範圍限製為住在倫敦的聯絡人。

   ![目標元素篩選器：城市（位置/@city位）等於倫敦，並反白顯示查詢摘要。](assets/query_editor_22.png)

   >[!NOTE]
   >
   >值區分大小寫。 如果&#39;London&#39;值是在沒有大寫字母的條件中輸入，且收件者清單包含單字「London」及大寫字母，則查詢將會失敗。

1. 在&#x200B;**[!UICONTROL Data formatting]**&#x200B;視窗中，按一下&#x200B;**[!UICONTROL Next]**：此範例不需要格式化。
1. 在預覽視窗中，按一下&#x200B;**[!UICONTROL Launch data preview]**。

   依性別區分的每種排序有三個不同的值：女性為&#x200B;**2**，男性為&#x200B;**1**，性別不明時為&#x200B;**0**。 在此範例中，該清單包含10名女性、16名男性和2名性別不明的個人。

   ![資料預覽顯示性別值2、1和0的計數10、16和2。](assets/query_editor_agregat_04.png)
