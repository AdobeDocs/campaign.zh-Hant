---
product: campaign
title: 重複資料刪除
description: 深入瞭解重複資料刪除工作流程活動
feature: Workflows, Targeting Activity
role: User
version: Campaign v8, Campaign Classic v7
exl-id: f79a979d-bd1d-4a86-8844-563886692941
TQID: 'https://experienceleague.adobe.com/5MjpLOWpPziNQ7Kg7O2T-HfBNcq8re0Pui8QmyiJKjM'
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
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '1370'
ht-degree: 11%
---
# 重複資料刪除{#deduplication}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何將傳入流程與Union活動統一、設定重複資料刪除方法以排除重複專案，以及將欄位合併為單一記錄，以避免將傳遞多次傳送給相同的收件者。

>[!ENDSHADEBOX]

重複資料刪除會從入站活動的結果中刪除重複專案。 可在電子郵件地址、電話號碼或其他欄位上執行重複資料刪除。

**[!UICONTROL Deduplication]**&#x200B;活動用於從資料集中移除重複資料列。 例如，下列記錄可能會被視為重複，因為它們有相同的電子郵件地址和相同的行動和/或住家電話。

| 上次修改日期 | 名字 | 姓氏 | 電子郵件 | 行動電話 | 電話 |
|-----|------------|-----------|-------|--------------|------|
| 02/03/2020 | Bob | Tisner | bob@mycompany.com | 444-444-4444 | 888-888-8888 |
| 05/19/2020 | Robert | Tisner | bob@mycompany.com | 444-444-4444 | 777-777-7777 |
| 07/22/2020 | Bobby | Tisner | bob@mycompany.com | 444-444-4444 | 777-777-7777 |

**[!UICONTROL Deduplication]**&#x200B;活動可在識別重複專案後，保留整列作為唯一記錄。 例如，在上述使用案例中，如果活動設定為只保留具有最舊&#x200B;**[!UICONTROL Date]**&#x200B;的記錄，則結果會是：

| 日期 | 名字 | 姓氏 | 電子郵件 | 行動電話 | 電話 |
|-----|----------|------------|-------|--------------|------|
| 02/03/2020 | Bob | Tisner | bob@mycompany.com | 444-444-4444 | 888-888-8888 |

選取的主要記錄將結轉資料，不會將欄位資料與重複列中的其他相關資料進行任何合併。

補充：

| 日期 | 名字 | 姓氏 | 電子郵件 | 行動電話 | 電話 |
|-----|------------|-----------|-------|--------------|------|
| 05/19/2020 | Robert | Tisner | bob@mycompany.com | 444-444-4444 | 777-777-7777 |
| 07/22/2020 | Bobby | Tisner | bob@mycompany.com | 444-444-4444 | 777-777-7777 |

## 最佳實務 {#best-practices}

在重複資料刪除期間，會個別處理傳入資料流。 例如，如果在查詢1的結果中以及在查詢2的結果中找到收件者A，則不會進行重複資料刪除。

此問題需要透過以下方式解決：

* 建立&#x200B;**聯集**&#x200B;活動以統一每個傳入流量。
* 在&#x200B;**聯合**&#x200B;活動後建立&#x200B;**重複資料刪除**&#x200B;活動。

![兩個以聯集聯結的查詢，後面接著重複資料刪除活動和清單更新](assets/dedup-best-practice.png)

## 設定 {#configuration}

若要設定重複資料刪除，請輸入其標籤、方法和重複資料刪除條件，以及有關結果的選項。

1. 按一下&#x200B;**[!UICONTROL Edit configuration...]**&#x200B;連結以定義重複資料刪除模式。

   ![重複資料刪除活動視窗，其中包含重複資料刪除引數中的編輯設定連結](assets/s_user_segmentation_dedup_param.png)

1. Select此活動的目標型別（依預設，重複資料刪除會連結至收件者）以及要使用的條件，也就是可讓您識別重複專案的相同值欄位。

   >[!NOTE]
   >
   >如果您使用外部資料作為輸入（例如來自外部檔案），請務必選取&#x200B;**[!UICONTROL Temporary schema]**&#x200B;選項。
   >
   >在下一步中，**[!UICONTROL Other]**&#x200B;選項可讓您選取要使用的條件或條件：

   ![使用電子郵件、簡訊、電話、傳真、郵寄地址和其他選項的目標維度步驟](assets/s_user_segmentation_dedup_param2.png)

1. 在下一步中，**[!UICONTROL Other]**&#x200B;選項可讓您選取在值相同的情況下要使用的准則或准則。

   ![識別使用Select的重複步驟，並選取運算式視窗和出生日期欄位](assets/s_user_segmentation_dedup_param3.png)

1. 從下拉式清單中，選取要使用的重複資料刪除方法，然後輸入要保留的重複專案數。

   ![重複資料刪除方法步驟，要保留雙倍，而且方法清單顯示四個方法](assets/s_user_segmentation_dedup_param4.png)

   可以使用下列方法：

   * **[!UICONTROL Choose for me]**：隨機選取要保留在重複項目外的記錄。
   * **[!UICONTROL Following a list of values]**：可讓您定義一或多個欄位的值優先順序。 若要定義值，請選取欄位或建立運算式，然後將值新增至適當的資料表中。 若要定義新欄位，請按一下值清單上方的 **[!UICONTROL Add]** 按鈕。

     ![在優先順序清單和其他值選項中依循含有英文和法文的值清單方法](assets/s_user_segmentation_dedup_param5.png)

   * **[!UICONTROL Non-empty value]**：您可以保留所選運算式的值不為空白的記錄作為優先順序。

     ![非空白值方法，正在選取[運算式]欄位和[帳號]欄位](assets/s_user_segmentation_dedup_param6.png)

   * **[!UICONTROL Using an expression]**：可讓您保留具有指定運算式之最低（或最高）值的記錄。

     ![使用具有Status的運算式方法做為運算式，並保留選取最大值的記錄](assets/s_user_segmentation_dedup_param7.png)

   >[!NOTE]
   >
   >可透過&#x200B;**[!UICONTROL Advanced parameters]**&#x200B;連結存取的&#x200B;**[!UICONTROL Merge]**&#x200B;功能可讓您設定一組規則，以便將欄位或欄位群組合併為單一結果資料記錄。 如需詳細資訊，請參閱[將欄位合併為單一記錄](#merging-fields-into-single-record)。

