---
product: campaign
title: 聯合
description: 進一步瞭解聯合工作流程活動
feature: Workflows, Targeting Activity
version: Campaign v8, Campaign Classic v7
exl-id: 4109e198-bf9d-4dd2-92a1-16bbadbe30e8
TQID: 'https://experienceleague.adobe.com/-P-pc2ps970pfhgXZfv8atoVKGB-vS0B8vBdrR0DLZQ'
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
  - id: ff84ab2f-a7c2-4ced-a3c8-5113f4348d99
    internal-label: Targeting Activity
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '374'
ht-degree: 1%
---
# 聯合{#union}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何將數個查詢的結果與Union活動結合、選擇Keys only調解方法，並限制最終母體的大小，以便您可以將結果群組在單一目標中。

>[!ENDSHADEBOX]

**[!UICONTROL Union]**&#x200B;會將數個入站活動的結果群組在單一目標中。 建立目標時會收到所有結果：因此，必須完成所有先前的活動才能執行聯合。

![具有調解選項的聯集活動，限制產生的母體大小核取方塊和結果標籤](assets/s_user_segmentation_union.png)

>[!NOTE]
>
>有關設定和使用&#x200B;**[!UICONTROL Union]**&#x200B;活動的詳細資訊，請參閱[合併數個目標（聯合）](targeting-workflows.md#combine-several-targets--union-)。

## 聯合範例 {#union-example}

在下列範例中，兩個查詢的結果已合併，以更新清單。 這兩個查詢會鎖定收件者。 因此，結果會以相同的表格為基礎。

1. 在兩個查詢之後且在清單的更新型別活動之前直接插入&#x200B;**[!UICONTROL Union]** -type活動，然後開啟它。
1. 您可以輸入標籤。
1. Select **[!UICONTROL Keys only]**&#x200B;調解方法，因為在此範例中，由查詢產生的母體包含一致的資料。
1. 如果您已為查詢新增其他資料，您可以決定只保留共用的資料。
1. 如果要限制最終母體的大小，請核取&#x200B;**[!UICONTROL Limit size of generated population]**&#x200B;選項。

   輸入最大收件者人數，並選取母體優先的查詢，以指定此最終數字。

1. 核准&#x200B;**[!UICONTROL Union]**&#x200B;活動，然後設定[清單更新](list-update.md)活動。
1. 啟動工作流程。 會顯示結果數量，並建立或更新清單更新活動中定義的清單。 此清單包含兩個查詢的收件者集，或如適用，包含上一步驟中定義的號碼。

   ![工作流程，其中兩個查詢饋送一個聯集活動，會將5個結果輸出到清單更新活動](assets/union_example.png)

## 輸入引數 {#input-parameters}

* tableName
* 結構描述

每個傳入事件都必須指定由這些引數定義的目標。

## 輸出引數 {#output-parameters}

* tableName
* 結構描述
* recCount

這組三個值會識別聯合產生的目標。 **[!UICONTROL tableName]**&#x200B;是記錄目標識別碼的資料表名稱，**[!UICONTROL schema]**&#x200B;是母體的結構描述（通常是nms:recipient），而&#x200B;**[!UICONTROL recCount]**&#x200B;是資料表中的元素數目。
