---
title: Campaign互動優惠方案
description: 瞭解如何建立優惠方案
feature: Interaction, Offers
role: User, Admin
level: Beginner
exl-id: 4dc2008d-681c-4a79-8fc8-c270c9224ab9
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/RcdMeKFZIeitseKyZb72sz6O1y7lhtwajxwAr5V9vLo'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: 65702805-0026-5ca1-843a-144fa79f0883
    internal-label: Interaction
  - id: ea08db70-4682-59a2-9408-9aedd9548e07
    internal-label: Offers
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1151'
ht-degree: 2%
---
# 建立產品建議

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何建立優惠方案、設定其適用期間和篩選器、指派權重，讓引擎能夠決定多個優惠方案、定義其內容並預覽。

>[!ENDSHADEBOX]

若要建立選件，請遵循下列步驟：

1. 瀏覽至&#x200B;**[!UICONTROL Campaigns]**&#x200B;標籤，然後按一下&#x200B;**[!UICONTROL Offers]**&#x200B;連結。

1. 按一下 **[!UICONTROL Create]** 按鈕。

1. 變更標籤，並選取優惠應屬於的類別。

1. 按一下&#x200B;**[!UICONTROL Save]**&#x200B;以建立選件。

   此選件可在平台中使用，且可設定其內容。

## 資格設定

您現在可以使用&#x200B;**[!UICONTROL Eligibility]**&#x200B;標籤來定義：

