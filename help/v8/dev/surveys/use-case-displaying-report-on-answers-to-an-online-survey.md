---
product: campaign
title: 使用案例：顯示線上意見調查之答案的報表
description: 使用案例：顯示線上意見調查之答案的報表
feature: Surveys
version: Campaign v8, Campaign Classic v7
exl-id: 6be12518-86d1-4a13-bbc2-b2ec5141b505
TQID: 'https://experienceleague.adobe.com/8JCloZIvg2WQsoFoEq6zYnDcrUOSBXCXlrkF2hY0xhc'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
  - id: 71b1c383-45b9-57e0-b8cd-ea2e98a01a26
    internal-label: Surveys
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: ed29abcd-b6a8-4d4b-ab8b-b7e746973281
    internal-label: Web Forms
  - id: e739ee2b-6228-412e-878f-45de0791417d
    internal-label: Use cases
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '688'
ht-degree: 1%
---
# 使用案例：針對線上調查的回答顯示報告{#use-case-displaying-report-on-answers-to-an-online-survey}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何建立工作流程，以收集清單中的意見調查答案、從清單建立Cube，以及建立包含樞紐分析表的報表，以便檢視答案的劃分。

>[!ENDSHADEBOX]

>[!AVAILABILITY]
>
>調查不適用於[Campaign FFDA部署](../../architecture/enterprise-deployment.md)。



Adobe Campaign調查的回答可使用專用報告進行收集和分析。

在下列範例中，我們想要收集線上意見調查的結果，並將它們顯示在樞紐分析表中。

應用以下步驟：

1. 建立工作流程以復原意見調查的結果，並將結果儲存在清單中。
1. 使用清單中的資料建立立方結構。
1. 使用樞紐分析表建立報表，並檢視答案的劃分。

開始使用此使用案例之前，您需要具有調查存取權以及可分析的一組答案。

>[!NOTE]
>
>只有您已取得&#x200B;**問卷管理員**&#x200B;選項，才能實作此使用案例。 請檢查您的授權合約。

## 步驟1 — 建立資料收集和儲存工作流程 {#step-1---creating-the-data-collection-and-storage-workflow}

若要收集調查的答案，請套用下列步驟：

1. 建立工作流程並放置&#x200B;**[!UICONTROL Answers to a survey]**&#x200B;活動。 有關使用此活動的詳細資訊，請參閱[使用收集的資料](publish-track-and-use-collected-data.md#using-the-collected-data)。
1. 編輯活動並選取您要分析其答案的調查。
1. 啟用&#x200B;**[!UICONTROL Select all the answer data]**&#x200B;選項以收集所有資訊。

   ![已選取調查且Select已啟用所有答案資料的線上調查工作流程中的調查回應活動。](assets/reporting_usecase_1_01.png)

1. Select要擷取的欄（在此情況下，請選取所有已封存欄位）。 這些欄位包含答案。

   ![用於選擇要新增至輸出欄的已封存欄位的Select額外欄位對話方塊。](assets/reporting_usecase_1_02.png)

1. 設定回應收集方塊後，定位&#x200B;**[!UICONTROL List update]**&#x200B;型別活動以儲存資料。

   ![工作流程包含調查回應活動，此活動由結果轉換連結至清單更新活動。](assets/reporting_usecase_1_04.png)

   在此活動中，指定要更新的清單，並取消勾選&#x200B;**[!UICONTROL Purge and re-use the list if it exists (otherwise add to the list)]**&#x200B;選項：將答案新增到現有表格。 此選項可讓您參照立方體中的清單。 每次更新都不會重新產生連結至清單的結構描述，以確保使用此清單的Cube完整性。

   ![清單更新對話方塊具有清除功能，如果清單存在則重複使用清單選項，因此會將答案新增到清單中。](assets/reporting_usecase_1_03.png)

1. 啟動工作流程以確認其設定。

   ![線上意見調查工作流程圖表，其中包含已連線至清單更新的意見調查回應，準備開始。](assets/reporting_usecase_1_05.png)

   指定的清單會建立，並包含調查答案的結構描述。

1. 新增排程器，以自動進行每日答案收集和清單更新。

   **[!UICONTROL List update]**&#x200B;和&#x200B;**[!UICONTROL Scheduler]**&#x200B;活動在中詳細說明。

## 步驟2 — 建立立方結構、其測量值及其指示器 {#step-2---creating-the-cube--its-measures-and-its-indicators}

然後您可以建立立方結構並設定其計量：它們將用於建立將顯示在報告中的指標。 有關建立和設定多維資料集的詳細資訊，請參閱[開始使用多維資料集](../../reporting/gs-cubes.md)。

在此範例中，Cube是以先前建立的工作流程饋送之清單中的資料為基礎。

![Cube對話方塊使用選取的清單和WEB代表清單作為事實清單來回答線上調查。](assets/reporting_usecase_2_01.png)

定義要在報表中顯示的尺寸與測量。 在此處，我們要顯示合約日期與回應者的國家/地區。

![具有「國家/地區」和「部門」的「Cube維度」索引標籤，以及具有「已回答」、2016合約和2017合約的「計量」索引標籤。](assets/reporting_usecase_2_02.png)

**[!UICONTROL Preview]**&#x200B;索引標籤可讓您控制報表的呈現。

## 步驟3 — 建立報表並設定表格內的資料配置 {#step-3---creating-the-report-and-configuring-the-data-layout-within-the-table}

然後，您可以根據此立方結構建立報表，並處理資料與資訊。

![使用[線上意見調查]Cube範本及[建立]按鈕來建立新報告頁面。](assets/reporting_usecase_3_01.png)

根據您的需求調整資訊以顯示。

![2016與2017年合約計數（依國家區分）的線上調查報告表，其中「國家/地區」維度位於資料列中。](assets/reporting_usecase_3_02.png)
