---
product: campaign
title: 一致性規則
description: 一致性規則
feature: Typology Rules
version: Campaign v8, Campaign Classic v7
exl-id: dcb4ffcf-71e5-48a2-b0f7-42915a599652
TQID: 'https://experienceleague.adobe.com/KaybpQFNgtTiMgQOWX0-bNqPEMeWGWR8vb6qjZzr63k'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: c858a28b-ea19-49b0-8d48-828717fad89c
    internal-label: Prepare and test messages
subfeature_v2:
  - id: e5fb657f-3c0a-4fcc-9980-3589a23ab4de
    internal-label: Typology rules
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '988'
ht-degree: 2%
---
# 一致性規則{#consistency-rules}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何建立容量型別規則、定義最大負載，以及排除多餘的訊息，以避免訊息傳遞所關注的平台超載。

>[!ENDSHADEBOX]

Adobe Campaign藉由行銷活動型別中所包含的一組規則，確保通訊的一致性。 其目的是控制傳送給收件者的傳送內容，例如傳送量、性質、相關性等。

例如，**容量**&#x200B;規則可避免訊息傳遞所關注的平台超載。 例如，包含下載連結的特殊優惠方案不得一次傳送給太多人，以免伺服器耗盡；電話促銷活動不得超出客服中心的處理能力等。

## 控制容量 {#control-capacity}

在傳遞訊息之前，您必須確定貴組織具備處理傳遞的容量（實體基礎結構）、傳遞可能產生的回應（傳入訊息），以及要聯絡訂閱者的通話次數（呼叫中心處理容量），舉例來說。

若要這麼做，請建立&#x200B;**[!UICONTROL Capacity]**&#x200B;型別規則。

在以下範例中，我們會針對透過電話進行的忠誠度行銷活動建立型別規則。 我們限制每天的訊息數量為20條，即客服中心的每日處理能力。 將規則套用至兩個傳遞後，我們就能透過記錄檔監控耗用量。

若要設計新的容量規則，請遵循下列步驟：

1. 在&#x200B;**[!UICONTROL Administration > Campaign management > Typology management > Typology rules]**&#x200B;資料夾下，按一下&#x200B;**[!UICONTROL New]**。
1. Select a **[!UICONTROL Capacity]**&#x200B;規則型別。

   ![在「規則型別」下拉式清單中選取「容量」選項的「型別規則」建立畫面。](assets/campaign_opt_create_capacity_01.png)