* 優惠方案的資格期間。 [了解更多](#eligibility-period)
* 優惠目標母體上的篩選器。 [了解更多](#filters-on-the-target)
* 優惠方案權重。 [了解更多](#offer-weight)

### 優惠方案適用期間{#eligibility-period}

在優惠方案的&#x200B;**[!UICONTROL Eligibility]**&#x200B;索引標籤中，定義優惠方案的適用期間。 使用下拉式清單選取行事曆中的開始和結束日期。

![適用性索引標籤，包含優惠方案適用性期間的開始和結束日期下拉式行事曆。](assets/offer_eligibility_create_002.png)

在此期間之外，將不會選取選件。 如果您也設定了優惠方案類別的適用日期，則適用最嚴格的期間。

### 在目標上新增篩選器 {#filters-on-the-target}

在優惠方案的&#x200B;**[!UICONTROL Eligibility]**&#x200B;標籤中，將篩選器套用至優惠方案目標。

若要這麼做，請按一下&#x200B;**[!UICONTROL Edit query]**&#x200B;連結，並選取您要套用的篩選器。

![Select目標定位篩選條件精靈，從[適用性]索引標籤中的[編輯查詢]連結開啟。](assets/offer_eligibility_create_003.png)

如果已經建立預先定義的篩選器，您可以從使用者篩選器清單中選取它們。 [了解更多](interaction-predefined-filters.md)

![目標精靈中的使用者篩選器清單，已套用選取的篩選器並預覽相符的收件者。](assets/offer_eligibility_create_004.png)

### 設定優惠方案權重 {#offer-weight}

若要讓引擎能夠決定目標符合資格的多個優惠方案，您必須為優惠方案指派一或多個權重。 如有需要，您也可以將篩選器套用至目標，或限制將套用權重的優惠方案空間。 較輕的優惠方案會偏好較重的優惠方案。

您可以為相同優惠方案設定多個權重，例如區分子週期、特定目標或甚至優惠方案空間。

例如，選件對於18至25歲的聯絡人可具有A的權重，對於超過該範圍的聯絡人則可具有B的權重。 如果優惠方案在整個夏天都符合資格，則在7月也可以有A的權重，在8月也可以有B的權重。

>[!NOTE]
>
>指派的權重可以根據優惠方案所屬類別的引數暫時修改。 [了解更多](interaction-offer-catalog.md#creating-offer-categories)

若要在選件中建立權數，請套用下列步驟：

1. 在選件的&#x200B;**[!UICONTROL Eligibility]**&#x200B;標籤中，按一下&#x200B;**[!UICONTROL Add]**。

   ![資格索引標籤，其中的「新增」按鈕會開啟「權重」對話方塊以建立優惠方案權重。](assets/offer_weight_create_001.png)

1. 變更標籤並指派權數。 預設值為1。

   ![具有Label欄位的Weight對話方塊，以及Arbitration區段中的Weight值。](assets/offer_weight_create_006.png)

   >[!CAUTION]
   >
   >如果未輸入權重(0)，則不會將目標視為符合優惠方案的資格。

1. 如果您想要將加權套用至指定期間，請定義適用日期。

   ![在[適用日期]區段中設定開始日期和結束日期的[加權]對話方塊。](assets/offer_weight_create_002.png)

1. 如有必要，請將權重限製為特定優惠方案空間。

   ![具有「優惠空間」下拉式清單的「寬度」對話方塊，其中列出限制寬度的空間。](assets/offer_weight_create_003.png)

1. 將篩選器套用至目標。

   ![加權對話方塊，在目標上反白顯示「篩選器」中的「編輯查詢」連結。](assets/offer_weight_create_004.png)

1. 按一下&#x200B;**[!UICONTROL OK]**&#x200B;以儲存重量。

   ![資格標籤權重表列出新的進階權重及其日期和篩選器。](assets/offer_weight_create_005.png)

   >[!NOTE]
   >
   >如果目標符合所選優惠方案的多重權重，則引擎會保留最佳（最高）權重。 呼叫優惠方案引擎時，每個聯絡人最多會選取一次優惠方案。

### 優惠方案適用性規則的摘要 {#a-summary-of-offer-eligibility-rules}

完成設定後，優惠方案控制面板上將提供適用性規則的摘要。

若要檢視，請按一下&#x200B;**[!UICONTROL Schedule and eligibility rules]**&#x200B;連結。

![含有醒目提示之排程和適用性規則連結的優惠儀表板。](assets/offer_eligibility_create_005.png)

## 建立選件內容 {#creating-the-offer-content}

使用&#x200B;**[!UICONTROL Content]**&#x200B;標籤來定義優惠內容。

![具有標題、目的地URL、影像URL欄位和HTML內容編輯器的選件內容索引標籤。](assets/offer_content_create_001.png)

1. 定義選件內容的各種引數。

   * **[!UICONTROL Title]**：指定您要顯示在優惠方案中的標題。 警告：這並非指的是&#x200B;**[!UICONTROL General]**&#x200B;索引標籤中定義的選件標籤。
   * **[!UICONTROL Destination URL]**：指定您選件的URL。 開頭必須是&quot;http://&quot;或&quot;https://&quot;。
   * **[!UICONTROL Image URL]**：指定您選件影像的URL或存取路徑。
   * **[!UICONTROL HTML content]** / **[!UICONTROL Text content]**：在您要的索引標籤中輸入優惠方案內文。 若要產生追蹤，**[!UICONTROL HTML content]**&#x200B;必須由可以包含在`<div>`型別元素中的HTML元素組成。 例如，HTML頁面中`<table>`元素的結果將如下所示：

   ```xml
      <div> 
       <table>
        <tr>
         <th>Month</th>
         <th>Savings</th>   
        </tr>   
        <tr>    
         <td>January</td>
         <td>$100</td>   
        </tr> 
       </table> 
      </div>
   ```

   瞭解如何在接受主張時，在[優惠方案狀態中定義接受URL](interaction-offer-spaces.md#configuring-the-status-when-the-proposition-is-accepted)。

   ![內容標籤填入標題、目的地URL和影像URL，加上內容定義連結。](assets/offer_content_create_002.png)

   若要尋找優惠方案空間設定期間所定義的必要欄位，請按一下&#x200B;**[!UICONTROL Content definitions]**&#x200B;連結以顯示清單。 [了解更多](interaction-offer-spaces.md)

   ![內容定義對話方塊清單，針對每個優惠方案空間，列出必要的內容欄位。](assets/offer_content_create_003.png)

   在此範例中，選件必須包含標題、影像、HTML內容和目的地URL。

## 預覽優惠方案 {#previewing-the-offer}

設定優惠方案內容後，您可以預覽其對收件者顯示的優惠方案。

操作步驟：

1. 按一下「**[!UICONTROL Preview]**」標籤。

   ![優惠方案的預覽索引標籤，列出要為每個優惠方案空間預覽的宣告。](assets/offer_preview_create_001.png)

1. Select代表您要檢視的優惠。

   ![預覽索引標籤，並展開Email /clients表示以顯示演算後的選件內容。](assets/offer_preview_create_002.png)

1. 如果您已個人化優惠內容，請選取優惠目標以檢視個人化。

<!--
## Create a hypothesis on an offer {#creating-a-hypothesis-on-an-offer}

You can create hypotheses on your offer propositions. This lets you determine the impact of your offers on purchases carried out for the product concerned.

>[!NOTE]
>
>These hypotheses are carried out via Response Manager. Please check your license agreement.

Hypotheses carried out on an offer proposition are referenced in their **[!UICONTROL Measure]** tab.

Creating hypotheses is detailed in [this page](../../automation/response/about-response-manager.md).
-->

## 核准並啟用產品建議{#approve-offers}

您現在可以核准並啟用優惠方案，使其可在&#x200B;**即時**&#x200B;環境中使用。

如需詳細資訊，請參閱[核准優惠方案內容](approving-and-activating-an-offer.md#approving-offer-content)。

## 管理產品建議簡報{#offer-presentation}

Campaign可讓您使用簡報規則控制優惠方案主張的流程。 這些是行銷活動互動專屬的規則，是&#x200B;**型別規則**。 它們可讓您根據已傳送給收件者的建議歷史記錄排除優惠。 環境會參照這些引數。

如需詳細資訊，請參閱[管理優惠方案簡報](managing-offer-presentation.md)。

## 優惠方案模擬

**Simulation**&#x200B;模組可讓您在將您的主張傳送給收件者之前，先測試屬於類別或環境的優惠方案分佈。

模擬會考量先前套用至優惠及其簡報規則的前後關聯和適用性規則。 這可讓您測試和調整優惠方案主張的各種版本，而無須實際使用優惠方案，或過度/過少向目標行銷，因為模擬不會對目標收件者造成影響。

如需優惠方案模擬的詳細資訊，請參閱[關於優惠方案模擬](about-offers-simulation.md)。
