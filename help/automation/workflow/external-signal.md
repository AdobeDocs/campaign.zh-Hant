---
product: campaign
title: 外部訊號
description: 進一步瞭解外部訊號工作流程活動
feature: Workflows
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 45cb95ec-77bf-4bab-895f-b94f6ce660fd
TQID: 'https://experienceleague.adobe.com/w1Sip-iisntO8WLiUhYCqr-9DeiGY1F2eiU2CUSDF7c'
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
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '235'
ht-degree: 1%
---
# 外部訊號{#external-signal}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何使用外部訊號活動、透過PostEvent呼叫啟動其轉變，以及定義未收到訊號時的到期事件，以便在工作流程中觸發執行一組工作。

>[!ENDSHADEBOX]

**外部訊號**&#x200B;活動可讓您觸發執行工作流程中的一組工作至排程。

「外部訊號」任務啟動時，會無限期暫停或直到指定時段結束。 其轉變由SOAP呼叫&#x200B;**PostEvent(sessionToken， workflowId， activity， transition， parameters， complete)啟動。** **[!UICONTROL complete]**&#x200B;引數可讓工作完成，因此不會對後續呼叫做出反應。

如需有關PostEvent函式的進一步資訊，請參閱有關SOAP呼叫的線上檔案。

您可以設定此活動，以便在未收到訊號時定義事件。 若要這麼做，請編輯活動並按一下&#x200B;**[!UICONTROL Expiration]**&#x200B;標籤。 按一下&#x200B;**[!UICONTROL Insert]**&#x200B;按鈕以建立及設定事件。

![外部訊號到期索引標籤列出三個到期日，到期詳細資訊視窗已開啟](assets/edit_signal.png)

有效期的設定在[有效期](define-approvals.md)中詳細說明。

**延遲**&#x200B;欄位可讓您以您選擇的單位指定到期延遲。 請參閱[等待](wait.md)。

每行代表一種到期型別，並與轉換重合。

![外部訊號活動，具有輸出轉換到期、到期2、到期3和新的](assets/external_sign_diag.png)
