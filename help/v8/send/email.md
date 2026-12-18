---
title: 使用Adobe Campaign傳送電子郵件
description: 開始使用 Adobe Campaign 中的電子郵件。 向目標群體寄送個人化電子郵件。
feature: Email
role: User
level: Beginner
version: Campaign v8, Campaign Classic v7
exl-id: 97dcd0e0-db5b-45a4-96af-817e49f6cb64
TQID: 'https://experienceleague.adobe.com/4G6e5TId0jxkIt2p6uFpMVBNpz3WnIQSptcnvAarpDQ'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: 50d1fd2e-0fc9-5627-bbc9-02dbc9d15e08
    internal-label: Email
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '740'
ht-degree: 6%
---
# 設計和傳送電子郵件

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何使用個人化資料、追蹤的連結和映象頁面來建立電子郵件傳遞，然後測試及驗證它，以便您能夠將個人化電子郵件傳送給目標母體。

>[!ENDSHADEBOX]

使用Adobe Campaign建立電子郵件傳遞，以傳送個人化電子郵件給目標群體。 [了解更多](../send/send.md)

>[!NOTE]
>
>若要建立吸引人且個人訂做的電子郵件，請瀏覽至[網頁使用者介面](../start/campaign-ui.md#ac-web-ui)。 Adobe Campaign隨附電子郵件Designer，這是一個直覺式的拖放介面，可讓您為每封電子郵件設計和調整所有內容。


瞭解在[建立您的第一個傳遞](../start/create-message.md)中建立和設定傳遞的關鍵步驟。

## 建立電子郵件傳遞

建立與客戶其他體驗相一致的個人化和內容相關的電子郵件。

![主旨、HTML內容及追蹤URL清單顯示於下方的電子郵件傳遞編輯器](assets/new-email-content.png)


在以下範例中，您將瞭解在Adobe Campaign中設計電子郵件傳送的步驟，其中包含個人化資料、外部URL的連結和映象頁面的連結。

1. **建立傳遞**

   若要建立新傳遞，請瀏覽至&#x200B;**行銷活動**&#x200B;標籤，按一下&#x200B;**傳遞**，然後按一下現有傳遞清單上方的&#x200B;**建立**&#x200B;按鈕。

   ![在Campaigns索引標籤中的傳遞清單，其傳遞節點和建立按鈕反白顯示](assets/delivery_step_1.png)

1. **Select範本**

   Select傳送範本，然後為您的傳送命名。 此名稱將僅對Adobe Campaign主控台的使用者可見，不會由您的收件者可見，不過此標題將顯示在您的傳遞清單中。 按一下 **[!UICONTROL Continue]**。

   ![已選取電子郵件傳遞範本並輸入標籤的新傳遞對話方塊，然後繼續](assets/dce_delivery_model.png)

1. **匯入您的內容**

   按一下&#x200B;**Source**&#x200B;索引標籤，貼上您的HTML內容。

   ![開啟了Source索引標籤的電子郵件傳遞編輯器，顯示要貼上的HTML程式碼](assets/paste-content.png)

   >[!NOTE]
   >
   >為避免效能問題，電子郵件中包含的影像不能超過100 KB。

1. **個人化您的訊息**

   * 新增收件者的名字和姓氏

     若要在訊息內容中插入目標設定檔的名字和姓氏，請將游標置於您要插入的位置，然後按一下工具列中的最後一個圖示，然後按一下&#x200B;**[!UICONTROL Include]**&#x200B;並選取&#x200B;**[!UICONTROL Greetings]**。

     ![Personalization功能表，在電子郵件HTML內容中選取「包含，然後問候語」](assets/include-greetings.png)

     瀏覽到預覽索引標籤，透過選取收件者來檢查個人化。

     ![預覽索引標籤，選取收件者，並在電子郵件文字中醒目提示個人化問候語](assets/perso-check.png)

     在[開始使用個人化](personalize.md)中進一步瞭解個人化選項。

   * 插入追蹤連結

     若要透過影像或文字將傳遞收件者帶往外部地址，請選取該地址，然後按一下工具列中的&#x200B;**[!UICONTROL Add a link]**&#x200B;圖示。

     在&#x200B;**URL**&#x200B;欄位中，使用以下格式&#x200B;**https://www.myURL.com**&#x200B;輸入連結的URL，然後確認。

     ![在選取的文字上新增超文字連結對話方塊，其中已輸入URL並加上新增按鈕](assets/add-a-link.png)

   * 新增映象頁面

     若要允許收件者在網頁瀏覽器中檢視您的傳遞內容，請新增郵件之[映象頁面](mirror-page.md)的連結。

     將游標放在您要插入此連結的位置，然後按一下工具列中的最後一個圖示，然後按一下&#x200B;**[!UICONTROL Include]**&#x200B;並選取&#x200B;**[!UICONTROL link to mirror page]**。

     在[新增映象頁面的連結至映象頁面](mirror-page.md#link-to-mirror-page)中進一步瞭解管理映象頁面。

1. 您可以為電子郵件定義其他引數，例如傳送訊息副本至密件副本地址、變更訊息格式、設定特定編碼等。深入瞭解Adobe Campaign[&#128279;](email-parameters.md)中的電子郵件引數。

1. 內容準備就緒後，請按一下&#x200B;**儲存**：內容現在會顯示在&#x200B;**[!UICONTROL Campaigns > Deliveries]**&#x200B;索引標籤的傳遞清單中。

您的第一封電子郵件已準備就緒。 您現在需要定義對象、驗證傳遞並傳送。

瞭解如何在此[使用案例](https://experienceleague.adobe.com/docs/campaign/automation/workflows/use-cases/deliveries/load-delivery-content.html?lang=zh-Hant){target="_blank"}中建立工作流程以匯入電子郵件內容。

>[!MORELIKETHIS]
>
>* [建立傳遞](../start/create-message.md)
>* [建立並使用電子郵件範本](create-templates.md)
>* [Select您的電子郵件對象](../audiences/gs-audiences.md)
>* [驗證傳遞並傳送證明](preview-and-proof.md)
>* [設定並傳送傳遞](configure-and-send.md)
>* [傳遞最佳實務](https://experienceleague.adobe.com/docs/campaign/campaign-v8/send/delivery-best-practices.html?lang=zh-Hant){target="_blank"}

## 測試及驗證您的電子郵件

Campaign提供數種方式，可在將電子郵件傳送給受眾之前測試和驗證電子郵件。 瞭解如何在[預覽和測試您的電子郵件](../send/preview-and-proof.md)中預覽和測試您的電子郵件內容。

您可以：

* [傳送校樣](preview-and-proof.md)
* [新增種子地址](../audiences/test-profiles.md)
* [檢查傳遞分析記錄](delivery-analysis.md)

