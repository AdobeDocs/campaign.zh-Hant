---
product: campaign
title: 清單更新
description: 清單更新
feature: Workflows, Targeting Activity
role: User
version: Campaign v8, Campaign Classic v7
exl-id: abb7f777-0b4a-4bf2-bcb6-32264f340a58
TQID: 'https://experienceleague.adobe.com/jUe51eJ7c3SJn-Lggdn4mmMzpdzsfckpY1FwpbswcxI'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: fcb46c0f-76e1-48bc-9dd0-fcf9d97526cf
    internal-label: Workflows
  - id: ff84ab2f-a7c2-4ced-a3c8-5113f4348d99
    internal-label: Targeting Activity
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '573'
ht-degree: 1%
---
# 清單更新{#list-update}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何在收件者清單中儲存母體、使用計算名稱建立清單，以及將其清除或新增到清單中，以便在每次更新時控制清單的內容。

>[!ENDSHADEBOX]

**清單更新**&#x200B;活動會將轉換中指定的母體儲存在收件者清單中。

![清單更新活動編輯器，明確選取[已指定]、[清單]資料夾和儲存型別選項。](assets/s_user_segmentation_update_group.png)

可以從現有群組的清單中選取清單。

也可以使用&#x200B;**[!UICONTROL Create the list if necessary (Computed name)]**&#x200B;和&#x200B;**[!UICONTROL Create the list if necessary (Computed Folder and Name)]**&#x200B;選項來建立。 這些選項可讓您選取您選擇的標籤，以建立清單，以及之後儲存清單的資料夾。 也可以透過插入動態欄位或指令碼來自動產生標籤。 標籤右側的躍現式選單中有不同的動態欄位。

![清單更新活動，如有必要，請建立清單（計算名稱）並選取計算標籤指令碼。](assets/s_user_segmentation_update_list_calc.png)

如果清單已經存在，收件者將會新增至現有內容，除非您核取&#x200B;**[!UICONTROL Purge the list if it exists (otherwise add to the list)]**&#x200B;選項。 在此情況下，清單的內容會在更新之前刪除。

如果您希望建立或更新後的清單使用收件者表格以外的表格，請核取&#x200B;**[!UICONTROL Create or use a list with its own table]**&#x200B;選項。

若要使用選項，必須在您的Adobe Campaign執行個體中設定相關的特定表格。

一般而言，將目標儲存在清單中會標籤工作流程的結尾。 因此，依預設，**[!UICONTROL List update]**&#x200B;活動沒有出站轉變。 核取&#x200B;**[!UICONTROL Generate an outbound transition]**&#x200B;選項以新增一個。

視訊連結的![播放按鈕圖示。](assets/do-not-localize/how-to-video.png) [在影片中探索如何從總管建立收件者清單](#video)

## 範例：清單更新 {#example--list-update}

在以下範例中，清單更新活動會依循查詢，該查詢的目標是居住在法國的超過30歲的男性。 清單最初會從查詢結果建立。 然後，每次從工作流程啟動時都會更新。 例如，它可能會定期用於行銷活動的目標促銷優惠方案。

1. 在查詢後直接新增&#x200B;**[!UICONTROL list update activity]**，然後開啟它以編輯它。

   如需在工作流程中建立查詢的詳細資訊，請參閱[查詢](query.md)。

1. 您可以為活動選取標籤。
1. Select的&#x200B;**[!UICONTROL Create the list if necessary (Calculated name)]**&#x200B;選項會顯示清單會在第一個工作流程執行後建立，然後使用下列執行進行更新。
1. Select您要儲存清單的資料夾。
1. 輸入清單的標籤。 您可以插入動態欄位，以從清單自動產生名稱。 在此範例中，清單的名稱與查詢相同，以便輕鬆識別其內容。
1. 保留&#x200B;**[!UICONTROL Purge the list if it exists (otherwise add to the list)]**&#x200B;選項核取，以刪除不符合目標定位條件的收件者，並將新收件者插入清單中。
1. 同時保留&#x200B;**[!UICONTROL Create or use a list with its own table]**&#x200B;選項為已核取狀態。
1. 保留&#x200B;**[!UICONTROL Generate an outbound transition]**&#x200B;選項為未核取。
1. 按一下&#x200B;**[!UICONTROL Ok]**，然後啟動工作流程。

   ![清單更新活動集以在[清單]資料夾中建立清單M_WestUS_18-30，並已勾選清除及重複使用。](assets/s_user_segmentation_update_list_calc_example.png)

   接著會建立或更新相符的收件者清單。

## 輸入引數 {#input-parameters}

* tableName
* 結構描述

識別要儲存在群組中的母體。

## 輸出引數 {#output-parameters}

* groupId：群組識別碼。

## 教學課程影片 {#video}

此影片說明如何從檔案總管建立收件者清單。

>[!VIDEO](https://video.tv.adobe.com/v/25602/quality=12)

[此處](https://experienceleague.adobe.com/docs/campaign-learn/tutorials/getting-started/introduction-to-adobe-campaign.html?lang=zh-Hant){target="_blank"}提供其他Campaign操作說明影片。