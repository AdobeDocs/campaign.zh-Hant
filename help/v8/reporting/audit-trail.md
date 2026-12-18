---
product: campaign
title: 稽核軌跡
description: 瞭解如何使用Campaign稽核軌跡監控您的執行個體
feature: Audit Trail, Monitoring, Workflows
version: Campaign v8, Campaign Classic v7
exl-id: 6a937575-42d4-4dc5-8168-43c25bb2cde6
TQID: 'https://experienceleague.adobe.com/0a5LrtW8EomSlw-mLwLTplBpEPovWLC-sXFdoSQYhV0'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: cebd7cfa-b9fa-4d9f-a2ab-fce31f32c4a3
    internal-label: Audit trail
  - id: e519a22f-a06a-42fc-9d09-d78a3ab2c434
    internal-label: Monitoring guidelines
  - id: fcb46c0f-76e1-48bc-9dd0-fcf9d97526cf
    internal-label: Workflows
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '710'
ht-degree: 1%
---
# 稽核軌跡{#audit-trail}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何存取稽核軌跡、檢查對您的實體進行的最後修改，以及針對特定活動啟用或停用它以節省資料庫空間。

>[!ENDSHADEBOX]

Adobe Campaign中的&#x200B;**[!UICONTROL Audit trail]**&#x200B;功能提供您對執行個體內重要實體所做的所有修改的詳細記錄，通常是對執行個體的順利作業產生重大影響的修改。 它可作為即時記錄，在發生動作和事件時擷取詳細的清單。

>[!NOTE]
>
>Adobe Campaign不會稽核使用者許可權、範本、個人化或行銷活動中所做的變更。\
>稽核軌跡只能由執行個體的管理員管理。

+++ 深入瞭解稽核軌跡可用實體

* **結構描述稽核軌跡**：可讓您探索對結構描述所做的變更，以及識別進行這些修改的人和發生時間。

  如需結構描述的詳細資訊，請參閱此[頁面](../dev/schemas.md)。

* **工作流程稽核軌跡**&#x200B;會追蹤與工作流程相關的所有動作，包括：

  * 開始
  * 暫停
  * 停止
  * 重新啟動
  * 清除等於動作清除歷史記錄
  * 模擬在模擬模式下等於動作「開始」的專案
  * 立即喚醒等於動作執行擱置中的工作
  * 無條件停止

  如需工作流程的詳細資訊，請參閱此[頁面](../../automation/workflow/about-workflows.md)。

  如需如何監視工作流程的詳細資訊，請參閱[專屬區段](../../automation/workflow/monitor-workflow-execution.md)。