1. 按一下&#x200B;**[!UICONTROL Finish]**&#x200B;以核准選取的重複資料刪除方法。

   視窗的中間區段會摘要列出定義的組態。

   在活動編輯器視窗的下半部，您可以修改圖形物件出站轉變的標籤，並輸入與活動結果相關聯的區段代碼。 此程式碼稍後可當作鎖定目標條件使用。

   ![已勾選結果標籤Target、區段代碼PRO及Generate補充的重複資料刪除活動](assets/s_user_segmentation_dedup_param8.png)

1. 如果要利用剩餘母體，請核取&#x200B;**[!UICONTROL Generate complement]**&#x200B;選項。 補充包含所有重複專案。 隨後會將其他轉變新增至活動，如下所示：

   ![傳送重複資料刪除的三個設定檔查詢，重複和目標輸出已傳送至兩個清單更新活動](assets/s_user_segmentation_dedup_param9.png)

## 範例：在傳遞之前識別重複專案 {#example--identify-the-duplicates-before-a-delivery}

在以下範例中，重複資料刪除與三個查詢的聯合有關。

工作流程的目的是透過排除重複專案來定義傳遞的目標，以避免將其多次傳送給相同的收件者。

已識別的重複專案也會整合到專用的重複專案清單中，以便視需要重複使用。

![具有三個設定檔查詢、重複資料刪除、傳遞和補充轉換清單更新的聯合工作流程](assets/deduplication_example.png)

1. 新增並連結工作流程運作所需的各種活動，如上所示。

   聯合活動是用來將三個查詢「統一」成一個單一轉變。 因此，重複資料刪除不適用於個別查詢，但適用於整個查詢。 如需此主題的詳細資訊，請參閱[最佳做法](#best-practices)。

1. 開啟重複資料刪除活動，然後按一下&#x200B;**[!UICONTROL Edit configuration...]**&#x200B;連結以定義重複資料刪除模式。
1. 在新視窗中，選取&#x200B;**[!UICONTROL Database schema]**。
1. Select **收件者**&#x200B;作為定位和篩選維度。
1. Select **[!UICONTROL Email]**&#x200B;重複專案的ID欄位，只將傳遞傳送給每個電子郵件地址一次，然後按一下&#x200B;**[!UICONTROL Next]**。

   如果您希望複製ID以特定欄位為基礎，請選取&#x200B;**[!UICONTROL Other]**&#x200B;以存取可用欄位清單。

1. 選擇時，在識別多個收件者的相同電子郵件地址時，只保留一個專案。
1. Select **[!UICONTROL Choose for me]**&#x200B;重複資料刪除模式，以便隨機選擇在已識別重複專案情況下儲存的記錄，然後按一下&#x200B;**[!UICONTROL Finish]**。

執行工作流程時，會從結果（以及傳遞）中排除所有識別為重複的收件者，並將其新增至重複專案清單。 此清單可再次使用，而不需要重新識別重複專案。

## 將欄位合併到單一資料記錄中 {#merging-fields-into-single-record}

**[!UICONTROL Merge]**&#x200B;功能可讓您設定重複資料刪除的一組規則，以定義要合併成單一結果資料記錄的欄位或欄位群組。

例如，如果有一組重複記錄，您可以選擇保留最舊的電話號碼或最新的名稱。

在[使用重複資料刪除活動的合併功能](deduplication-merge.md)中，可以使用這個功能的使用案例。

要執行此操作，請依照下列步驟執行：

1. 在&#x200B;**[!UICONTROL Deduplication method]**&#x200B;選取步驟中，按一下&#x200B;**[!UICONTROL Advanced Parameters]**&#x200B;連結。

   ![以進階引數連結反白的重複資料刪除方法步驟](assets/dedup1.png)

1. 使用Select的&#x200B;**[!UICONTROL Merge records]**&#x200B;選項來啟動功能。

   若要在每個合併條件中將多個資料欄位分組，請啟動&#x200B;**[!UICONTROL Use several record merging criteria]**&#x200B;選項。

   ![已勾選「合併記錄與使用數個記錄合併條件」選項的進階引數](assets/dedup2.png)

1. 啟動功能後，**[!UICONTROL Merge]**&#x200B;索引標籤會新增至&#x200B;**[!UICONTROL Deduplication]**&#x200B;活動。 它可讓您定義要合併的欄位群組及其相關規則。

   如需詳細資訊，請參閱[使用重複資料刪除活動的合併功能](deduplication-merge.md)中提供的專用使用案例。

## 輸入引數 {#input-parameters}

* tableName
* 結構描述

每個傳入事件都必須指定由這些引數定義的目標。

## 輸出引數 {#output-parameters}

* tableName
* 結構描述
* recCount

這組三個值可識別重複資料刪除所產生的目標。 **[!UICONTROL tableName]**&#x200B;是儲存目標識別碼的資料表名稱，**[!UICONTROL schema]**&#x200B;是母體的結構描述（通常是nms:recipient），而&#x200B;**[!UICONTROL recCount]**&#x200B;是資料表中的元素數目。

與補充關聯的轉變有相同的引數。
