---
product: campaign
title: 模擬範圍
description: 模擬範圍
feature: Interaction, Offers
version: Campaign v8, Campaign Classic v7
audience: interaction
content-type: reference
topic-tags: simulating-offers
exl-id: 4f6b3de2-3fdf-441d-925d-476e20e75c6f
TQID: 'https://experienceleague.adobe.com/mZ618bV3lzbXS09MXBXJxM5RizvMWl6lEgw0Bwb2bGI'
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
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '301'
ht-degree: 1%
---
# 模擬範圍{#simulation-scope}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何在[範圍]索引標籤中設定強制設定，並在[計算]索引標籤中新增報告軸，以便您可以增強模擬分析。

>[!ENDSHADEBOX]

## 範圍的定義 {#definition-of-the-scope}

開啟&#x200B;**[!UICONTROL Scope]**&#x200B;標籤以選擇您的設定。

下列專案為必要專案：

* 環境或優惠方案類別。
* 優惠方案空間。
* 聯絡日期。 在聯絡日期不符合資格的優惠方案不會納入考量。
* 目標母體。

  如果您未在目標上設定篩選器，則會考慮整個收件者表格。

* 每個目標要模擬的建議數量。

  收件者將收到這麼多建議。 例如，如果您輸入5，則每個收件者最多會收到5個優惠方案主張。

  ![包含聯絡日期、主張數和資料夾最佳旅行者目標查詢的模擬範圍標籤](assets/offer_simulation_009.png)

若要調整要納入模擬考量的優惠方案，您可以新增一或多個主題（在類別中預先指定）。

您也可以選擇對所有優惠方案執行模擬，或僅對線上優惠方案執行模擬。 某些篩選器可讓您變更您想要的選取專案。

>[!NOTE]
>
>您必須指定聯絡日期。 這可讓互動引擎排序所選環境或類別中的優惠方案。 如果未設定日期，模擬將會引發錯誤。

## 新增報告軸 {#adding-reporting-axes}

您可以透過&#x200B;**[!UICONTROL Calculations]**&#x200B;索引標籤，在目標上新增報告軸或選件本身，以加強模擬分析。

若要這麼做，請按一下&#x200B;**[!UICONTROL Add]**&#x200B;按鈕，然後選擇適當的欄位。 軸將用於計算模擬，並顯示在分析報告中。 如需詳細資訊，請參閱[模擬追蹤](simulation-tracking.md)。

![計算索引標籤，其中包含Select運算式對話方塊，選擇[結束日期]以新增優惠方案報告軸](assets/offer_simulation_011.png)
