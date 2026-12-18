---
title: 行銷活動互動優惠方案目錄
description: 瞭解如何建立優惠方案目錄
feature: Interaction, Offers
role: Developer
level: Beginner
exl-id: 911096e2-0307-46a8-873c-ee2248b8e3e8
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/mEif2EAPpb8XtjHY-eWxEfnRS-zdx5ezYI1Td9JPbG0'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: 65702805-0026-5ca1-843a-144fa79f0883
    internal-label: Interaction
  - id: ea08db70-4682-59a2-9408-9aedd9548e07
    internal-label: Offers
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '500'
ht-degree: 1%
---
# 建立產品建議目錄

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何建立具備資格日期的優惠方案類別，並新增遞補類別，以便在沒有較高權重的優惠方案時，收件者將至少收到此類別的一個優惠方案。

>[!ENDSHADEBOX]

作為&#x200B;**優惠方案管理員**，您負責建立優惠方案目錄。

優惠方案目錄與單一預先存在的環境相關聯。 此目錄中的選件只能與此相同環境中指定的空間相關聯。

建立優惠方案之前，您必須先指定一個[環境](interaction-env.md)，其中包含一組優惠方案的所有特性（適用性、目標限制、簡報規則），並依類別排序，以及其空格清單。

## 建立產品建議類別{#creating-offer-categories}

選件會整理成類別/子類別。 類別是在&#x200B;**[!UICONTROL Design]**&#x200B;環境中建立，並在其包含的優惠方案獲得核準時自動部署在&#x200B;**[!UICONTROL Live]**&#x200B;環境中（亦即可供使用）。 **[!UICONTROL Design]**&#x200B;環境包含接收所有優惠方案的預設類別。 可以建立子類別以將階層新增至目錄優惠方案。

對於每個類別，您可以定義&#x200B;**適用日期**，這是類別中包含的優惠方案可以呈現給其目標的期間。 您也可以調整類別的權重，以排定優惠方案簡報的優先順序。

若要建立新類別，請遵循下列步驟：

1. 瀏覽至&#x200B;**[!UICONTROL Offer catalog]**&#x200B;資料夾。

   ![總管樹狀結構，已在[優惠] - [設計與環境] - [收件者]下選取優惠方案目錄資料夾](assets/offer_cat_create_001.png)

1. 按一下滑鼠右鍵並從下拉式清單中選取&#x200B;**[!UICONTROL Create a new "Offer category" folder]**。

   ![優惠方案目錄上的內容功能表，其中的[建立新的優惠方案類別資料夾]選項反白顯示](assets/offer_cat_create_002.png)

1. 重新命名類別。 您稍後可以使用&#x200B;**[!UICONTROL General]**&#x200B;索引標籤來編輯標籤。

   ![名稱為Neobank的新類別資料夾 — 優惠方案目錄樹狀結構中的個人銀行，準備重新命名](assets/offer_cat_create_003.png)

   >[!NOTE]
   >
   >重複這些步驟，視需要建立儘可能多的類別。

   此後，您可以視需要：

   * 從&#x200B;**[!UICONTROL Eligibility]**&#x200B;索引標籤指派適用日期。

     ![具有[開始日期]和[結束日期]欄位、行事曆開啟以及目標篩選器的[編輯查詢]連結的適用性標籤](assets/offer_cat_create_004.png)

   * **[!UICONTROL Edit query]**&#x200B;將篩選器套用至優惠目標。

   * 適用性規則的回顧。 若要檢視，請按一下&#x200B;**[!UICONTROL Schedule and eligibility rules of the offer]**&#x200B;連結。

## 新增遞補類別

為了確保所有收件者都會收到優惠方案主張，您可以在建議中系統地新增一或多個優惠方案類別。

這些遞補優惠方案的權重必須較低（但非空值），因此只有在沒有較高權重優惠方案符合資格時，才會將其列入考量。

此外，這些選件不得套用簡報規則，以確保建議中一律包含這些選件。 這表示，在主張期間，如果沒有更高的權重優惠可用，收件者將至少收到此類別的一個優惠。

若要在建議中包含遞補類別，請遵循下列步驟：

1. 瀏覽至優惠方案目錄。
1. 按一下「**[!UICONTROL Eligibility]**」索引標籤並選取&#x200B;**[!UICONTROL Always include this category in the recommendations]**&#x200B;選項。
1. 按一下 **[!UICONTROL Save]**。

   ![類別適用性索引標籤，「一律包含此類別」在選取的建議中](assets/offer_cat_default_001.png)