1. 在&#x200B;**[!UICONTROL Capacity]**&#x200B;索引標籤中，建立可用性行：在我們的範例中，這些是可進行呼叫的時間期間。 Select提供24小時的週期，並在初始數量中輸入150，這表示客服中心每天可以處理150個電話。

   ![具有[編輯可用性行]對話方塊的[容量]索引標籤，用於輸入開始、結束和初始數量。](assets/campaign_opt_create_capacity_02.png)

   >[!NOTE]
   >
   >可用性行僅供參考。 如果達到容量限制時您需要排除郵件，請參閱[達到容量限制時排除郵件](#exclude-messages-when-capacity-limit-reached)。

1. 將此規則與型別建立關聯，然後將型別參照至您的傳遞，以套用此容量規則。 如需詳細資訊，請參閱[將型別套用至傳遞](apply-rules.md#apply-a-typology-to-a-delivery)。
1. 您可以從規則&#x200B;**[!UICONTROL Consumptions]**&#x200B;和&#x200B;**[!UICONTROL Capacity]**&#x200B;標籤監視耗用量。

   在傳遞中使用規則時，**[!UICONTROL Consumed]**&#x200B;和&#x200B;**[!UICONTROL Remaining]**&#x200B;欄會提供負載的相關資訊，如下所示：

   ![顯示可用性明細行的產能標籤，其中初始數量為150、已沖銷數量為200且剩餘數量為–50。](assets/campaign_opt_create_capacity_03.png)

   如需詳細資訊，請參閱[本章節](#monitor-consumption)。

## 定義最大負載 {#define-the-maximum-load}

若要定義最大負載，您必須定義可用性明細行。 若要這麼做，有兩個可用選項：您可以手動[建立一或多個可用性行](#add-availability-lines-one-by-one)或建立可用性範圍。 這些時段的頻率可以自動化。 [了解更多資訊](#add-a-set-of-availability-lines)。

### 逐一新增可用性行 {#add-availability-lines-one-by-one}

若要建立可用性行，請按一下&#x200B;**[!UICONTROL Add]**&#x200B;按鈕並選取&#x200B;**[!UICONTROL Add an availability line]**。 輸入可用性期間與可用載入。

![從[新增]按鈕開啟[編輯可用性明細行]對話方塊，包含開始、結束和初始數量欄位。](assets/campaign_opt_create_capacity_02.png)

視需要新增多行，以符合您的處理容量。

### 新增一組可用性行 {#add-a-set-of-availability-lines}

若要定義指定時間的使用期間，請按一下&#x200B;**[!UICONTROL Add]**&#x200B;按鈕並選取&#x200B;**[!UICONTROL Add a set of availability lines]**&#x200B;選項。 指示每個時段的持續時間以及要建立的期間數。

若要自動化建立頁面的頻率，請按一下&#x200B;**[!UICONTROL Change]**&#x200B;按鈕並定義時段排程。

![編輯可用性行對話方塊，其中新增一組選取的可用性行以及排程的[變更]按鈕。](assets/campaign_opt_create_capacity_07.png)

例如，我們定義一個排程，以在上午9點至下午5點之間，以每小時10次呼叫的速率為所有工作日建立可用性期間。 若要這麼做，請套用下列步驟：

1. Select的週期性型別以及有效期間內的天數和小時：

   ![排程編輯精靈有效期間頁面，其中包含從行事曆選取的有效開始和結束日期。](assets/campaign_opt_create_capacity_08.png)

1. 指示有效日期：

   ![排程編輯精靈有效期間頁面，結束有效日期是從行事曆中挑選的。](assets/campaign_opt_create_capacity_09.png)

1. 核准排程前，請先檢查該排程：

   ![排程編輯精靈：摘要頁面，其中包含排程說明和完成前的啟動時間清單。](assets/campaign_opt_create_capacity_10.png)

**[!UICONTROL Forecasting]**&#x200B;工作流程會自動建立所有相符行。

![客服中心規則的容量標籤，其中列出排程自動建立的可用性明細行。](assets/campaign_opt_create_capacity_12.png)

>[!NOTE]
>
>我們建議您透過檔案匯入來建立可用性行。 此標籤可讓您檢視及檢查沖銷明細行。

## 達到容量限制時排除訊息 {#exclude-messages-when-capacity-limit-reached}

可用性明細行僅供參考。 若要排除超出的訊息，請核取&#x200B;**[!UICONTROL Exclude from the target messages in excess of capacity]**&#x200B;選項。 這可防止超出容量。 對於與先前範例相同的母體，沖銷與剩餘產能不可超過初始數量：

![容量索引標籤，從超過所選容量的目標訊息中排除：已使用100，剩餘50。](assets/campaign_opt_create_capacity_04.png)

可處理的最大訊息數會在定義的可用性範圍內平均劃分。 這尤其適用於客服中心，因為其每天的通話次數上限是有限的。 若是電子郵件傳遞，**[!UICONTROL Do not limit instantaneous delivery capacity]**&#x200B;選項可讓您忽略此可用性範圍，並同時傳送電子郵件。

![已選取[不要限制即時傳遞容量]的[容量]索引標籤，顯示150個已使用，剩餘0個。](assets/campaign_opt_create_capacity_05.png)

>[!NOTE]
>
>萬一超載，系統會根據傳送屬性中定義的公式來選取已儲存的訊息。

![具有容量設定的傳遞屬性「型別」索引標籤：客服中心管道容量和重要性公式。](assets/campaign_opt_create_capacity_06.png)

## 監視耗用量 {#monitoring-consumption}

依預設，容量規則僅供指示之用。 Select **[!UICONTROL Exclude messages in excess of capacity from the target]**&#x200B;選項，以防止超過定義的負載。 在此情況下，過多訊息將會使用此型別規則從傳送中自動排除。

若要監視使用，請檢視型別規則中&#x200B;**[!UICONTROL Capacity]**&#x200B;索引標籤的&#x200B;**[!UICONTROL Consumed]**&#x200B;欄中顯示的值。

![已選取排除選項的容量索引標籤，顯示150個初始數量中的100個已消耗及50個剩餘。](assets/campaign_opt_create_capacity_04.png)

若要檢視耗用明細行，請按一下規則中的&#x200B;**[!UICONTROL Consumptions]**&#x200B;標籤。
