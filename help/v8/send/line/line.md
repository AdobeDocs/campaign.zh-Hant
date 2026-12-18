---
title: 使用Adobe Campaign傳送直接LINE訊息
description: 開始使用LINE訊息
feature: Line App
role: Developer
level: Beginner
version: Campaign v8, Campaign Classic v7
exl-id: 4de3b2c2-7eb7-4fd9-9350-64a6e9e2b7f8
TQID: 'https://experienceleague.adobe.com/urm8-2koO46hRe8XeCDoKYVU-WDqxM7tq0TwqDC8Sc0'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
subfeature_v2:
  - id: d9d413df-4e9e-4906-bbbc-28c06c2ccf59
    internal-label: LINE App
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1613'
ht-degree: 2%
---
# 建立LINE傳遞

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何設定LINE頻道、建立傳遞、定義內容型別和存取報告，以便您可以傳送LINE訊息並評估傳遞的成效。

>[!ENDSHADEBOX]

LINE 是免費應用程式，可傳送即時訊息、進行語音與視訊通話，適用所有行動裝置與個人電腦。 您可以使用Adobe Campaign傳送LINE訊息。

[!DNL LINE]也可以與交易式訊息模組結合，以在消費者行動裝置上安裝的[!DNL LINE]應用程式上傳送即時訊息。 如需詳細資訊，請參閱Campaign Classic v7檔案中的此[頁面](https://experienceleague.adobe.com/zh-hant/docs/campaign-classic/using/transactional-messaging/configure-transactional-messaging/transactional-messaging-architecture#transactional-messaging-and-line)。

![LINE應用程式交談顯示從商店帳戶收到的文字訊息](assets/line_message.png)

使用[!DNL LINE]管道的步驟如下：

1. [設定LINE頻道](#setting-up-line-channel)
1. [建立傳遞](#creating-the-delivery)
1. [設定內容型別](#defining-the-content)
1. [監控傳送（追蹤、隔離、報告等）](#accessing-reports)

## 設定LINE頻道 {#setting-up-line-channel}

在建立[!DNL LINE]帳戶和外部帳戶之前，您必須在執行個體上安裝LINE套件。 請聯絡您的Adobe代表。

您必須先建立[!DNL LINE]帳戶，才能將其連結至Adobe Campaign。 接著，您可以傳送[!DNL LINE]訊息給在行動應用程式中新增您的[!DNL LINE]帳戶的使用者。 外部帳戶和[!DNL LINE]帳戶只能由平台的功能管理員管理。

若要建立及設定[!DNL LINE]帳戶，請參閱[LINE開發人員檔案](https://developers.line.me/)。

### 建立和設定LINE服務 {#configure-line-service}

若要建立您的[!DNL LINE]服務：

1. 從Adobe Campaign Classic首頁選取「**[!UICONTROL Profiles and Targets]**」標籤。

1. 在左側功能表中，選取&#x200B;**[!UICONTROL Services and Subscriptions]**&#x200B;並按一下&#x200B;**[!UICONTROL Create]**。

   ![以[建立]按鈕反白顯示的服務與訂閱清單](assets/line_service_1.png)

1. 新增&#x200B;**[!UICONTROL Label]**&#x200B;和&#x200B;**[!UICONTROL Internal name]**&#x200B;至您的新服務。

1. 從&#x200B;**[!UICONTROL Type]**&#x200B;下拉式清單中的Select **[!UICONTROL LINE]**。

   ![服務建立對話方塊，已在[型別]下拉式清單](assets/line_service_2.png)中選取LINE

1. 按一下 **[!UICONTROL Save]**。

如需訂閱與服務的詳細資訊，請參閱[管理訂閱](../../start/subscriptions.md)。

### 設定LINE外部帳戶 {#configure-line-external}

建立[!DNL LINE]服務後，您需要在Adobe Campaign上設定[!DNL LINE]外部帳戶：

1. 在&#x200B;**[!UICONTROL Administration]** > **[!UICONTROL Platform]**&#x200B;樹狀結構中，按一下&#x200B;**[!UICONTROL External Accounts]**&#x200B;索引標籤。

1. Select內建&#x200B;**[!UICONTROL LINE V2 routing]**&#x200B;外部帳戶。

   已選取內建LINE V2路由帳戶的![外部帳戶清單](assets/line_config.png)

1. 按一下外部帳戶中的&#x200B;**[!UICONTROL LINE]**&#x200B;索引標籤，開始設定外部帳戶。 填寫下列欄位：

   ![外部帳戶的LINE索引標籤，包含管道識別碼、秘密金鑰、存取權杖和LINE訂閱服務欄位](assets/line_config_2.png)

   * **[!UICONTROL Channel Alias]**：已透過您在&#x200B;**[!UICONTROL Channels]** > **[!UICONTROL Technical configuration]**&#x200B;索引標籤中的[!DNL LINE]帳戶提供。
   * **[!UICONTROL Channel ID]**：已透過您在&#x200B;**[!UICONTROL Channels]** > **[!UICONTROL Basic Information panel]**&#x200B;索引標籤中的[!DNL LINE]帳戶提供。
   * **[!UICONTROL Channel secret key]**：已透過您在&#x200B;**[!UICONTROL Channels]** > **[!UICONTROL Basic Information panel]**&#x200B;索引標籤中的[!DNL LINE]帳戶提供。
   * **[!UICONTROL Access token]**：是透過開發人員入口網站中您的[!DNL LINE]帳戶或按一下&#x200B;**[!UICONTROL Get access token]**&#x200B;按鈕所提供。
   * **[!UICONTROL Access token expiration date]**：可讓您指定存取Token的到期日。
   * **[!UICONTROL LINE subscription service]**：可讓您指定訂閱使用者的服務。

1. 完成設定後，按一下 **[!UICONTROL Save]**。

1. 從&#x200B;**[!UICONTROL Explorer]**&#x200B;中，選取&#x200B;**[!UICONTROL Administration]** > **[!UICONTROL Production]** > **[!UICONTROL Technical workflows]** > **[!UICONTROL LINE workflows]**&#x200B;以檢查&#x200B;**[!UICONTROL LINE V2 access token update (updateLineAccessToken)]**&#x200B;和&#x200B;**[!UICONTROL Delete blocked LINE users (deleteBlockedLineUsers)]**&#x200B;工作流程是否已開始。

[!DNL LINE]現在已在Adobe Campaign中設定，您可以開始建立LINE傳遞並傳送給訂閱者。

## 建立LINE傳遞 {#creating-the-delivery}

>[!NOTE]
>
>第一次傳送[!DNL LINE]傳遞給新收件者時，您必須將有關使用條款和同意的官方LINE訊息新增至傳遞中。 在[下列連結](https://terms.line.me/OA_privacy/)上有正式的訊息。

若要建立[!DNL LINE]傳遞，您必須遵循下列步驟：

1. 從&#x200B;**[!UICONTROL Campaigns]**&#x200B;索引標籤中，選取&#x200B;**[!UICONTROL Deliveries]**，然後按一下&#x200B;**[!UICONTROL Create]**&#x200B;按鈕。

   ![在Campaigns索引標籤中傳遞清單，其建立按鈕反白顯示](assets/line_message_07.png)

1. Select **[!UICONTROL LINE V2 delivery]**&#x200B;傳遞範本。

   ![已選取LINE V2傳遞範本的新傳遞對話方塊](assets/line_message_01.png)

1. 使用&#x200B;**[!UICONTROL Label]**、**[!UICONTROL Delivery code]**&#x200B;和&#x200B;**[!UICONTROL Description]**&#x200B;識別您的傳遞。 如需詳細資訊，請參閱[建立傳遞](../../start/create-message.md#create-the-delivery)。

1. 按一下&#x200B;**[!UICONTROL Continue]**&#x200B;以建立您的傳遞。

1. 在傳遞編輯器中，選取&#x200B;**[!UICONTROL To]**&#x200B;以定位[!DNL LINE]傳遞的收件者。 在&#x200B;**[!UICONTROL Visitor subscriptions (nms:visitorSub)]**&#x200B;上執行目標定位。

   如需詳細資訊，請參閱[使用目標對應](../../audiences/target-mappings.md)。

   ![LINE V2傳遞，其中的「收件者」連結反白顯示，且空的LINE訊息清單](assets/line_message_08.png)

1. 按一下&#x200B;**[!UICONTROL Add]**&#x200B;以選取您的&#x200B;**[!UICONTROL Delivery target population]**。

   ![Select目標對話方塊，[主要目標]索引標籤，包含傳遞目標母體的[新增]按鈕](assets/line_message_09.png)

1. 選擇您要直接鎖定[!DNL LINE]位訂閱者，或根據其[!DNL LINE]訂閱鎖定使用者，然後按一下&#x200B;**[!UICONTROL Next]**。 在此範例中，我們選取&#x200B;**[!UICONTROL By LINE V2 subscription]**。

1. 在&#x200B;**[!UICONTROL Folder]**&#x200B;下拉式清單中的Select **[!UICONTROL Line-V2]**，然後是您的[!DNL LINE]服務。 按一下&#x200B;**[!UICONTROL Finish]**，然後按&#x200B;**[!UICONTROL Ok]**，開始個人化您的傳遞。

   ![目標專案對話方塊，其中有LINE-V2資料夾及選取的LINESVC服務](assets/line_message_10.png)

1. 從您的傳遞編輯器中，按一下&#x200B;**[!UICONTROL Add]**&#x200B;以新增一或多個訊息，並選取&#x200B;**[!UICONTROL Content type]**。

   如需其他可用&#x200B;**[!UICONTROL Content type]**&#x200B;的詳細資訊，請參閱[定義內容型別](#defining-the-content)。

   ![以LINE訊息區段](assets/line_message_11.png)中反白新增按鈕的服務訂閱者為目標的LINE V2傳遞

1. 正確建立與設定您的傳遞後，您可以將其傳送至先前定義的目標。

   如需傳送傳遞的詳細資訊，請參閱[傳送訊息](../configure-and-send.md)。

1. 傳送訊息後，存取報表以評估傳送的成效。

   如需[!DNL LINE]報告的詳細資訊，請參閱[存取報告](#accessing-reports)。

## 定義內容型別 {#defining-the-content}

若要定義[!DNL LINE]傳遞的內容，您必須先將訊息型別新增至傳遞。 每個[!DNL LINE]傳遞最多可包含5則訊息。

您可以在三種訊息型別之間進行選擇：

* [文字訊息](#configuring-a-text-message-delivery)
* [影像和連結](#configuring-an-image-and-link-delivery)
* [影片訊息](#configuring-a-video-message-delivery)

### 設定文字訊息傳送 {#configuring-a-text-message-delivery}

>[!NOTE]
>
>`<%@ include option='NmsServer_URL' %>/webApp/APP3?id=<%=escapeUrl(cryptString(visitor.id))%>`語法可讓您在LINE訊息中包含網頁應用程式的連結。

**[!UICONTROL Text message]** [!DNL LINE]傳遞是以文字形式傳送給收件者的訊息。

![LINE訊息編輯器，在[內容]索引標籤中包含[文字訊息型別]和[三段促銷文字]](assets/line_message_02.png)

此型別訊息的組態與電子郵件中&#x200B;**[!UICONTROL Text]**&#x200B;的組態類似。 如需詳細資訊，請參閱此[頁面](../defining-the-email-content.md#message-content)。

### 設定影像和連結傳送 {#configuring-an-image-and-link-delivery}

**[!UICONTROL Image and link]** [!DNL LINE]傳遞是以影像形式傳送給收件者的郵件，其中可能包含一或多個URL。

您可以使用：

* a **[!UICONTROL Personalized image]**，

  >[!NOTE]
  >
  >您可以使用&#x200B;**%SIZE%**&#x200B;變數，根據收件者行動裝置的熒幕大小最佳化影像顯示。

  ![已選取個人化影像的影像和連結訊息，反白顯示影像URL和替代文字欄位](assets/line_message_04.png)

* 每個裝置熒幕大小為&#x200B;**[!UICONTROL Image URL]**，

  ![影像和連結訊息，其中依解析度定義選取的每一裝置熒幕大小的影像和四個影像URL欄位](assets/line_message_03.png)

  **[!UICONTROL Define images per device screen size]**&#x200B;選項可讓您使用不同的影像解析度，以最佳化行動裝置上的傳遞可見度。 僅支援具有相同高度和寬度的影像。

  您可以根據熒幕大小定義影像：

  * 1040px
  * 700px
  * 460px
  * 300px
  * 240px

  >[!CAUTION]
  >
  >每個具有連結的LINE影像都必須有1040x1040畫素大小。

  之後，您必須新增會出現在收件者行動裝置上的替代文字。

* 和&#x200B;**[!UICONTROL Links]**。

  **[!UICONTROL Links]**&#x200B;區段可讓您選擇將影像分割成多個可點選區域的不同版面配置。 然後，您可以為每個人指派專用的&#x200B;**[!UICONTROL Link URL]**。

  ![已選取三區域版面配置的連結區段，以及每個區域A、B和C](assets/line_message_05.png)的連結URL欄位

### 設定視訊訊息傳送 {#configuring-a-video-message-delivery}

**[!UICONTROL Video message]** [!DNL LINE]傳遞是以可包含URL的視訊形式傳送給收件者的訊息。

**[!UICONTROL Preview Image URL]**&#x200B;欄位可讓您新增字元限製為1000的預覽影像URL。 支援JPEG和PNG，檔案大小限製為1 MB。

**[!UICONTROL Video Image URL]**&#x200B;欄位可讓您新增字元限製為1000的視訊檔案URL。 只有200 MB的檔案大小限制才支援mp4格式。

請注意，在某些裝置上播放寬視訊或高視訊時，可能會遭到裁剪。

![含有預覽影像URL和視訊影像URL欄位的視訊訊息內容](assets/line_message_06.png)

## 存取報告 {#accessing-reports}

傳送傳遞後，您可以從&#x200B;**[!UICONTROL Explorer]**&#x200B;透過功能表&#x200B;**[!UICONTROL Campaign Management]** > **[!UICONTROL Deliveries]**&#x200B;檢視您的[!DNL LINE]報告。

>[!NOTE]
>
>追蹤報表會指出點進率。 [!DNL LINE]未將未結匯率納入考量。

在「一般」旁邊反白顯示「報表」索引標籤的![LINE傳遞摘要](assets/line_reports_01.png)

若為[!DNL LINE]服務報告，請從&#x200B;**[!UICONTROL Explorer]**&#x200B;索引標籤存取功能表&#x200B;**[!UICONTROL Profiles and Targets]** > **[!UICONTROL Services and Subscriptions]** > **[!UICONTROL LINE-V2]**。 然後按一下[!DNL LINE]服務中的&#x200B;**[!UICONTROL Reports]**&#x200B;圖示。

![LINESVC服務儀表板，在[一般]旁邊反白顯示[報表]索引標籤](assets/line_reports.png)

## 範例：建立並傳送個人化LINE訊息 {#example--create-and-send-a-personalized-line-message}

在此範例中，我們將建立和設定文字訊息和影像，其中包含將根據收件者進行個人化的資料。

1. 從&#x200B;**[!UICONTROL Campaign]**&#x200B;索引標籤按一下&#x200B;**[!UICONTROL Create]**&#x200B;按鈕，以建立您的[!DNL LINE]傳遞。

   ![在Campaigns索引標籤中傳遞清單，其建立按鈕反白顯示](assets/line_usecase.png)

1. Select **[!UICONTROL LINE V2 delivery]**&#x200B;傳遞範本並命名您的傳遞。

   ![在下拉式清單中選取LINE V2傳遞範本的新傳遞對話方塊](assets/line_usecase_01.png)

1. 在傳送的設定視窗中，選取目標母體。

   如需詳細資訊，請參閱[識別目標母體](../../start/create-message.md#target-population)。

   ![具有「收件者」連結的傳遞，以及顯示「新增」按鈕以定義目標母體的目標對話方塊](assets/line_usecase_02.png)

1. 按一下&#x200B;**[!UICONTROL Add]**&#x200B;建立您的訊息並選取&#x200B;**[!UICONTROL Content type]**。

   首先，我們要建立&#x200B;**[!UICONTROL Text message]**。

   ![LINE訊息編輯器，其訊息型別設定為[簡訊]及包含促銷代碼的歡迎文字](assets/line_usecase_03.png)

1. 將游標放在您要插入個人化文字的位置，然後按一下下拉式圖示，然後選取&#x200B;**[!UICONTROL Visitor]** > **[!UICONTROL First name]**。

   ![已選取「訪客後名字」的Personalization功能表，以將名字插入文字中](assets/line_usecase_05.png)

1. 依照相同的程式新增影像，在&#x200B;**[!UICONTROL Message type]**&#x200B;下拉式清單中選取&#x200B;**[!UICONTROL Image and links]**。

   新增您的&#x200B;**[!UICONTROL Image URL]**。

   ![含有訊息型別、影像URL和替代文字20%關閉的影像和連結訊息](assets/line_usecase_07.png)

1. 在&#x200B;**[!UICONTROL Links]**&#x200B;區段中，選取將影像分割成多個可點選區域的版面。

1. 將URL指派給影像的每個區域。

   ![影像和連結訊息有兩個區域，分別是A和B，每個區域都反白顯示自己的連結URL](assets/line_usecase_08.png)

1. 儲存您的傳遞，然後按一下&#x200B;**[!UICONTROL Send]**&#x200B;以分析並傳送給目標。

   傳送至目標。

   ![已收到包含個人化問候語、促銷代碼文字和鞋影像20%折扣的LINE訊息](assets/line_usecase_06.png)

