---
title: Campaign中的金鑰管理
description: 開始使用金鑰管理
feature: Configuration, FFDA
role: Developer
level: Intermediate
exl-id: ef06cb6b-1b25-4dbe-8fd0-f880ec9d645b
TQID: 'https://experienceleague.adobe.com/DfuZXr3sXnip35yNPRvZBDZ1BVb6dJFWYA2j90vc7RE'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
  - id: b12f6872-9271-4369-85e5-86969a0b99a2
    internal-label: APIs
  - id: b82389f8-9b5e-4083-8e3b-3cef299fb8b9
    internal-label: Schemas
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: 702a1f63-4da5-5981-83b3-4d5b14e90420
    internal-label: FFDA
subfeature_v2:
  - id: cfc95e9b-b035-4403-a6a9-b27a8a053a37
    internal-label: PI
  - id: fcb46c0f-76e1-48bc-9dd0-fcf9d97526cf
    internal-label: Workflows
  - id: a14877cc-63b1-41d9-bf0b-5f97cadd0417
    internal-label: Configuration guidelines
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
topic_v2:
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '720'
ht-degree: 2%
---
# 金鑰管理和唯一性 {#key-management}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何使用Unicity警示工作流程、讀取Audit Unicity表格，以及套用傳遞、更新資料和查詢護欄，以降低在企業(FFDA)部署中插入重複金鑰的風險。

>[!ENDSHADEBOX]

在[Enterprise (FFDA)部署](enterprise-deployment.md)的內容中，主索引鍵是通用唯一識別碼(UUID)，這是字元字串。 若要建立此UUID，結構描述的主要元素必須包含設定為&#x200B;**true**&#x200B;的&#x200B;**autouuid**&#x200B;和&#x200B;**autopk**&#x200B;屬性。

Adobe Campaign v8使用[!DNL Snowflake]作為核心資料庫。 [!DNL Snowflake]資料庫的分散式架構未提供機制來確保資料表中索引鍵的唯一性：一般使用者負責Adobe Campaign資料庫中的索引鍵一致性。

若要保留關聯式資料庫的一致性，必須避免索引鍵上的重複專案，尤其是主索引鍵上的重複專案。 主索引鍵上的重複專案會導致資料管理工作流程活動發生問題，例如&#x200B;**查詢**、**調解**、**更新資料**&#x200B;等等。 這對於在更新[!DNL Snowflake]資料表時定義適當的調解條件至關重要。


>[!CAUTION]
>
>重複的金鑰不限於UUID。 這可能與ID有關，包括在自訂表格中建立的自訂金鑰。


## Unicity Service{#unicity-service}

Unicity Service是Cloud Database Manager元件，可協助使用者保留及監視Cloud Database表格中唯一關鍵值限制的完整性。 這可讓您降低插入重複金鑰的風險。

由於Cloud Database不強制執行unicity限制，因此Unicity Service降低了使用Adobe Campaign管理資料時插入重複專案的風險。

### 唯一性工作流程{#unicity-wf}

Unicity Service隨附專屬的&#x200B;**[!UICONTROL Unicity alerting]**&#x200B;內建工作流程，可監視單向性限制，並在偵測到重複專案時發出警報。

此技術工作流程可從Campaign Explorer的&#x200B;**[!UICONTROL Administration > Production > Technical workflows > Full FFDA Unicity]**&#x200B;節點取得。 **不可修改**。

此工作流程會檢查所有自訂和內建方案，以偵測重複的列。

![Unicity警示(ffdaUnicity)工作流程：結構描述檢查、偵測到重複的資料列測試、警示、結束和清理活動](assets/unicity-alerting-wf.png)

如果&#x200B;**[!UICONTROL Unicity alerting]** (ffdaUnicity)工作流程偵測到某些重複的索引鍵，則會將其新增至特定的&#x200B;**稽核Unicity**&#x200B;表格，其中包括結構描述名稱、索引鍵型別、受影響的列數和日期。 您可以從&#x200B;**[!UICONTROL Administration > Audit > Key Unicity]**&#x200B;節點存取重複的金鑰。

![索引鍵唯一性清單，包含結構描述Id、索引鍵定義、索引鍵型別、重複值、重複計數、建立日期](assets/unicity-table.png)

身為資料庫管理員，您可以使用SQL活動來移除重複專案，或聯絡Adobe客戶服務以取得更多指引。

### 警報{#unicity-wf-alerting}

偵測到重複的金鑰時，會傳送特定通知給&#x200B;**[!UICONTROL Workflow Supervisors]**&#x200B;運運算元群組。 可在&#x200B;**[!UICONTROL Unicity alerting]**&#x200B;工作流程的&#x200B;**警報**&#x200B;活動中變更此警報的內容和對象。

![&#x200B; Unicity警示中的警示活動，已指派給具有重複金鑰訊息的工作流程主管群組](assets/wf-alert-activity.png)


## 其他護欄 {#duplicates-guardrails}

Campaign提供一組新護欄，以防止在[!DNL Snowflake]資料庫中插入重複的金鑰。

>[!NOTE]
>
>從Campaign v8.3開始提供這些護欄。 若要檢查您的版本，請參閱[Campaign v8相容性矩陣](../start/compatibility-matrix.md)

### 傳遞準備 {#remove-duplicates-delivery-preparation}

Adobe Campaign會在傳送準備期間自動移除對象中任何重複的UUID。 此機制可防止在準備傳送時發生任何錯誤。 身為一般使用者，您可以在傳送記錄中檢查此資訊：由於金鑰重複，部分收件者可從主要目標中排除。 在這種情況下，會顯示下列警告： `Exclusion of duplicates (based on the primary key or targeted records)`。

![傳遞記錄，其行以箭號](assets/exclusion-duplicates-log.png)標示排除重複專案（根據目標籤錄的主鍵）

### 更新工作流程中的資料 {#duplicates-update-data}

在[Enterprise (FFDA)部署](enterprise-deployment.md)的內容中，您無法選取內部金鑰(UUID)作為欄位來更新工作流程中的資料。

![使用收件者(nms:recipient)的欄位選取器更新資料活動，其中無法選取任何內部索引鍵欄位](assets/update-data-no-internal-key.png)

### 查詢包含重複專案的結構描述 {#query-with-duplicates}

當工作流程開始在結構描述上執行查詢時，Adobe Campaign會檢查是否在[稽核唯一性表格](#unicity-wf)中報告任何重複記錄。 若是如此，工作流程會記錄警告，因為對重複資料的後續操作可能會影響工作流程結果。

![違反警告Unicity條件約束的工作流程記錄。 在結構描述nms:recipient](assets/query-with-duplicates.png)上找到重複的資料

此檢查會在下列工作流程活動中執行：

* 查詢
* 增量查詢
* 讀取清單


>[!NOTE]
>
>如果您要從其他Campaign版本轉換，必須移除重複專案、疑難排解並清理資料，以避免影響轉換。
