---
product: campaign
title: 跨頻道傳遞
description: 進一步瞭解跨頻道傳遞
feature: Workflows, Channels Activity
role: User
version: Campaign v8, Campaign Classic v7
exl-id: fedcffcd-cf9b-4c3d-bd25-cb87dda30192
TQID: 'https://experienceleague.adobe.com/hD15kwTxO1uHeIQjrozZmONmVWI5ZrMn40ORMwrGbf8'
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
  - id: bce277d1-7efa-48d8-9a1b-b588bb45ba1c
    internal-label: Channels Activity
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '378'
ht-degree: 2%
---
# 跨頻道傳遞{#cross-channel-deliveries}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何建立行銷活動工作流程，以查詢活動鎖定收件者、將收件者分割為分割活動，並選取傳送，同時加入等待活動，讓收件者不會一次收到太多傳送。

>[!ENDSHADEBOX]

跨頻道傳遞可在[行銷活動工作流程](campaign-workflows.md)活動的&#x200B;**[!UICONTROL Deliveries]**&#x200B;索引標籤中使用。

Select範本，您要據以傳送並定義其內容。

您可以使用不同的目標定位活動，在工作流程上游指定傳送的目標。

在以下範例中，瞭解如何建立工作流程，以傳送推播通知訂閱者的電子郵件或簡訊，然後在一週後傳送推播通知。 操作步驟：

1. 建立行銷活動。
1. 在行銷活動的&#x200B;**[!UICONTROL Targeting and workflows]**&#x200B;索引標籤中，新增&#x200B;**[!UICONTROL Query]**&#x200B;活動。
1. 設定查詢：選取訂閱推播通知的收件者作為目標維度。

   >[!NOTE]
   >
   >對於推播通知，請使用&#x200B;**訂閱者應用程式**&#x200B;目標維度。

   ![以訂閱者應用程式結構描述選取為篩選檔案的查詢活動。](assets/cross_channel_delivery_1.png)

1. 將篩選條件新增至查詢。 在此情況下，我們將選取擁有行動電話號碼或電子郵件地址的收件者。

   ![使用行動裝置的查詢篩選器不是空的，且電子郵件的Or條件不是空的。](assets/cross_channel_delivery_2.png)

1. 將&#x200B;**[!UICONTROL Split]**&#x200B;活動新增至您的工作流程，以劃分擁有行動電話號碼的收件者和擁有電子郵件地址的收件者。
1. 在&#x200B;**[!UICONTROL Delivery]**&#x200B;索引標籤中，選取每個目標的傳遞。

   按兩下工作流程中的傳送活動，以傳統傳送精靈的相同方式建立您的傳送。

   ![具有查詢和分割的行銷活動工作流程，導致行動傳遞和電子郵件傳遞。](assets/cross_channel_delivery_3.png)

1. 新增並設定&#x200B;**[!UICONTROL Wait]**&#x200B;活動，讓收件者無法一次收到太多傳遞。
1. 新增&#x200B;**[!UICONTROL Split]**&#x200B;活動以劃分iOS或Android行動應用程式的訂閱者。

   Select是適用於各種作業系統的服務。

   ![查詢對話方塊，其中訂閱者應用程式為目標維度，而訂閱者則是選取的Android行動應用程式。](assets/cross_channel_delivery_4.png)

1. Select ，並為每個作業系統設定行動應用程式傳送。

   ![工作流程包含加入等待活動的電子郵件和簡訊傳遞，然後分割為推播iOS和推播Android傳遞。](assets/cross_channel_delivery_5.png)
