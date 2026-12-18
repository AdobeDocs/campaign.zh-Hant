---
title: 使用重複資料刪除活動的合併功能
description: 瞭解如何使用重複資料刪除活動的合併功能
feature: Workflows, Data Management
role: User
version: Campaign v8, Campaign Classic v7
exl-id: ee201cfd-a351-41d8-a5ad-2f2e538dc643
TQID: 'https://experienceleague.adobe.com/kGX1fF3yFVneX-HV67BJtS-h2v-HNhG9cXHH7wRw2Tw'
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
topic_v2:
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '785'
ht-degree: 9%
---
# 使用重複資料刪除活動的合併功能 {#deduplication-merge}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何啟動合併功能、設定要合併之欄位的規則，以及檢閱合併的記錄，以便定義要合併成單一結果資料記錄的一組欄位。

>[!ENDSHADEBOX]

## 關於此使用實例 {#about-this-use-case}

此使用案例說明如何在&#x200B;**[!UICONTROL Deduplication]**&#x200B;活動中使用&#x200B;**[!UICONTROL Merge]**&#x200B;功能。

如需有關此功能的詳細資訊，請參閱[將欄位合併成單一資料記錄](deduplication.md#merging-fields-into-single-record)。

**[!UICONTROL Deduplication]**&#x200B;活動用於從資料集中移除重複資料列。 在此使用案例中，根據「電子郵件」欄位會複製下列資料。

| 上次修改日期 | 名字 | 姓氏 | 電子郵件 | 行動電話 | 電話 |
|-----|------------|-----------|-------|--------------|------|
| 5/19/2020 | Robert | Tisner | bob@mycompany.com | 444-444-444 | 777-777-7777 |
| 7/22/2020 | Bobby | Tisner | bob@mycompany.com | | 777-777-7777 |
| 10/03/2020 | Bob |  | bob@mycompany.com | | 888-888-8888 |

透過重複資料刪除活動的&#x200B;**[!UICONTROL Merge]**&#x200B;功能，您可以設定重複資料刪除的一組規則，以定義要合併成單一結果資料記錄的一組欄位。 例如，如果有一組重複記錄，您可以選擇保留最舊的電話號碼或最新的名稱。

## 啟用合併功能 {#activating-merge}


若要啟用合併功能，您必須先設定&#x200B;**[!UICONTROL Deduplication]**&#x200B;活動。 要執行此操作，請依照下列步驟執行：

1. 開啟活動，然後按一下&#x200B;**[編輯組態]**&#x200B;連結。

1. Select要用於重複資料刪除的調解欄位，然後按一下&#x200B;**[!UICONTROL Next]**。 在此範例中，我們要根據電子郵件欄位進行重複資料刪除。

   ![重複資料刪除目標維度視窗，其中已選取收件者，且已選取電子郵件調解欄位。](assets/uc_merge_edit.png)

1. 按一下&#x200B;**[!UICONTROL Advanced parameters]**&#x200B;連結，然後啟用&#x200B;**[!UICONTROL Merge records]**&#x200B;和&#x200B;**[!UICONTROL Use several record merging criteria]**&#x200B;選項。

   ![含有合併記錄與使用數個記錄合併條件選項的[重複資料刪除引數]對話方塊已核取。](assets/uc_merge_advanced_parameters.png)

1. **[!UICONTROL Merge]**&#x200B;索引標籤已新增到&#x200B;**[!UICONTROL Deduplication]**&#x200B;設定畫面。 我們將使用此索引標籤來指定執行重複資料刪除時要合併的資料。

## 設定要合併的欄位 {#configuring-rules}

以下是我們要用來將資料合併成單一記錄的規則：

* 保留最新名稱（名字和姓氏欄位），
* 保留最新的行動電話，
* 保留最舊的電話號碼，
* 群組中的所有欄位都必須非空值，才符合最終記錄的資格。

若要設定這些規則，請遵循下列步驟：

1. 開啟&#x200B;**[!UICONTROL Merge]**&#x200B;標籤，然後按一下&#x200B;**[!UICONTROL Add]**&#x200B;按鈕。

   ![重複資料刪除活動的合併索引標籤，其上方的[新增]按鈕為合併資料的空白清單。](assets/uc_merge_add.png)

1. 指定要合併之欄位群組的識別碼和標籤。

   ![要合併之精靈的Select資料識別碼與標籤步驟，已輸入識別碼名稱與標籤Name。](assets/uc_merge_identifier.png)

1. 表示選取要考慮之記錄的條件。

   ![條件為「名字」的篩選步驟不是空白且「姓氏」不是空白以選取要合併的記錄。](assets/uc_merge_filter.png)

1. 排序上次修改日期，以選取最近的名稱。

   ![將修改日期的步驟以遞減順序排序，以選取最近的記錄。](assets/uc_merge_sort.png)

1. Select要合併的欄位。 在此範例中，我們要保留名字和姓氏欄位。

   ![要保留的欄位，其名字和姓氏已選取為輸出欄。](assets/uc_merge_keep.png)

1. 欄位會新增至要合併的資料集，而新元素會新增至工作流程結構描述。

   重複這些步驟來設定行動電話和電話欄位。

   ![合併索引標籤列出合併的群組名稱、行動裝置和電話及其別名及啟用條件。](assets/dedup8.png)

   ![結構描述索引標籤，顯示重複資料刪除的產生資料結構，包含行動、名稱和電話節點。](assets/dedup9.png)

## 結果 {#results}

設定這些規則後，會在&#x200B;**[!UICONTROL Deduplication]**&#x200B;活動結束時收到下列資料。

| 修改日期 | 名字 | 姓氏 | 電子郵件 | 行動電話 | 電話 |
|-----|------------|-----------|-------|--------------|------|
| 5/19/2020 | Robert | Tisner | bob@mycompany.com | 444-444-444 | 777-777-7777 |
| 7/22/2020 | Bobby | Tisner | bob@mycompany.com | | 777-777-7777 |
| 10/03/2020 | Bob |  | bob@mycompany.com | | 888-888-8888 |

根據先前設定的規則，從三個記錄合併結果。 比較後，系統會使用最新名稱和行動電話，以及原始電話號碼。

| 名字 | 姓氏 | 電子郵件 | 行動電話 | 電話 |
|------------|-----------|-------|--------------|------|
| Bobby | Tisner | bob@mycompany.com | 444-444-4444 | 888-888-8888 |

>[!NOTE]
>
> 請注意，合併的名字是「Bobby」，因為我們設定了同時包含名字和姓氏欄位的「Name」規則。
>
>因此，「Bob」（最近的名字）無法列入考量，因為其相關聯的姓氏欄位為空白。 名字和姓氏的最新組合已合併到最終記錄中。
