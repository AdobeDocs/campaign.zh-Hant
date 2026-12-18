---
product: campaign
title: 增量查詢
description: 進一步瞭解增量查詢工作流程活動
feature: Workflows, Targeting Activity
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 3e9f92c3-080f-441b-a15a-2ec9d056d1f9
TQID: 'https://experienceleague.adobe.com/tUbJMqAfHEEm-PBuyCiu4dclE-AsEUxY0nXMTJA1BBE'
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
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '443'
ht-degree: 2%
---
# 增量查詢{#incremental-query}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何排程增量查詢並設定其歷史記錄（以天為單位），以便您可以根據條件定期選取目標，同時排除已設為目標的人員。

>[!ENDSHADEBOX]

增量查詢可讓您根據條件定期選取目標，同時排除已針對此條件的人員。

已定位的母體會依工作流程例項和活動儲存在記憶體中，即從相同範本啟動的兩個工作流程不共用相同記錄。 另一方面，根據相同工作流程例項的相同增量查詢的兩個任務將使用相同記錄。

查詢的定義與標準查詢的定義相同，但其執行已排程。

**相關主題：**

* [使用案例：使用增量查詢更新每季清單](quarterly-list-update.md)
* [建立查詢](query.md#creating-a-query)

>[!CAUTION]
>
>如果增量查詢的結果在其執行期間等於&#x200B;**0**，則工作流程會暫停，直到查詢下一次程式化執行為止。 因此，增量查詢之後的轉變和活動不會在後續執行之前處理。

操作步驟：

1. 在&#x200B;**[!UICONTROL Scheduling & History]**&#x200B;索引標籤中，選取&#x200B;**[!UICONTROL Schedule execution]**&#x200B;選項。 任務在建立後會保持作用中，而且只會在排程指定的時間觸發，以執行查詢。 但是，如果停用該選項，則會立即執行查詢&#x200B;**並一次執行**。
1. 按一下 **[!UICONTROL Change]** 按鈕。

   在&#x200B;**[!UICONTROL Schedule editing wizard]**&#x200B;視窗中，您可以設定頻率、事件週期和事件有效期的型別。

   ![排程編輯精靈：每週頻率、已選取星期四，以及有效期間為「有效開始日期」和「有效結束日期」。](assets/s_user_segmentation_wizard_11.png)

1. 按一下&#x200B;**[!UICONTROL Finish]**&#x200B;以儲存排程。

   ![排程編輯精靈：摘要頁面，包含排程說明、啟動時間清單及[完成]按鈕。](assets/s_user_segmentation_wizard_valid.png)

1. **[!UICONTROL Scheduling & History]**&#x200B;索引標籤的下方區段可讓您選取要在歷史記錄中考慮的天數。

   ![已選取「計畫執行」且「歷史記錄（天數）」欄位設為10的「增量查詢排程與歷史記錄」索引標籤。](assets/edit_request_inc.png)

   * **[!UICONTROL History in days]**

     已設目標的收件者可記錄自目標日期起的最大天數。 如果此值為零，收件者永遠不會從記錄中清除。

   * **[!UICONTROL Keep history when starting]**

     此選項可讓您在啟用活動時不會清除記錄。

   * **[!UICONTROL SQL table name]**

     此引數可讓您多載包含歷史記錄資料的預設SQL表格。

## 輸出引數 {#output-parameters}

* tableName
* 結構描述
* recCount

這組三個值會識別查詢所定位的母體。 **[!UICONTROL tableName]**&#x200B;是記錄目標識別碼的資料表名稱，**[!UICONTROL schema]**&#x200B;是母體的結構描述（通常是nms:recipient），而&#x200B;**[!UICONTROL recCount]**&#x200B;是資料表中的元素數目。
