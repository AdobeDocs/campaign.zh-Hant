---
product: campaign
title: 持續傳遞
description: 持續傳遞
feature: Workflows, Channels Activity
role: User
version: Campaign v8, Campaign Classic v7
exl-id: e3ad6d92-8d53-4098-90fd-cfed29f2e56e
TQID: 'https://experienceleague.adobe.com/1w3RSzcB8TDy7JLPqzH8COVIS1Uhz1l4-I5kr1o9Z-U'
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
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '423'
ht-degree: 7%
---
# 持續傳遞{#continuous-delivery}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何使用持續傳遞動作、處理錯誤及設定，將新的收件者新增至現有的傳遞，以避免每次都建立新的傳遞。

>[!ENDSHADEBOX]

**持續傳遞**&#x200B;型別動作可讓您將新收件者新增至現有傳遞。 此傳送型別可避免您每次都必須建立新傳送：此模式通常更有效率，尤其是當需要時會傳送少量警報或通知。

![視訊播放圖示](assets/do-not-localize/how-to-video.png) [在視訊中探索此功能](#continuous-delivery-video)

在傳遞範本層級，您可以指定指令碼以計算相關傳遞的標籤（和行銷活動資料夾）。 如果指令碼計算尚未存在的傳遞，則會即時建立傳遞。

![包含[範本]欄位和[收件者]選項的持續傳遞活動，加上[處理錯誤]核取方塊](assets/edit_diffusion_fil.png)

**[!UICONTROL Process errors]**&#x200B;選項會顯示特定轉變，如果產生錯誤，將會啟用該轉變。 在此情況下，工作流程不會進入錯誤模式並繼續執行。

考慮的錯誤是檔案系統錯誤（無法移動檔案、無法存取目錄等）。

此選項不會處理與活動設定相關的錯誤，即無效值。

## 輸入引數 {#input-parameters}

* tableName
* 結構描述

每個傳入事件都必須指定由這些引數定義的目標。

只有在選取&#x200B;**[!UICONTROL Specified by the inbound event]**&#x200B;選項時。

## 輸出引數 {#output-parameters}

* tableName
* 結構描述
* recCount

這組三個值會識別即時傳送中產生的目標。 **[!UICONTROL tableName]**&#x200B;是記憶目標識別碼的資料表名稱，**[!UICONTROL schema]**&#x200B;是母體的結構描述（通常是nms:recipient），而&#x200B;**[!UICONTROL recCount]**&#x200B;是資料表中的元素數目。

與補充關聯的轉變有相同的引數。

## 如何設定連續傳送

本節說明如何設定持續傳遞。

**持續傳遞**&#x200B;可讓您將新收件者新增至現有傳遞，並避免每次新增收件者時都必須建立新傳遞。 您可以直接在行銷活動工作流程中更新創意素材，其將會更新傳遞範本「資源」資料夾中的範本。

持續傳遞會建立「單一」傳遞和傳遞記錄(broadLog)以及追蹤記錄，每次執行傳遞時都會參照新增。

![持續傳遞](assets/delivery_continuous.jpg)

## 教學課程影片 {#continuous-delivery-video}

此影片說明如何使用增量查詢來設定持續傳送。

>[!VIDEO](https://video.tv.adobe.com/v/25039?quality=12)

[此處](https://experienceleague.adobe.com/docs/campaign-learn/tutorials/getting-started/introduction-to-adobe-campaign.html?lang=zh-Hant){target="_blank"}提供其他Campaign操作說明影片。
