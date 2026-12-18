---
product: campaign
title: 工作流程生命週期
description: 進一步瞭解工作流程的生命週期
feature: Workflows
version: Campaign v8, Campaign Classic v7
exl-id: 4356b90c-9d7c-49ef-88cd-716b2ccdb7f0
TQID: 'https://experienceleague.adobe.com/lrXuOzmsLhy3AfYLPzKfLd1-IVfB5r9xZZqoMdihYus'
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
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '314'
ht-degree: 1%
---
# 工作流程生命週期 {#workflow-life-cycle}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解「正在編輯」、「已開始」和「已完成」狀態的意義，以及如何讀取工作流程顯示，以便識別哪些活動已執行以及哪些活動正在進行中。

>[!ENDSHADEBOX]

工作流程週期有三個主要步驟。

* **正在編輯**

  這是初始設計階段：建立新工作流程時，其狀態為「正在編輯」。 伺服器尚未處理工作流程，且修改工作流程時不會有風險。

* **已啟動**

  完成初始設計階段後，即可開始工作流程。 在此階段中，執行個體是由伺服器處理，而個別工作則會執行。 仍可藉由某些預防措施來修改工作流程。

* **已完成**

  當沒有任何正在進行的任務或運運算元已明確停止執行個體時，工作流程為「已完成」。

例如，已概述&#x200B;**開始**&#x200B;和&#x200B;**傳遞**&#x200B;活動，而&#x200B;**核准**&#x200B;活動在下列工作流程中閃爍。

![工作流程中列出開始和傳送活動，且核准活動正在執行，然後傳送控制和結束](assets/new-workflow-6.png)

這表示前兩個活動已成功執行，且核准正在進行中，即已建立但尚未完成。

在&#x200B;**傳遞**&#x200B;活動之後的轉換上方所顯示的字元&#x200B;**574 -Ok**&#x200B;表示傳遞準備已鎖定目標574位收件者，且作業已順利完成。 這項資訊在執行時新增至轉變中，由處理資料的活動計算。

工作流程已啟動，正在等候屬於&#x200B;**核准**&#x200B;活動中指定之群組的運運算元做出決定。 屬於群組且擁有電子郵件地址或行動電話號碼的運運算元會收到通知。

如需如何監視工作流程的詳細資訊，請參閱[監視工作流程執行](monitor-workflow-execution.md)。
