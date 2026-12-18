---
product: campaign
title: 進階參數
description: 進階參數
feature: Workflows, Data Management
role: User, Admin
version: Campaign v8, Campaign Classic v7
exl-id: aafd977e-c8af-426b-904c-8388c9d8e595
TQID: 'https://experienceleague.adobe.com/ayYWipGQV7JpZMC1751hJD9Vj47UYT89zplV1pl-3Uo'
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
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '566'
ht-degree: 4%
---
# 進階參數{#advanced-parameters}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何使用[進階]索引標籤來控制執行，設定任務耗時過長而不影響工作流程作業的警告，以及定義活動發生錯誤時要執行的動作。

>[!ENDSHADEBOX]

活動的屬性畫面有&#x200B;**[!UICONTROL Advanced]**&#x200B;標籤，可讓您定義發生錯誤時的行為、活動的執行期間，以及輸入初始化指令碼。 此標籤有兩個版本：

* 簡化版本（針對執行個體的&#x200B;**[!UICONTROL Start]**&#x200B;和&#x200B;**[!UICONTROL End]**&#x200B;活動）

  ![開始活動的簡化進階索引標籤，包含名稱、影像、初始化指令碼和註解欄位。](assets/wf-advanced-basic.png)

* 更詳細的版本（例如&#x200B;**[!UICONTROL Query]**&#x200B;活動的）

  ![查詢活動的詳細進階索引標籤，包含執行、相似性、行為、時區和錯誤管理欄位。](assets/wf-advanced-full.png)

將在&#x200B;**[!UICONTROL Advanced]**&#x200B;索引標籤中輸入的欄位在以下各節中詳細說明。

## 名稱 {#name}

此欄位包含活動的內部名稱。

## 影像 {#image}

此欄位可讓您變更連結至活動的影像。 如需詳細資訊，請參閱[變更活動影像](change-activity-images.md)。

## 執行 {#execution}

此欄位可讓您定義觸發任務時要執行的動作。 有三個可能的選項：

通常在購物車中按一下右鍵活動以選取這些選項。

* **[!UICONTROL Normal]**：活動會照常執行。
* **[!UICONTROL Do not activate]**：此任務和下列所有任務（在相同分支中）都不會執行。
* **[!UICONTROL Activate but do not execute]**：此任務和下列所有任務（在相同分支中）會自動停止。 如果您想在任務啟動時到達該處，這會很有用。 若要手動執行工作，請在活動上按一下滑鼠右鍵，然後選取&#x200B;**[!UICONTROL Normal execution]**。

## 相似性 {#affinity}

您可以選擇在特定電腦上強制執行工作流程或工作流程活動。 若要這麼做，您必須在工作流程或相關活動的層級定義一或多個屬性。


## 最大 執行期間 {#max--execution-period}

此欄位可讓您設定當任務花費太久時的警告。 這不會影響工作流程作業。 如果工作在&#x200B;**[!UICONTROL Max. execution period]**&#x200B;結束前未完成，**[!UICONTROL Instance monitoring]**&#x200B;頁面會顯示此工作流程的警告。 透過首頁的&#x200B;**[!UICONTROL Monitoring]**&#x200B;索引標籤存取此頁面。

## 行為 {#behavior}

此欄位可讓您定義要套用於使用非同步工作的行為。 您有兩個選擇：

* **[!UICONTROL Several tasks authorized]**：可以同時執行數個工作，即使第一個工作尚未完成。
* **[!UICONTROL The current task has priority]**：進行中的任務優先順序。 只要任務仍在進行中，就不會執行其他任務。

## 時區 {#time-zone}

此欄位可讓您選取活動的時區。 有關詳細資訊： [管理時區](managing-time-zones.md)。

## 發生錯誤時 {#in-case-of-errors}

此欄位可讓您定義活動發生錯誤時要執行的動作。 您有兩個選擇：

* **[!UICONTROL Suspend the process]**：工作流程已自動停止。 其狀態變更為&#x200B;**[!UICONTROL Failed]**。 問題解決後，請重新啟動工作流程。
* **[!UICONTROL Ignore]**：此任務和下列所有任務（在相同分支中）都不會執行。 這對於週期性任務非常有用。 如果分支有排程器放在上游，它將在下一個執行日期照常啟動。
* **[!UICONTROL Abort on error]**：工作流程已自動停止，無法重新啟動。 其狀態變更為&#x200B;**[!UICONTROL Failed]**。

## 初始化指令碼 {#initialization-script}

此欄位可讓您初始化變數或修改活動屬性。 如需詳細資訊，請參閱： [JavaScript指令碼和範本](javascript-scripts-and-templates.md)。

## 評論 {#comment}

**[!UICONTROL Comment]**&#x200B;欄位是免費欄位，可讓您新增說明。
