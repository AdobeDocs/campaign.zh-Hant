---
audience: end-user
title: 設計 Android 豐富的推播傳遞
description: 瞭解如何使用Adobe Campaign Web設計豐富推送通知傳送
feature: Push
role: User
level: Beginner
version: Campaign v8, Campaign Classic v7
exl-id: 42e3623b-b401-4fcc-80a7-ea38347fddc6
TQID: 'https://experienceleague.adobe.com/yZINVQNRrdNsPn3LZAoHK2STIsDDOMFH1AWKQ1eRKUw'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
subfeature_v2:
  - id: a4657621-810c-498b-8a27-7ced9c176dda
    internal-label: Push notifications
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '2521'
ht-degree: 3%
---
# 設計 Android 豐富的推播傳遞 {#rich-push}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何使用範本（如「轉盤」、「輸入方塊」和「計時器」）定義Android豐富推送內容，以及設定「通知」選項和HTTPv1其他選項，以便您進一步個人化推送通知。

>[!ENDSHADEBOX]

>[!IMPORTANT]
>
>在設計豐富推送通知之前，您必須先設定V2聯結器。 如需詳細程式，請參閱[此頁面](https://experienceleague.adobe.com/zh-hant/docs/campaign-classic/using/sending-messages/sending-push-notifications/configure-the-mobile-app/configuring-the-mobile-application-android#configuring-external-account-android)。

使用Firebase Cloud Messaging時，您可以選擇兩種型別的訊息：

* **[!UICONTROL Data message]**&#x200B;由使用者端應用程式處理。 這些訊息會直接傳送至行動應用程式，在裝置上產生和顯示Android通知。 資料訊息僅包含您的自訂應用程式變數。

* **[!UICONTROL Notification message]**，由FCM SDK自動處理。 FCM會自動代表使用者端應用程式在使用者裝置上顯示訊息。 通知訊息包含預先定義的一組引數和選項，但仍可使用自訂應用程式變數進一步個人化。

如果您的介面已停用卷軸，請存取&#x200B;**[!UICONTROL Administration]** `>` **[!UICONTROL Platform]** `>` **[!UICONTROL Options]**，並將&#x200B;**[!UICONTROL XtkUseScrollBar]**&#x200B;選項設為1。

## 定義Android通知的內容 {#push-message}

建立推播傳送後，您可以使用下列其中一個範本來定義其內容：

* **預設**&#x200B;可讓您傳送包含簡單圖示和隨附影像的通知。

* **基本**&#x200B;可以在您的通知中包含文字、影像和按鈕。

* **輪播**&#x200B;可讓您傳送包含文字和多個影像的通知，讓使用者可以滑動瀏覽。

* **圖示按鈕**&#x200B;可讓您傳送包含圖示和對應影像的通知。

* **輸入方塊**&#x200B;會直接透過通知收集使用者輸入和回饋。

* **產品目錄**&#x200B;會顯示各種產品影像。

* **產品評等**&#x200B;可讓使用者提供意見反應並評等產品。

* **計時器**&#x200B;在通知中包含即時倒數計時器。

* **零擋板**&#x200B;會使用整個背景表面來顯示影像，文字會無縫重疊。

瀏覽以下標籤，進一步瞭解如何個人化這些範本。

>[!BEGINTABS]

>[!TAB 預設]

1. 從&#x200B;**[!UICONTROL Notification type]**&#x200B;下拉式清單中選取&#x200B;**[!UICONTROL Default]**。

   在Android內容索引標籤中選取預設的![通知型別清單](assets/rich_push_default.png)

1. 若要撰寫訊息，請在&#x200B;**[!UICONTROL Title]**&#x200B;和&#x200B;**[!UICONTROL Message]**&#x200B;欄位中輸入文字。

   ![標題和訊息欄位已填入促銷代碼優惠方案的預設通知](assets/rich_push_default_2.png)

1. 使用動態個人化欄位來定義內容、個人化資料並新增動態內容。 [了解更多](../send/personalize.md)

1. 若要進一步個人化您的推播通知，請設定推播通知的&#x200B;**[!UICONTROL Notification options]**&#x200B;和&#x200B;**[!UICONTROL HTTPv1 additional options]**。 [了解更多](#push-advanced)

   已針對預設通知填入![通知選項和HTTPv1額外選項](assets/rich_push_default_3.png)

定義訊息內容後，您可以使用測試訂閱者來預覽及測試訊息。

>[!TAB 基本]

1. 從&#x200B;**[!UICONTROL Notification Type]**&#x200B;下拉式清單中選取&#x200B;**[!UICONTROL Basic]**。

   ![在Android內容索引標籤中選取了「基本」的通知型別清單](assets/rich_push_basic.png)

1. 若要撰寫訊息，請在&#x200B;**[!UICONTROL Title]**、**[!UICONTROL Message]**&#x200B;和&#x200B;**[!UICONTROL Expanded message]**&#x200B;欄位中輸入文字。

   展開通知時顯示&#x200B;**[!UICONTROL Expanded message]**&#x200B;時，**[!UICONTROL Message]**&#x200B;文字會顯示在收合的檢視中。

   ![標題、訊息和展開訊息欄位已填入的基本通知](assets/rich_push_basic_2.png)

1. 使用動態個人化欄位來定義內容、個人化資料並新增動態內容。 [了解更多](../send/personalize.md)

1. 在&#x200B;**[!UICONTROL Color options]**&#x200B;功能表下，輸入您&#x200B;**[!UICONTROL Title]**、**[!UICONTROL Message]**&#x200B;和&#x200B;**[!UICONTROL Background]**&#x200B;的十六進位色彩代碼。

1. 視需要新增&#x200B;**[!UICONTROL Remind later button]**。 在對應欄位中輸入您的&#x200B;**[!UICONTROL Reminder Text]**&#x200B;和&#x200B;**日期**。

   **[!UICONTROL Reminder Date]**&#x200B;欄位需要代表紀元的值（以秒為單位）。

1. 按一下&#x200B;**[!UICONTROL Add button]**&#x200B;並填寫下列欄位：

   * **[!UICONTROL Label]**：按鈕上顯示的文字。
   * **[!UICONTROL Link URI]**：指定按一下按鈕時要執行的URI。

   您可以選擇在推播通知中包含最多三個按鈕。 如果您選擇&#x200B;**[!UICONTROL Remind later button]**，則最多只能包含兩個按鈕。

1. Select按鈕連結URL的&#x200B;**[!UICONTROL Link type]**：

   * **[!UICONTROL Web URL]**：網頁URL會將使用者導向至線上內容。 按一下後，它們會提示裝置的預設網頁瀏覽器開啟並導覽至指定的URL。

   * **[!UICONTROL Deeplink]**：深層連結是指引導使用者至應用程式內特定區段的URL，即使應用程式已關閉。 按一下即可顯示對話方塊，讓使用者從能夠處理連結的各種應用程式中進行選擇。

   * **[!UICONTROL Open App]**：開啟應用程式URL可讓您直接連線到應用程式內的內容。 它可讓您的應用程式繞過消除歧義對話方塊，將其自身建立為特定連結型別的預設處理常式。

   如需如何處理Android應用程式連結的詳細資訊，請參閱[Android開發人員檔案](https://developer.android.com/training/app-links)。

   ![基本通知按鈕表格，其中一個網頁URL按鈕標示為[立即購買]！ 和稍後提醒欄位已填入](assets/rich_push_basic_3.png)

1. 若要進一步個人化您的推播通知，請設定推播通知的&#x200B;**[!UICONTROL Notification options]**&#x200B;和&#x200B;**[!UICONTROL HTTPv1 additional options]**。 [了解更多](#push-advanced)

   ![基本通知已填入通知選項和HTTPv1其他選項](assets/rich_push_basic_4.png)

定義訊息內容後，您可以使用測試訂閱者來預覽及測試訊息。

>[!TAB 輪播]

1. 從&#x200B;**[!UICONTROL Notification Type]**&#x200B;下拉式清單中選取&#x200B;**[!UICONTROL Carousel]**。

   ![在Android內容索引標籤中選取輪播的通知型別清單](assets/rich_push_carousel.png)

1. 若要撰寫訊息，請在&#x200B;**[!UICONTROL Title]**、**[!UICONTROL Message]**&#x200B;和&#x200B;**[!UICONTROL Expanded message]**&#x200B;欄位中輸入文字。

   展開通知時顯示&#x200B;**[!UICONTROL Expanded message]**&#x200B;時，**[!UICONTROL Message]**&#x200B;文字會顯示在收合的檢視中。

   ![標題、訊息和展開訊息欄位已填入的轉盤通知](assets/rich_push_carousel_1.png)

1. 使用運算式編輯器來定義內容、個人化資料及新增動態內容。 [了解更多](../send/personalize.md)

1. 在&#x200B;**[!UICONTROL Color options]**&#x200B;功能表下，輸入您&#x200B;**[!UICONTROL Title]**、**[!UICONTROL Message]**&#x200B;和&#x200B;**[!UICONTROL Background]**&#x200B;的十六進位色彩代碼。

1. 選擇&#x200B;**[!UICONTROL Carousel]**&#x200B;的運作方式：

   * **[!UICONTROL Auto]**：以投影片形式自動循環瀏覽影像，以預先定義的間隔轉換。
   * **[!UICONTROL Manual]**：可讓使用者在幻燈片之間手動撥動，以瀏覽影像。

1. 從&#x200B;**[!UICONTROL Layout]**&#x200B;下拉式清單中選取&#x200B;**[!UICONTROL Filmstrip]**&#x200B;選項，在主投影片旁加入上一個和下一個影像的預覽。

1. 按一下&#x200B;**[!UICONTROL Add image]**&#x200B;並輸入影像URL、文字和動作URL。

   請確定您至少包含三個影像，最多包含五個影像。

   ![轉盤選項設定為[手動]，在[影像]資料表中使用[影片]版面配置和3個具有動作URI的影像](assets/rich_push_carousel_2.png)

1. 若要進一步個人化您的推播通知，請設定推播通知的&#x200B;**[!UICONTROL Notification options]**&#x200B;和&#x200B;**[!UICONTROL HTTPv1 additional options]**。 [了解更多](#push-advanced)

   ![通知選項和已填入輪播通知的HTTPv1額外選項](assets/rich_push_carousel_3.png)

定義訊息內容後，您可以使用測試訂閱者來預覽及測試訊息。

>[!TAB 圖示按鈕]

1. 從&#x200B;**[!UICONTROL Notification Type]**&#x200B;下拉式清單中選取&#x200B;**[!UICONTROL Icon buttons]**。

   ![在Android內容索引標籤中選取圖示按鈕的通知型別清單](assets/rich_push_icon.png)

1. 在&#x200B;**[!UICONTROL Color options]**&#x200B;功能表下，輸入您&#x200B;**[!UICONTROL Background]**&#x200B;的十六進位色彩代碼。

   ![圖示按鈕通知，在背景顏色中輸入十六進位值](assets/rich_push_icon_2.png)

1. 提供&#x200B;**[!UICONTROL Cancel button image]**&#x200B;的URL。

1. 在&#x200B;**[!UICONTROL Icon image buttons]**&#x200B;底下，按一下&#x200B;**[!UICONTROL Add image]**。 接著，輸入&#x200B;**影像URL**、**連結型別**&#x200B;和&#x200B;**連結URI**。

   請確定您至少包含三個影像，且最多包含五個按鈕。

   ![取消按鈕影像URL和圖示影像按鈕表格，包含三個Web URL按鈕](assets/rich_push_icon_3.png)

1. 若要進一步個人化您的推播通知，請設定推播通知的&#x200B;**[!UICONTROL Notification options]**&#x200B;和&#x200B;**[!UICONTROL HTTPv1 additional options]**。 [了解更多](#push-advanced)

   ![已針對圖示按鈕通知填入通知選項和HTTPv1額外選項](assets/rich_push_icon_5.png)

定義訊息內容後，您可以使用測試訂閱者來預覽及測試訊息。

>[!TAB 輸入方塊]

1. 從&#x200B;**[!UICONTROL Notification Type]**&#x200B;下拉式清單中選取&#x200B;**[!UICONTROL Input box]**。

   ![在Android內容索引標籤中選取輸入方塊的通知型別清單](assets/rich_push_input.png)

1. 若要撰寫訊息，請在&#x200B;**[!UICONTROL Title]**、**[!UICONTROL Message]**&#x200B;和&#x200B;**[!UICONTROL Expanded message]**&#x200B;欄位中輸入文字。

   展開通知時顯示&#x200B;**[!UICONTROL Expanded message]**&#x200B;時，**[!UICONTROL Message]**&#x200B;文字會顯示在收合的檢視中。

   ![輸入方塊通知，標題、訊息和展開的訊息欄位已填入](assets/rich_push_input_2.png)

1. 在&#x200B;**[!UICONTROL Color options]**&#x200B;功能表下，輸入&#x200B;**[!UICONTROL Title]**、**[!UICONTROL Message]**&#x200B;和&#x200B;**[!UICONTROL Background]**&#x200B;的十六進位色彩代碼。

1. 在&#x200B;**[!UICONTROL Input box options]**&#x200B;功能表中，填入下列選項：

   * **[!UICONTROL Input receiver name]**：輸入輸入接收者的名稱或識別碼。
   * **[!UICONTROL Input text]**：輸入&#x200B;**輸入方塊**&#x200B;的文字。
   * **[!UICONTROL Feedback text]**：輸入要在回覆後顯示的文字。
   * **[!UICONTROL Feedback image]**：新增回覆後所顯示影像的URL。

   ![輸入方塊選項：輸入接收者名稱、輸入文字、回饋文字和回饋影像已填入](assets/rich_push_input_3.png)

1. 若要進一步個人化您的推播通知，請設定推播通知的&#x200B;**[!UICONTROL Notification options]**&#x200B;和&#x200B;**[!UICONTROL HTTPv1 additional options]**。 [了解更多](#push-advanced)

   ![已針對輸入方塊通知填入通知選項和HTTPv1其他選項](assets/rich_push_input_4.png)

定義訊息內容後，您可以使用測試訂閱者來預覽及測試訊息。

>[!TAB 產品目錄]

1. 從&#x200B;**[!UICONTROL Notification Type]**&#x200B;下拉式清單中選取&#x200B;**[!UICONTROL Product catalog]**。

   ![在Android內容索引標籤中選取產品目錄的通知型別清單](assets/rich_push_catalog.png)

1. 若要撰寫訊息，請在&#x200B;**[!UICONTROL Title]**、**[!UICONTROL Message]**&#x200B;和&#x200B;**[!UICONTROL Expanded message]**&#x200B;欄位中輸入文字。

   展開通知時顯示&#x200B;**[!UICONTROL Expanded message]**&#x200B;時，**[!UICONTROL Message]**&#x200B;文字會顯示在收合的檢視中。

   ![標題和訊息欄位已填入的產品目錄通知](assets/rich_push_catalog_2.png)

1. 在&#x200B;**[!UICONTROL Color options]**&#x200B;功能表下，輸入您&#x200B;**[!UICONTROL Title]**、**[!UICONTROL Message]**&#x200B;和&#x200B;**[!UICONTROL Background]**&#x200B;的十六進位色彩代碼。

1. 在&#x200B;**[!UICONTROL Product catalog options]**&#x200B;功能表下，填寫下列選項：

   * **[!UICONTROL Action button text]**：按鈕上顯示的文字。
   * **[!UICONTROL Action button text color]**：動作按鈕文字的色彩。
   * **[!UICONTROL Action button color]**：動作按鈕的色彩。
   * **[!UICONTROL Action button URI]**：指定按一下按鈕時要執行的URI。
   * **[!UICONTROL Display type]**：選擇垂直或水準顯示。

   ![產品目錄選項：動作按鈕文字、動作按鈕色彩、動作按鈕URI和顯示型別](assets/rich_push_catalog_3.png)

1. 在&#x200B;**[!UICONTROL Product catalog items]**&#x200B;功能表中，按一下&#x200B;**[!UICONTROL Add]**&#x200B;並為每個專案輸入下列詳細資料：

   * **[!UICONTROL Title]**
   * **[!UICONTROL Description]**
   * **[!UICONTROL Image URL]**
   * **[!UICONTROL Price]**
   * **[!UICONTROL URI]**

   請確定您最多包含三個專案。

   ![產品目錄專案表格，包含三個顯示標題、影像、價格和URI的專案](assets/rich_push_catalog_4.png)

1. 若要進一步個人化您的推播通知，請設定推播通知的&#x200B;**[!UICONTROL Notification options]**&#x200B;和&#x200B;**[!UICONTROL HTTPv1 additional options]**。 [了解更多](#push-advanced)

定義訊息內容後，您可以使用測試訂閱者來預覽及測試訊息。

>[!TAB 產品評等]

1. 從&#x200B;**[!UICONTROL Notification Type]**&#x200B;下拉式清單中選取&#x200B;**[!UICONTROL Product rating]**。

   ![在Android內容索引標籤中選取產品評級的通知型別清單](assets/rich_push_rating.png)

1. 若要撰寫訊息，請在&#x200B;**[!UICONTROL Title]**、**[!UICONTROL Message]**&#x200B;和&#x200B;**[!UICONTROL Expanded message]**&#x200B;欄位中輸入文字。

   展開通知時顯示&#x200B;**[!UICONTROL Expanded message]**&#x200B;時，**[!UICONTROL Message]**&#x200B;文字會顯示在收合的檢視中。

   ![標題和訊息欄位已填入的產品評等通知](assets/rich_push_rating_2.png)

1. 在&#x200B;**[!UICONTROL Color options]**&#x200B;功能表下，輸入您&#x200B;**[!UICONTROL Title]**、**[!UICONTROL Message]**&#x200B;和&#x200B;**[!UICONTROL Background]**&#x200B;的十六進位色彩代碼。

1. 在&#x200B;**[!UICONTROL Product rating options]**&#x200B;功能表中，輸入&#x200B;**[!UICONTROL Rating icon in unselected state]**&#x200B;與&#x200B;**[!UICONTROL Rating icon in selected state]**&#x200B;的URL。

   ![產品評等選項，其中影像URL的評等圖示處於未選取狀態和已選取狀態](assets/rich_push_rating_3.png)

1. 在&#x200B;**[!UICONTROL Product rating items]**&#x200B;功能表下，按一下&#x200B;**[!UICONTROL Add]**&#x200B;並輸入您的&#x200B;**[!UICONTROL Link URI]**&#x200B;並選擇您的&#x200B;**[!UICONTROL Link type]**。

   * **[!UICONTROL Web URL]**：網頁URL會將使用者導向至線上內容。 按一下後，它們會提示裝置的預設網頁瀏覽器開啟並導覽至指定的URL。

   * **[!UICONTROL Deeplink]**：深層連結是指引導使用者至應用程式內特定區段的URL，即使應用程式已關閉。 按一下即可顯示對話方塊，讓使用者從能夠處理連結的各種應用程式中進行選擇。

   * **[!UICONTROL Open App]**：開啟應用程式URL可讓您直接連線到應用程式內的內容。 它可讓您的應用程式繞過消除歧義對話方塊，將其自身建立為特定連結型別的預設處理常式。

   * **[!UICONTROL Dismiss]**：沒有與按鈕相關聯的URL；按一下只會關閉對話方塊或介面。

   請確定您至少包含三個值，最多包含五個值。

   ![產品評等專案資料表，包含三個型別為網頁URL](assets/rich_push_rating_4.png)的連結URI專案

1. 若要進一步個人化您的推播通知，請設定推播通知的&#x200B;**[!UICONTROL Notification options]**&#x200B;和&#x200B;**[!UICONTROL HTTPv1 additional options]**。 [了解更多](#push-advanced)

   ![通知選項和已填入輪播通知的HTTPv1額外選項](assets/rich_push_carousel_3.png)

定義訊息內容後，您可以使用測試訂閱者來預覽及測試訊息。

>[!TAB 計時器]

1. 從&#x200B;**[!UICONTROL Notification Type]**&#x200B;下拉式清單中選取&#x200B;**[!UICONTROL Timer]**。

   在Android內容索引標籤中選取計時器的![通知型別清單](assets/rich_push_timer.png)

1. 若要撰寫訊息，請在&#x200B;**[!UICONTROL Title]**、**[!UICONTROL Message]**&#x200B;和&#x200B;**[!UICONTROL Expanded message]**&#x200B;欄位中輸入文字。

   展開通知時顯示&#x200B;**[!UICONTROL Expanded message]**&#x200B;時，**[!UICONTROL Message]**&#x200B;文字會顯示在收合的檢視中。

   ![標題和訊息欄位已填入的計時器通知，加上替代訊息欄位](assets/rich_push_timer_2.png)

1. 在&#x200B;**[!UICONTROL Alternate title]**、**[!UICONTROL Alternate message]**&#x200B;和&#x200B;**[!UICONTROL Alternate expanded message]**&#x200B;欄位中輸入計時器過期後顯示的文字。

1. 在&#x200B;**[!UICONTROL Color options]**&#x200B;功能表下，輸入您&#x200B;**[!UICONTROL Title]**、**[!UICONTROL Message]**、**[!UICONTROL Background]**&#x200B;和&#x200B;**[!UICONTROL Timer]**&#x200B;的十六進位色彩代碼。

   ![計時器通知色彩選項：標題色彩、訊息色彩、背景色彩和計時器色彩](assets/rich_push_timer_3.png)

1. 將您的&#x200B;**[!UICONTROL Timer duration]**&#x200B;設為秒數，或將&#x200B;**[!UICONTROL Timer end timestamp]**&#x200B;設為特定紀元時間戳記，並新增您將在計時器過期後顯示的&#x200B;**[!UICONTROL Alternate image]** URL。

   ![計時器持續時間設為3600且有替代影像URL的計時器選項](assets/rich_push_timer_4.png)

1. 若要進一步個人化您的推播通知，請設定推播通知的&#x200B;**[!UICONTROL Notification options]**&#x200B;和&#x200B;**[!UICONTROL HTTPv1 additional options]**。 [了解更多](#push-advanced)

定義訊息內容後，您可以使用測試訂閱者來預覽及測試訊息。

>[!TAB 零擋板]

1. 從&#x200B;**[!UICONTROL Notification Type]**&#x200B;下拉式清單中選取&#x200B;**[!UICONTROL Zero bezel]**。

   ![在Android內容索引標籤中選取了零邊框的通知型別清單](assets/rich_push_bezel.png)

1. 若要撰寫訊息，請在&#x200B;**[!UICONTROL Title]**、**[!UICONTROL Message]**&#x200B;和&#x200B;**[!UICONTROL Expanded message]**&#x200B;欄位中輸入文字。

   展開通知時顯示&#x200B;**[!UICONTROL Expanded message]**&#x200B;時，**[!UICONTROL Message]**&#x200B;文字會顯示在收合的檢視中。

   ![標題和訊息欄位已填入的零邊框通知](assets/rich_push_zero_2.png)

1. 在&#x200B;**[!UICONTROL Color options]**&#x200B;功能表下，輸入您&#x200B;**[!UICONTROL Title]**、**[!UICONTROL Message]**&#x200B;和&#x200B;**[!UICONTROL Background]**&#x200B;的十六進位色彩代碼。

1. 在&#x200B;**[!UICONTROL Zero bezel options]**&#x200B;功能表中，於&#x200B;**[!UICONTROL Collapsed notification style]**&#x200B;欄位中新增影像URL。

   ![以收合通知樣式顯示影像URL的零邊框選項](assets/rich_push_zero_3.png)

1. 若要進一步個人化您的推播通知，請設定推播通知的&#x200B;**[!UICONTROL Notification options]**&#x200B;和&#x200B;**[!UICONTROL HTTPv1 additional options]**。 [了解更多](#push-advanced)

定義訊息內容後，您可以使用測試訂閱者來預覽及測試訊息。

>[!ENDTABS]

## 推播通知進階設定 {#push-advanced}

### 通知選項 {#notification-options}

| 參數 | 說明 |
|---------|---------|
| **[!UICONTROL Channel ID]** | 設定通知的頻道ID。 在收到具有此管道ID的任何通知之前，應用程式必須建立具有此管道ID的管道。 |
| **[!UICONTROL Icon]** | 設定要在設定檔裝置上顯示的通知圖示。 |
| **[!UICONTROL Sound]** | 設定裝置收到通知時播放的音效。 |
| **[!UICONTROL Tag]** | 設定用來取代通知抽屜中現有通知的識別碼。 這有助於防止累積多個通知，並確保只顯示最新的相關通知。 |
| **[!UICONTROL Color]** | 以十六進位色彩代碼設定通知的圖示色彩。 |
| **[!UICONTROL Click action]** | 設定與使用者點按您的通知相關聯的動作。 |
| **[!UICONTROL Notification background color]** | 使用十六進位色彩代碼設定通知背景的色彩。 |
| **[!UICONTROL Link type]** | <ul><li>網頁URL：網頁URL會將使用者導向至線上內容。 按一下後，它們會提示裝置的預設網頁瀏覽器開啟並導覽至指定的URL。</li><li>深層連結：深層連結是指即使應用程式已關閉，仍可指引使用者前往應用程式內的特定區段的URL。 按一下即可顯示對話方塊，讓使用者從能夠處理連結的各種應用程式中進行選擇。</li><li> 開啟應用程式：開啟應用程式URL可讓您直接連線至應用程式內的內容。 它可讓您的應用程式繞過消除歧義對話方塊，將其自身建立為特定連結型別的預設處理常式。</li></ul> |

### HTTPv1其他選項 {#additional-options}

| 參數 | 說明 |
|---------|---------|
| **[!UICONTROL Ticker]** | 設定通知的提示文字。 僅適用於設為Android 5.0 Lollipop的裝置。 |
| **[!UICONTROL Sticky]** | 啟動後，通知仍可見，即使使用者按一下它。 <br>如果停用，當使用者與通知互動時，通知會自動解除。 粘性行為可讓重要通知在熒幕上持續較長時間。 |
| **[!UICONTROL Image]** | 設定要在通知中顯示的影像URL。 |
| **[!UICONTROL Notification Priority]** | 設定通知的優先順序層級，可以是預設、最低、低或高。 優先順序層級會決定通知的重要性和急迫性，影響其顯示方式以及是否可以略過某些系統設定。 如需詳細資訊，請參閱[FCM檔案](https://firebase.google.com/docs/reference/fcm/rest/v1/projects.messages#notificationpriority)。 |
| **[!UICONTROL Notification Count]** | 設定直接在應用程式圖示上顯示的新未讀取資訊數目。 此讓使用者迅速查看待處理的通知數量。 |
| **[!UICONTROL Visibility]** | 設定通知的可見度等級，可為公開、私人或秘密。 可見度等級會決定通知內容在鎖定畫面和其他敏感區域上顯示的程度。 如需詳細資訊，請參閱[FCM檔案](https://firebase.google.com/docs/reference/fcm/rest/v1/projects.messages#visibility)。 |
| **[!UICONTROL Application variables]** | 允許您定義通知行為。 這些變數完全可自訂，且可納入傳送到行動裝置的部分訊息承載。 |
