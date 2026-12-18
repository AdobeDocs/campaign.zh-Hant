---
product: campaign
title: 本地核准
description: 本地核准
feature: Workflows, Approvals
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 172b6827-ddfc-4c6e-87c9-eb49e73ab3ab
TQID: 'https://experienceleague.adobe.com/wVcQzhDcvinh3rooWklkMsf-KQvWepqYcgcgrHlbdXg'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: fcb46c0f-76e1-48bc-9dd0-fcf9d97526cf
    internal-label: Workflows
  - id: ce296ecd-3d06-45ab-83c3-37214e8ce31c
    internal-label: Approvals
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '861'
ht-degree: 2%
---
# 本地核准{#local-approval}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何設定目標核准通知和傳遞回饋意見報告的本機核准活動，以及核准工作流程傳遞，以便在傳送傳遞前設定收件者核准程式。

>[!ENDSHADEBOX]

整合至目標定位工作流程後，**[!UICONTROL Local approval]**&#x200B;活動可讓您在傳送傳遞前設定收件者核准程式。

![具有Target核准通知動作、核准管理和[產生補充]選項的本機核准活動。](assets/local_validation_0.png)

>[!CAUTION]
>
>若要使用此活動，您必須已購買「分散式行銷」模組，此為行銷活動選項。 請檢查您的授權合約。

如需具有散發範本的&#x200B;**[!UICONTROL Local approval]**&#x200B;活動的範例，請參閱[使用本機核准活動](local-approval-activity.md)。

首先，輸入活動和&#x200B;**[!UICONTROL Action to execute]**&#x200B;欄位的標籤：

![本機核准活動標籤與要執行的動作：目標核准通知或傳遞回饋意見報告。](assets/local_validation_1.png)

* Select的&#x200B;**[!UICONTROL Target approval notification]**&#x200B;選項，可在傳遞前傳送通知電子郵件給本機主管，要求他們核准指派給他們的收件者。

* **增量查詢**：可讓您執行查詢並計畫其執行。 請參閱[增量查詢](incremental-query.md)區段。

  ![本機驗證網頁，內含依性別及其狀態區分的收件者傳遞回饋清單：已傳送、已開啟、已點按](assets/local_validation_intro_3.png)

## 目標核准通知 {#target-approval-notification}

在此情況下，**[!UICONTROL Local approval]**&#x200B;活動會放置在上游鎖定目標和傳遞之間：

![本機驗證活動置於查詢1和傳遞之間的工作流程。](assets/local_validation_2.png)

如果收到目標核准通知，則要輸入的欄位包括：

![目標核准通知的本機核准欄位：發佈內容、核准型別、範本、提醒。](assets/local_validation_3.png)

* **[!UICONTROL Distribution context]**：如果您使用&#x200B;**[!UICONTROL Split]**&#x200B;型別活動來限制目標母體，請選取&#x200B;**[!UICONTROL Specified in the transition]**&#x200B;選項。 在此情況下，會在分割活動中輸入發佈範本。 如果您未限制目標母體，請在此處選取&#x200B;**[!UICONTROL Explicit]**&#x200B;選項，並在&#x200B;**[!UICONTROL Data distribution]**&#x200B;欄位中輸入分佈範本。

  如需建立資料發佈範本的詳細資訊，請參閱[限制每個資料發佈的子集記錄數目](split.md#limit-the-number-of-subset-records-per-data-distribution)。

* **[!UICONTROL Approval management]**

  * Select傳遞範本，以及用於電子郵件通知的主題。 預設範本可供使用： **[!UICONTROL Local approval notification]**。 您也可以新增說明，此說明會出現在核准和回饋通知的收件者清單上方。
  * 指定與核准期限（從核准開始的日期或期限）相對應的&#x200B;**[!UICONTROL Approval type]**。 在此日期，工作流程會再次開始，而未核准的收件者不會納入目標定位的考量。 傳送通知後，活動會排入佇列，以便本機主管可以核准其連絡人。

    >[!NOTE]
    >
    >依預設，開始核准程式時，活動會暫停三天。

    您也可以新增一或多個提醒，通知本機主管即將到達截止日期。 若要這麼做，請按一下&#x200B;**[!UICONTROL Add a reminder]**&#x200B;連結。

* **[!UICONTROL Complementary set]**： **[!UICONTROL Generate complement]**&#x200B;選項可讓您產生第二個集合，其中包含所有未核准的目標。

  >[!NOTE]
  >
  >此選項預設為停用。

## 傳遞回饋意見報告 {#delivery-feedback-report}

在這種情況下，**[!UICONTROL Local approval]**&#x200B;活動會放置在傳送之後：

![在傳遞活動後置有等待和本機驗證2活動的工作流程。](assets/local_validation_4.png)

若是傳送意見反應報告，必須輸入下列欄位：

![本機核准已設定為傳遞回饋意見報告，並在轉換傳遞選項和範本中指定。](assets/local_validation_workflow_4.png)

* 如果傳遞是在先前的活動期間輸入，則Select **[!UICONTROL Specified in the transition]**&#x200B;選項。 Select **[!UICONTROL Explicit]**&#x200B;以在本機核准活動中指定傳遞。
* Select傳遞範本和通知電子郵件的物件。 有一個預設範本： **[!UICONTROL Local approval notification]**。

## 範例：核准工作流程傳遞 {#example--approving-a-workflow-delivery}

此範例說明如何設定工作流程傳送的核准流程。 如需建立傳遞工作流程的詳細資訊，請參閱[範例：傳遞工作流程](delivery.md#example--delivery-workflow)區段。

操作員可透過下列兩種方式之一核准傳送：使用電子郵件訊息中連結的網頁，或透過使用者端主控台。

* 網頁核准

  傳送給管理員群組操作員的電子郵件可讓您核准傳遞目標。 訊息會使用定義的文字，而JavaScript運算式會由計算值取代（在此案例中為「574」）

  若要核准傳遞，請按一下相關連結，並登入Adobe Campaign使用者端主控台。

  ![要求核准的電子郵件，詢問是否要核准574位收件者，並附上按一下此處以回覆連結。](assets/new-workflow-valid-webaccess.png)

  進行選擇並按一下&#x200B;**[!UICONTROL Submit]**&#x200B;按鈕。

  ![包含[備註]欄位、[是]與[否]選項及[提交]按鈕的核准網頁。](assets/new-workflow-valid-webaccess-confirm.png)

* 透過使用者端主控台核准

  在樹狀結構中，**[!UICONTROL Administration > Production > Objects created automatically > Approvals pending]**&#x200B;節點包含要由目前連線的運運算元核准的工作清單。 清單應顯示一行。 連按兩下此行以回應。 下列視窗隨即顯示：

![在[使用者端主控台]和[工作核准]視窗中選取[是]及[核准]按鈕的核准擱置節點。](assets/new-workflow-7.png)

Select **是**，然後按一下&#x200B;**[!UICONTROL Approve]**。 訊息會通知您已記錄回應。

返回工作流程畫面：大約10秒後，圖表顯示如下：

![核准後的工作流程圖表：傳遞、核准、傳遞控制及結束，並遵循「是」分支。](assets/new-workflow-8.png)

工作流程已執行&#x200B;**[!UICONTROL Delivery control]**&#x200B;任務，在此案例中即表示開始先前建立的傳遞。 工作流程已完成，並未發生錯誤。
