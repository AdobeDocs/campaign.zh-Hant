---
product: campaign
title: SQL 程式碼和 JavaScript 程式碼
description: 深入瞭解SQL和JavaScript程式碼工作流程活動
feature: Workflows
Role: User
level: Experienced
version: Campaign v8, Campaign Classic v7
exl-id: 8c385847-a320-4cd9-9048-2bf9daf2ee07
TQID: 'https://experienceleague.adobe.com/J1oZUE7vCyJvodf0-09QoG24gWY9P9sSgqsH7rXibgk'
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
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
topic_v2:
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '477'
ht-degree: 7%
---
# SQL 程式碼和 JavaScript 程式碼{#sql-code-and-javascript-code}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何執行SQL指令碼、在發生錯誤時遵循最佳實務以保持工作流程在執行自訂SQL時順暢執行，以及以可變更的執行延遲執行JavaScript程式碼。

>[!ENDSHADEBOX]

## SQL 程式碼 {#sql-code}

**[!UICONTROL SQL code]**&#x200B;活動會執行SQL指令碼。 指令碼是JST範本。

![具有[標籤]欄位、SQL指令碼編輯器及[處理錯誤]選項的SQL程式碼活動對話方塊](assets/sql_code.png)

* **[!UICONTROL Script]**

  編輯器的中央區域包含要執行的指令碼。 此指令碼是JST範本，因此可根據工作流程內容進行設定。

* **[!UICONTROL Processing errors]**

  請參閱[處理錯誤](monitor-workflow-execution.md#processing-errors)。

### 重要備註 {#important-notes}

從8.9.1開始，**[!UICONTROL SQL code]**&#x200B;和&#x200B;**[!UICONTROL SQL Data Management]**&#x200B;工作流程活動已經過改善，以便在從Campaign執行自訂SQL時，能更妥善地保護PostgreSQL資料庫，並讓工作流程順暢地執行。 以下是發生錯誤時應遵循的一些最佳實務。

選項可在&#x200B;**[!UICONTROL Administration]** > **[!UICONTROL Platform]** > **[!UICONTROL Options]**&#x200B;下使用。 發生錯誤時，有兩種解決方案可用：

**解決方案1**

將`XtkSecurity_FeatureFlag_SqlSensitive`設為`0`。 功能已停用。

**解決方案2**

修改`XtkSecurity_SqlSensitive_Methods`。 您可以將`<method name="TRUNCATE" action="block"/>`變更為`<method name="TRUNCATE" action="warn"/>`

為了保護資料庫的完整性，預設也會封鎖VACUUM FULL、REINDEX、CREATE INDEX、DROP INDEX等其他方法。 若要設定為警告而非封鎖，請務必小心。 這些方法在執行時可能會嚴重影響資料庫效能。

## JavaScript程式碼和進階JavaScript程式碼 {#javascript-code}

**[!UICONTROL JavaScript code]**&#x200B;和&#x200B;**[!UICONTROL Advanced JavaScript code]**&#x200B;活動會在工作流程的內容中執行JavaScript指令碼。 如需指令碼的詳細資訊，請參閱下列章節：

* [JavaScript 指令碼和範本](javascript-scripts-and-templates.md)
* [工作流程中的 JavaScript 程式碼範例](javascript-in-workflows.md)

### 執行延遲 {#exec-delay}

自20.2發行版本開始，**[!UICONTROL JavaScript code]**&#x200B;和&#x200B;**[!UICONTROL Advanced JavaScript code]**&#x200B;活動已新增執行延遲。 依預設，執行階段不能超過 1 小時。 在此延遲後，流程將中止並顯示錯誤訊息，活動執行將失敗。

您可以在下列活動中可用的&#x200B;**[!UICONTROL Stop execution after]**&#x200B;欄位中變更此延遲。

若要忽略此限制，您必須將值設定為&#x200B;**0**。

### JavaScript 程式碼 {#js-code-desc}

![JavaScript程式碼活動對話方塊，包含[標籤]、[停止執行]和[指令碼]欄位，以及[處理錯誤]選項](assets/javascript_code.png)

* **[!UICONTROL Script]**：編輯器的中央區域包含要執行的指令碼。

* **[!UICONTROL Process errors]**：請參考[處理錯誤](monitor-workflow-execution.md#processing-errors)。

### 進階 JavaScript 程式碼 {#adv-js-code-desc}

![進階JavaScript程式碼活動，包含首次呼叫和下次呼叫指令碼編輯器以及Ok轉變](assets/advanced_javascript_code.png)

* **[!UICONTROL First call]**：編輯器的第一個區域包含要在第一次呼叫期間執行的指令碼。
* **[!UICONTROL Next calls]**：編輯器的第二個區域包含下次呼叫時要執行的指令碼。
* **[!UICONTROL Transitions]**：您可以定義數個活動輸出轉變。
* **[!UICONTROL Schedule]**： **[!UICONTROL Schedule]**&#x200B;索引標籤可讓您排程何時觸發活動。

進階JavaScript是一項持續性的工作，如果未標示為已完成，則會定期召回。 若要終止工作並防止將來重新呼叫，您必須使用&#x200B;**[!UICONTROL Next calls]**&#x200B;區段中的&#x200B;**task.setCompleted()**&#x200B;方法：

```
task.postEvent(task.transitionByName("ok")); // to transition to Ok branch
task.setCompleted();

return 0;
```
