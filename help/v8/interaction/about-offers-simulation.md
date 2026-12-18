---
product: campaign
title: 關於產品建議模擬
description: 關於產品建議模擬
feature: Interaction, Offers
version: Campaign v8, Campaign Classic v7
exl-id: facaa88e-1fa2-4189-9d8f-348aaef3e235
TQID: 'https://experienceleague.adobe.com/034-CFbQIFVm9QiSpDyRHlVsIrF46NSqKMwp-Gm3-mc'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: b6fcaf36-3bc4-4604-94f3-81b5d3f41ecf
    internal-label: Offer Management
  - id: 65702805-0026-5ca1-843a-144fa79f0883
    internal-label: Interaction
  - id: ea08db70-4682-59a2-9408-9aedd9548e07
    internal-label: Offers
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '400'
ht-degree: 2%
---
# 關於產品建議模擬{#about-offers-simulation}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何使用執行設定、範圍和報告軸建立模擬，以便測試和調整優惠方案主張，而不需要過度或過少徵求目標。

>[!ENDSHADEBOX]

**Simulation**&#x200B;模組可讓您在將您的主張傳送給收件者之前，先測試屬於類別或環境的優惠方案分佈。

模擬會考量先前套用至優惠方案的內容與適用性規則(請參閱[優惠方案目錄概觀](https://experienceleague.adobe.com/zh-hant/docs/campaign/campaign-v8/offers/interaction-offer-catalog){target="_blank"} （Campaign v8檔案）)，及其簡報規則（請參閱[管理優惠方案簡報](managing-offer-presentation.md)）。 這可讓您測試和調整優惠方案主張的各種版本，而無須實際使用優惠方案，或過度/過少向目標行銷，因為模擬不會對目標收件者造成影響。

若要瞭解如何模擬優惠方案，請閱讀以下步驟。

![播放影片](assets/how-to-video.png)您也可以觀看此[影片](https://helpx.adobe.com/campaign/classic/how-to/simulate-offer-in-acv6.html?playlist=/ccx/v1/collection/product/campaign/classic/segment/digital-marketers/explevel/intermediate/applaunch/introduction/collection.ccx.js&ref=helpx.adobe.com)。

## 建立模擬的主要步驟 {#main-steps-for-creating-a-simulation}

若要執行優惠方案模擬，請套用下列步驟：

1. 在&#x200B;**[!UICONTROL Profiles and Targets]**&#x200B;索引標籤中，按一下&#x200B;**[!UICONTROL Simulations]**&#x200B;連結，然後按一下&#x200B;**[!UICONTROL Create]**&#x200B;按鈕。

   ![使用[建立]按鈕的模擬清單，開啟包含範本、標籤和資料夾的[新增優惠方案模擬]對話方塊](assets/offer_simulation_001.png)

1. 儲存並編輯您剛建立的模擬。
1. 移至&#x200B;**[!UICONTROL Edit]**&#x200B;標籤並指定執行設定。

   如需詳細資訊，請參閱[執行設定](execution-settings.md)。

   ![模擬一般標籤，執行設定：低活動排程、SQL記錄及優先順序清單](assets/offer_simulation_003.png)

   >[!NOTE]
   >
   >只有當您使用「與Campaign互動」時，才可執行設定。

1. 指定模擬範圍。

   如需詳細資訊，請參閱領域[&#128279;](simulation-scope.md#definition-of-the-scope)的定義。

   ![模擬範圍標籤，包含環境、優惠方案空間、聯絡日期、主張和資料夾最佳旅行者目標](assets/offer_simulation_004.png)

1. 新增報告座標軸以增強&#x200B;**[!UICONTROL Offer distribution by rank]**&#x200B;報告（選擇性）。

   如需詳細資訊，請參閱[新增報告軸](simulation-scope.md#adding-reporting-axes)。

   ![目標上及選件上具有報表軸的「模擬計算」索引標籤，以及「新增」按鈕](assets/offer_simulation_005.png)

1. 按一下&#x200B;**[!UICONTROL Save]**&#x200B;以記錄模擬設定。
1. 透過儀表板開始模擬。

   ![啟動模擬按鈕反白的模擬儀表板](assets/offer_simulation_006.png)

1. 檢查模擬結果，並顯示分析報告。

   如需詳細資訊，請參閱[模擬追蹤](simulation-tracking.md)。

   ![依排名報告的優惠結果標籤與劃分，包含優惠排名表與圓餅圖](assets/offer_simulation_007.png)
