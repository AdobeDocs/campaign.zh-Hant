---
product: campaign
title: 更新資料
description: 進一步瞭解更新資料工作流程活動
feature: Workflows, Targeting Activity, Data Management
version: Campaign v8, Campaign Classic v7
exl-id: 63b214c7-bbbf-448b-b3af-b3b7a7a5b65c
TQID: 'https://experienceleague.adobe.com/9-8CMVv6UNU-0cggEat72cStNKk4Bv9wqApeatuq-Fo'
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
  - id: ff84ab2f-a7c2-4ced-a3c8-5113f4348d99
    internal-label: Targeting Activity
topic_v2:
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '1035'
ht-degree: 6%
---
# 更新資料{#update-data}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何選擇作業型別、識別資料庫中的記錄，以及選取要更新的欄位，以便您可以執行大量更新資料庫欄位。

>[!ENDSHADEBOX]

**更新資料**&#x200B;型別的活動會大量更新資料庫中的欄位。

## 作業類型 {#operation-type}

**[!UICONTROL Operation type]**&#x200B;欄位可讓您選擇要對資料庫中的資料執行的程式：

* **[!UICONTROL Insert or update]**：新增資料，或更新已新增的資料。
* **[!UICONTROL Insert]**：僅新增資料。
* **[!UICONTROL Update]**：僅更新資料。
* **[!UICONTROL Update and merge collections]**：更新資料並選擇主要記錄，然後連結連結至此主要記錄中重複專案的元素。 然後，可刪除重複專案，而不建立孤立的附加元素。
* **[!UICONTROL Delete]**：刪除資料。

![在Operation型別清單開啟時更新資料活動，顯示插入或透過Delete更新。](assets/s_advuser_update_data_1.png)

**[!UICONTROL Batch size]**&#x200B;欄位可讓您選取要更新的入站轉變元素數目。 例如，如果您宣告500，則處理的前500筆記錄將會更新。

## 記錄識別 {#record-identification}

指定如何識別資料庫中的記錄：

* 如果資料專案與現有目標維度相關，請選取&#x200B;**[!UICONTROL By directly using the targeting dimension]**&#x200B;選項，然後在&#x200B;**[!UICONTROL Updated dimension]**&#x200B;欄位中選取它。

  您可以使用&#x200B;**[!UICONTROL Edit this link]**&#x200B;放大鏡按鈕來顯示所選維度的欄位。

* 否則，請指定一或多個連結，以便識別資料庫中的資料或直接使用調解金鑰。

![更新資料活動，記錄識別：選取收件者結構描述作為已更新的維度。](assets/s_advuser_update_data_2.png)

## 選取要更新的欄位 {#selecting-the-fields-to-be-updated}

使用&#x200B;**[!UICONTROL Automatically associate fields with the same name]**&#x200B;選項，讓Adobe Campaign自動識別要更新的欄位。

![要更新資料表的欄位，該資料表已填入自動關聯相同名稱欄位的棒狀按鈕。](assets/s_advuser_update_data_3b.png)

您也可以使用&#x200B;**[!UICONTROL Insert]**&#x200B;圖示來手動選取要更新的資料庫欄位。

在新欄位上的![編輯運算式按鈕以更新列，開啟收件者檔案的欄位選擇器。](assets/s_advuser_update_data_3.png)

Select會更新所有欄位，並在必要時根據要執行的更新新增條件。 要執行此操作，請使用 **[!UICONTROL Taken into account if]** 欄。 條件會逐一套用，並遵循清單中的順序。 使用右邊的箭頭來變更更新順序。

您可以多次使用相同的目的地欄位。

在&#x200B;**[!UICONTROL Insert or update]**&#x200B;作業中，您可以個別或針對每個欄位選取要套用的行銷活動。 若要這麼做，請在&#x200B;**[!UICONTROL Operation]**&#x200B;欄中選取所需的值。

![要以[全部]、[插入]和[更新]選項更新資料表的欄位作業資料行。](assets/s_advuser_update_data_5.png)

