---
product: campaign
title: 核准
description: 核准
feature: Workflows, Approvals
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 9e57d21c-ce16-448d-97f1-8c6844acb37b
TQID: 'https://experienceleague.adobe.com/wmqV-ZCTwYaGQHTxIZ3iZpv9cTR4TrGDtXuV-YfF1Io'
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
source-wordcount: '646'
ht-degree: 0%
---
# 核准{#approval}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何將核准工作指派給操作者、自訂他們收到的訊息，以及定義可能的答案，以便讓工作流程在等待回覆時執行其他工作。

>[!ENDSHADEBOX]

**核准**&#x200B;任務需要運運算元的參與。 操作員會獲得一項任務，且可以透過電子郵件、使用電子郵件訊息中連結的網頁或透過主控台進行回應。

## 任務指派 {#task-assignment}

依預設，核准會指派給一組操作者。 此群組代表一個角色，例如「新聞稿內容群組」或「新聞稿目標群組」。 群組中的每個運運算元都可以回答，但只考慮第一個回覆（多重核准的情況除外）。

如有必要，您可以將核准任務指派給單一運運算元，或由篩選器定義的一組運運算元。

* 若要選取單一運運算元，請在&#x200B;**[!UICONTROL Assignment type]**&#x200B;欄位中選取&#x200B;**[!UICONTROL Operator]**&#x200B;值，並在&#x200B;**[!UICONTROL Assignee]**&#x200B;欄位的下拉式清單中選取相關運運算元。

  ![指派型別清單開啟且運運算元反白顯示的核准活動](assets/s_advuser_validation_box_assign.png)

  >[!CAUTION]
  >
  >只有選取的運運算元才有權核准任務。

* 您可以定義用於篩選核准運運算元的查詢。 若要這麼做，請在&#x200B;**[!UICONTROL Assignment type]**&#x200B;欄位中選取&#x200B;**[!UICONTROL Filter]**&#x200B;值，然後按一下&#x200B;**[!UICONTROL Advanced parameters...]**&#x200B;連結以定義篩選條件，如下列範例所示：

  ![核准活動設為[篩選]，且使用[進階]引數篩選條件，其中Department等於值](assets/s_advuser_validation_box_filter.png)

在單一核准的事件中，對應於操作員選擇的轉變已啟用，任務已完成：其他操作員無法回覆。

如果有多個核准，則會啟用與每個運運算元選擇相對應的轉變。 當群組的所有操作者都已回覆或任務已過期時，任務即會完成。

此活動不會阻礙處理，且工作流程可在等待回覆時執行其他工作。

操作員可以從使用者端主控台核准指派給該操作員的工作。 具有管理員許可權的操作員可以檢視和刪除指派給任何操作員的任務，但不能回覆這些任務。

修改活動的標題或訊息本文並不會影響目前的工作，但另一方面，修改可能的選擇會直接影響目前的工作，這會自動繼承新的選擇清單。

可從&#x200B;**[!UICONTROL Administration > Production > Objects created automatically > Approvals pending]**&#x200B;節點存取&#x200B;**核准**&#x200B;型別工作：操作者可直接透過此檢視存取核准表單。

![具有[作業核准]視窗的核准擱置清單，顯示訊息，[選擇是或否]及[核准]按鈕](assets/s_advuser_validation_from_console.png)

## 屬性 {#properties}

可在傳送給稽核者的訊息中使用自訂變數。 它們可以插入訊息標題或內文中。

![核准活動，其個人化功能表用於將活動和事件變數插入[標題]欄位](assets/edit_validation.png)

此&#x200B;**[!UICONTROL Title]**&#x200B;欄位包含訊息的標題：這是已傳送電子郵件訊息的主旨。 標題及訊息內文皆為JavaScript範本，因此可包含根據工作流程內容計算的值。

編輯器下半部分可讓您定義可能的答案清單。 每個答案都有一個對應的轉變。 名稱是內部識別碼，而標籤是將顯示在選項清單中的文字。

按一下&#x200B;**[!UICONTROL Advanced parameters...]**&#x200B;連結以選取要用來通知操作員的傳遞範本。 預設範本（內部名稱「notifyAssignee」）會採用標題和訊息，並將連結新增至用於回答的網頁。

此範本可以修改以個人化訊息版面，但最好製作副本。 不得修改目標定位機制（外部檔案、目標對應），因為通知需要它才能正確運作。

在[定義核准](define-approvals.md)中顯示核准範例。

## 輸出引數 {#output-parameters}

* **[!UICONTROL response]**

  和回應相關的註解

* **[!UICONTROL responseOperator]**

  已回應的運運算元的識別碼。 此欄位是數值，但是&#x200B;**[!UICONTROL String]**&#x200B;欄位。