* **選項稽核軌跡**&#x200B;可讓您檢查活動和對選項進行的最後修改。

  如需選項的詳細資訊，請參閱此[頁面](https://experienceleague.adobe.com/zh-hant/docs/campaign-classic/using/installing-campaign-classic/appendices/configuring-campaign-options)。

* **傳遞稽核軌跡**&#x200B;可讓您檢查活動和對傳遞進行的最後修改。

  如需傳遞的詳細資訊，請參閱此[頁面](../start/create-message.md)。

* **外部帳戶**&#x200B;可讓您檢查對外部帳戶所做的修改，這些修改由技術流程（如技術工作流程或行銷活動工作流程）使用。

  如需外部帳戶的詳細資訊，請參閱此[頁面](../config/external-accounts.md)。

* **傳遞對應**&#x200B;可讓您監視活動以及最近對傳遞對應所做的修改。

  如需傳遞對應的詳細資訊，請參閱此[頁面](../audiences/target-mappings.md)。

* **網頁應用程式**&#x200B;可讓您檢查在Campaign V8中對網頁表單所做的修改，這些修改用於建立具有輸入和選擇欄位的頁面，並且可能包含來自資料庫的資料。

  如需網頁應用程式的詳細資訊，請參閱此[頁面](../dev/webapps.md)。

* **選件**&#x200B;可讓您檢查活動和對您的選件進行的最後修改。

  如需優惠方案的詳細資訊，請參閱此[頁面](../interaction/interaction.md)。

* **操作員**&#x200B;可讓您監視活動以及最近對操作員所做的修改。

  如需運運算元的詳細資訊，請參閱此[頁面](../interaction/interaction-operators.md)。

+++

## 存取稽核軌跡 {#accessing-audit-trail}

若要存取執行個體的&#x200B;**[!UICONTROL Audit trail]**：

1. 存取執行個體的&#x200B;**[!UICONTROL Explorer]**&#x200B;功能表。

1. 在&#x200B;**[!UICONTROL Administration]**&#x200B;功能表下，選取&#x200B;**[!UICONTROL Audit]**&#x200B;然後&#x200B;**[!UICONTROL Audit Trail]**。

   已選取[管理]、[稽核]、[稽核軌跡]以及稽核實體清單的![總管樹狀結構](assets/audit-trail-1.png)

1. **[!UICONTROL Audit trail]**&#x200B;視窗會開啟，其中包含您的實體清單。 Adobe Campaign將稽核其他實體的建立、編輯和刪除動作。

   Select其中一個實體，以進一步瞭解最後的修改。

1. **[!UICONTROL Audit entity]**&#x200B;視窗會提供您所選實體的詳細資訊，例如：

   * **[!UICONTROL Type]**：工作流程、選項、傳遞或結構描述。
   * **[!UICONTROL Entity]**：活動的內部名稱。
   * **[!UICONTROL Modified by]**：上次修改此實體的人員使用者名稱。
   * **[!UICONTROL Action]**：此實體上執行的最後一個動作，已建立、已修改或已刪除。
   * **[!UICONTROL Modification date]**：在此實體上執行上一個動作的日期。

   ![稽核實體詳細資料顯示型別、實體、修改者、動作和修改日期](assets/audit-trail-2.png)

>[!NOTE]
>
>根據預設，**[!UICONTROL Audit logs]**&#x200B;的保留期間設為180天。 您可以在部署精靈中修改此值。

## 啟用/停用稽核軌跡 {#enable-disable-audit-trail}

例如，如果您想在資料庫上節省一些空間，可以輕鬆地為特定活動啟用或停用稽核軌跡。

若要這麼做：

1. 存取執行個體的&#x200B;**[!UICONTROL Explorer]**&#x200B;功能表。

1. 在&#x200B;**[!UICONTROL Administration]**&#x200B;功能表下，選取&#x200B;**[!UICONTROL Platform]**&#x200B;然後&#x200B;**[!UICONTROL Options]**。

1. 根據您想要啟用/停用的實體，Select會提供下列其中一個選項：

   * 針對工作流程： **[!UICONTROL XtkAudit_Workflows]**
   * 針對結構描述： **[!UICONTROL XtkAudit_DataSchema]**
   * 選項： **[!UICONTROL XtkAudit_Option]**
   * 針對傳遞： **[!UICONTROL XtkAudit_Delivery]**
   * 針對外部帳戶： **[!UICONTROL XtkAudit_ExtAccount]**
   * 傳遞對應： **[!UICONTROL XtkAudit_DeliveryMapping]**
   * 針對Web應用程式： **[!UICONTROL XtkAudit_WebApp]**
   * 選件： **[!UICONTROL XtkAudit_Offer]**
   * 針對運運算元： **[!UICONTROL XtkAudit_Operator]**
   * 針對每個實體： **[!UICONTROL XtkAudit_Enable_All]**

   在「管理」下的![選項清單，Platform在XtkAudit_上篩選，並選取XtkAudit_Delivery選項](assets/audit-trail-3.png)

1. 如果要啟用實體，請將&#x200B;**[!UICONTROL Value]**&#x200B;變更為1；如果要停用實體，請變更為0。

   ![XtkAudit_Delivery選項，其值（整數）欄位設為1以啟用稽核軌跡](assets/audit-trail-4.png)

1. 按一下 **[!UICONTROL Save]**。