**[!UICONTROL modifiedDate]**、**[!UICONTROL modifiedBy]**、**[!UICONTROL createdDate]**&#x200B;和&#x200B;**[!UICONTROL createdBy]**&#x200B;欄位會在資料更新期間自動更新，除非其管理模式在欄位更新表格中特別設定。

僅對包含至少一個差異的記錄執行記錄更新。 如果值相同，則不會執行更新。

**[!UICONTROL Advanced parameters]**&#x200B;連結可讓您指定處理更新資料與管理重複專案的其他選項。 您也可以：

* **[!UICONTROL Disable automatic key management]**.
* **[!UICONTROL Disable audit]**.
* **[!UICONTROL Empty the destination value if the source value is empty (NULL)]**. 此選項依預設會自動核取。
* **[!UICONTROL Update all columns with matching names]**.
* 指定在&#x200B;**[!UICONTROL Enabled if]**&#x200B;欄位中使用運算式來考慮來源專案的條件。
* 使用運算式指定考慮重複專案的條件。 如果您核取&#x200B;**[!UICONTROL Ignore records which concern the same target]**&#x200B;選項，則只會考慮運算式清單中的第一個。

**[!UICONTROL Generate an outbound transition]**

建立將在執行結束時啟用的出站轉變。 更新通常表示目標工作流程結束，因此預設不會啟用選項。

**[!UICONTROL Generate an outbound transition for the rejects]**

建立外站轉變，其中包含更新後未正確處理的記錄（例如，如果有重複記錄）。 更新通常是標示目標定位工作流程的結束，因此預設不會啟動該選項。

## 更新及合併集合 {#updating-and-merging-collections}

更新資料及合併集合可讓您使用一或多個次要記錄的資料，更新記錄中包含的資料，以便在需要時僅保留一項。 這些更新由一組規則管理。

>[!NOTE]
>
>此選項也可讓您從工作流程工作表(targetWorkflow)、傳送(targetDelivery)和清單(targetList)處理次要記錄的參考。 如有需要，這些連結會出現在您選取欄位和集合的清單中。

1. Select **[!UICONTROL Update and merge collections]**&#x200B;作業。

   ![使用在作業型別清單中選取的更新及合併集合作業型別來更新資料活動。](assets/update_and_merge_collections1.png)

1. Select連結的優先順序。 這可讓您識別主要記錄。 可用的連結會因入站轉變而異。

   ![記錄識別區段，依優先順序列出用來尋找主要記錄的連結。](assets/update_and_merge_collections2.png)

1. Select要移動到主要記錄的集合和要更新的欄位。

   輸入一或多個次要記錄識別後套用至這些記錄的規則。 若要這麼做，您可以使用[運算式產生器](../../v8/start/filter-conditions.md#list-of-functions)。 例如，指定這是必須保留的所有不同記錄中最近更新的值。

   然後輸入規則要考慮的條件。

   最後，指定要執行的更新型別。 例如，您可以選擇在更新資料之後刪除次要記錄。

   例如，您可以設定合併包含異質性資料（例如收件者的訂閱清單）的集合。 您也可以使用規則從次要記錄訂閱建立新的訂閱歷史記錄，甚至可以將訂閱清單從次要記錄移至主要記錄。

1. 選取&#x200B;**[!UICONTROL Advanced parameters]** > **[!UICONTROL Duplicates]**，指定您要處理次要記錄的順序。

   ![要更新的目標籤錄的欄位和集合，使用Source運算式和Knowd if columns.](assets/update_and_merge_collections3.png)

如果定義的規則適用，次要記錄的資料會與主要記錄相關聯。 根據所選的更新型別，可刪除次要記錄。

## 範例：在擴充後更新資料 {#example--update-data-following-an-enrichment}

[步驟2：將擴充資料寫入使用案例的「購買」表格](create-a-summary-list.md#step-2--writing-enriched-data-to-the--purchases--table)區段，該使用案例詳細說明了如何建立重新摘要清單，提供擴充活動後資料更新的範例。

## 輸入引數 {#input-parameters}

* tableName
* 結構描述

每個傳入事件都必須指定由這些引數定義的目標。
