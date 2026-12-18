---
product: campaign
title: 定義核准
description: 透過核准，操作員能夠決定管理工作流程的管理決策，或確認其繼續執行
feature: Approvals
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 8ac159c1-fd2e-4fb9-8275-18154f6f210c
TQID: 'https://experienceleague.adobe.com/D-Yo0xuEnL3MSX6VWZqAVKpF3XSIzdf--0qQlZbB5mg'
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
  - id: e3988c18-3cfa-4f16-b812-ac2d2b1056fa
    internal-label: Permissions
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
source-wordcount: '922'
ht-degree: 2%
---
# 定義核准 {#defining-approvals}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何透過電子郵件或主控台回應核准、指派操作員群組，以及設定有效期，讓操作員決定管理工作流程或確認其繼續執行。

>[!ENDSHADEBOX]

透過核准，操作人員可以決定管理工作流程決策，或確認繼續執行。

訊息會傳送給一組運運算元，而工作流程會等待回應後再繼續。 工作流程不會停止，且可能會發生其他操作。 例如，可能有多個同時核准待處理。

核准可包含多個供運運算元選擇的選項。 但是，可以將選擇數量限製為一個，以便向操作員提交要執行的任務，例如執行定位。 執行工作之後，運運算元可以回應（接著處理繼續）。 下列範例說明這些核准型別：

![傳遞驗證核准導致傳送、通知拒絕和通知修改請求的工作流程](assets/validation-1.png)

在作業中，所有需要核准的階段均以相同的原則為基礎。

![具有[核准]功能表的[行銷活動傳遞]區塊，其中顯示[核准內容]和[核准目標]，兩者皆為未決核准](assets/validation-1-in-op.png)

運運算元可透過下列兩種方式之一進行回應：使用電子郵件訊息中連結的網頁進行驗證，或是透過主控台進行驗證。

>[!NOTE]
>
>儲存回應後，即無法修改回應。

## 依據電子郵件的核准 {#sending-emails}

您可能會收到包含網頁連結的核准訊息，您可透過該連結做出回應。 目標操作員若要收到核准電子郵件，其電子郵件地址必須為完整。 如果不是這種情況，運運算元必須使用主控台進行回應。

核准電子郵件會持續傳送。 預設傳遞範本為&#x200B;**[!UICONTROL notifyAssignee]**：它儲存在&#x200B;**[!UICONTROL Administration > Campaign management > Technical delivery templates]**&#x200B;資料夾中。 此情境可自訂，也建議製作復本並變更每個活動的範本。

透過此範本建立的傳遞儲存在&#x200B;**[!UICONTROL Administration > Production > Objects created automatically > Technical deliveries > Workflow notifications]**&#x200B;資料夾中。

## 透過主控台的核准 {#approval-via-the-console}

在作業中，要核准的元素會顯示在行銷活動控制面板上。

對於技術工作流程，可以從&#x200B;**[!UICONTROL Administration > Production > Objects created automatically > Pending approvals]**&#x200B;資料夾中的樹狀結構存取使用者可以核准的任務。

![總管樹狀結構，包含管理>生產>自動建立的物件>等待核准已選取](assets/validation-node.png)

## 群組 {#groups}

核准會指派給透過篩選條件選取的一組操作員、單一操作員或一組操作員。

1. 對於最簡單的核准形式，作業會在操作員回應後立即完成。 嘗試回應的其他操作員將會收到通知，指出有人已經完成此操作。
1. 如需多個核准，請參考[多個核准](#multiple-approval)。

核准的運運算元群組應指定為角色或函式，而非已命名的個人。 例如，「行銷活動預算」群組比「Harry&#39;s group」更適合。 我們建議群組內至少要有兩位可核准任務的人。 如此一來，如果一個元件不存在，另一個元件可以回應。

## 到期 {#expirations}

有效期限是指用於不同活動型別中的特定轉變，尤其是在核准中。 您可以使用有效期在指定時間後觸發動作，而不需要回應。 例如，它也可用於追蹤工作流程並將核准指派給不同群組。

活動核准屬性中的第二個索引標籤可讓您定義一或多個有效期。 事實上，您可以定義多種到期型別。

![包含到期詳細資訊視窗的[核准到期]索引標籤，以及延遲選項的[到期]型別清單](assets/expiration.png)

若要新增到期時間，請按一下&#x200B;**[!UICONTROL Add]**。 每個已建立的到期時間都會新增一個轉變。 您可以：

* 按一下清單中的儲存格（或按F2），直接修改一般引數。
* 或按一下&#x200B;**[!UICONTROL Detail...]**&#x200B;按鈕以編輯運算式。

>[!NOTE]
>
>不必指定過期順序，因為過期會依時間順序處理。

當延遲逾時時，**[!UICONTROL Do not terminate the task]**&#x200B;選項會讓核准保持作用中。 此模式可以在保持核准作用中時管理提醒：操作員仍然可以回應。 此選項預設為停用，這表示工作會在到期時被視為已完成，且運運算元可能不會再回應。

您可以建立四種型別的有效期：

* **工作開始後延遲**：將指定的時間長度新增至啟用核准的日期，以計算到期日。
* **在指定日期之後延遲**：到期的計算方式是將時間長度新增至您指定的日期。
* **在指定日期之前延遲**：到期的計算方式是從您指定的日期減去時間長度。
* **由指令碼計算的到期時間**：到期時間是使用JavaScript計算的。

  下列範例會在開始傳遞的日期前24小時計算到期時間（由&#x200B;**vars.deliveryId**&#x200B;識別）：

  ```
  var delivery = nms.delivery.get(vars.deliveryId)
  var expiration = delivery.scheduling.contactDate
  var oneDay = 1000*60*60*24
  expiration.setTime(expiration.getTime() - oneDay)
  return expiration
  ```

## 多重核准 {#multiple-approval}

多重核准是一種可讓所有核准操作者回應的機制。 系統會為每個回應啟用轉變。

多重核准對於投票或調查機制很有用。 您可以計算答案，並透過新增截止日期在指定時段後處理結果。

## 必要權利 {#required-rights}

群組中的操作者必須至少具備以下許可權，才能回應核准請求：

* 工作流程的寫入許可權。
* 包含要核准之任務的檔案夾的讀寫許可權。

「工作流程執行」群組具有下列許可權。 新增至此群組的操作員有權回應核准請求。
