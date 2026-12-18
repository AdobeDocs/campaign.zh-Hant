---
title: 設定追蹤的連結
description: 瞭解如何在傳遞中設定追蹤連結
feature: Monitoring
role: User, Developer
level: Beginner
exl-id: ed88e1d6-c0d5-4a85-9f3e-be670f4bcc10
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/VeDV3OsmWKOlAGNhUiDb5uDmjX0lXWa1RnA3KHm6F-w'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: e519a22f-a06a-42fc-9d09-d78a3ab2c434
    internal-label: Monitoring guidelines
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '654'
ht-degree: 5%
---
# 設定追蹤的連結 {#how-to-configure-tracked-links}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何顯示URL、設定每個連結的追蹤模式和類別，以及以分隔符號括住URL，以便您可以追蹤收件者行為並避免連結損毀。

>[!ENDSHADEBOX]

對於每次傳遞，您都可以追蹤訊息是否收到，以及郵件內容中的連結是否被啟用。 這樣，您可以在目標傳遞操作實施後，追蹤收件者的行為。

>[!NOTE]
>
>電子郵件內容中包含個人化的連結需要追蹤特定語法。 進一步瞭解如何在可個人化的電子郵件中新增連結，以及在[追蹤個人化連結](personalized-links.md)中支援追蹤。

訊息追蹤預設為啟用。 若要個人化追蹤URL的方式，請遵循下列步驟：

1. 在訊息內容下方Select傳遞助理下方的&#x200B;**[!UICONTROL Display URLs]**&#x200B;選項。

   ![傳送HTML內容，內容下方有「顯示URL」選項，但尚未選取](assets/s_ncs_user_email_del_display_urls.png)

   當您從追蹤的URL清單中選取URL時，它會在傳送內容中反白顯示 — 除了映象頁面中的連結和預設提供的取消訂閱連結以外。

   ![追蹤的URL清單，其中包含已選取的URL及其在傳遞內容中反白顯示的相符連結](assets/s_ncs_user_email_del_show_urls.png)

1. 對於訊息的每個URL，選取是否要啟動追蹤。

   >[!IMPORTANT]
   >
   >當連結的URL用作標籤時，建議停用追蹤，以避免因網路釣魚而被拒絕的風險。
   >
   >例如，如果將www.adobe.com URL插入訊息中並在其上啟動追蹤，則超文字連結的內容將被修改為https://nlt.adobe.net/r/?id=xxxxxx。 這表示收件者訊息使用者端可能會將其視為欺詐性。

1. 如有需要，請變更追蹤標籤，連按兩下標籤並輸入新標籤。

   >[!NOTE]
   >
   >追蹤的URL和標籤可以修改為簡化追蹤傳遞時資訊的閱讀。 計算點選計數時，會將兩個具有相同名稱的URL或兩個標籤新增在一起。

1. 如有需要，請變更追蹤模式，並在&#x200B;**[!UICONTROL Tracking]**&#x200B;欄中選取符合目標連結的新模式，如下所示：

   ![追蹤資料行下拉式清單，列出URL的追蹤模式，從[已啟用]到[映象]頁面](assets/s_ncs_user_select_tracking_mode.png)

   對於每個個別URL，您可以將追蹤模式設定為下列其中一個值：

   * **[!UICONTROL Enabled]**：啟用此URL上的追蹤。
   * **[!UICONTROL Not tracked]**：停用此URL上的追蹤。
   * **[!UICONTROL Always enabled]**：一律啟用此URL的追蹤。 此資訊會儲存起來，以便下次當該URL再次出現在將來的訊息內容中時，其追蹤會自動啟動。
   * **[!UICONTROL Never tracked]**：從未啟用此URL的追蹤。 此資訊會儲存起來，以便下次當該URL再次出現在將來的訊息中時，其追蹤會自動停用。
   * **[!UICONTROL Opt-out]**：將此URL視為選擇退出或取消訂閱URL。
   * **[!UICONTROL Mirror page]**：將此URL視為映象頁面URL。

1. 此外，您可以在&#x200B;**[!UICONTROL Category]**&#x200B;欄的下拉式清單中，為每個追蹤的URL選取類別。 這些類別可顯示在報表中，例如在&#x200B;**[!UICONTROL URLs and click streams]**&#x200B;報表中（請參閱[URL和點按資料流](../reporting/delivery-reports.md#urls-and-click-streams)）。 類別是在特定列舉中定義： **[!UICONTROL urlCategory]**。 進一步瞭解如何在[管理分項清單](../config/enumerations.md)中使用分項清單。

## URL分隔字元的最佳作法 {#url-delimiters}

強烈建議您在套用追蹤公式之前，先將URL以分隔符號括在&#x200B;**[!UICONTROL Text content]**&#x200B;標籤中。 Adobe Campaign會使用您在此索引標籤中輸入的URL分隔符號來識別字元字串內的URL。 您可以使用下列分隔符號組：

* 括弧( )
* 括弧[ ]
* 大括弧{ }

在此範例中，URL https://www.adobe.com/tw後面接著分號。 收件者電子郵件使用者端可能會將分號解譯為URL的一部分。 因此，連結可能會中斷。 若要避免此問題，您可以使用下列其中一種方式將URL以分隔符號括住：

* (https://www.adobe.com/tw)；
* [https://www.adobe.com/tw]；
* {https://www.adobe.com/tw}；
