---
title: 定義及個人化簡訊內容
description: 瞭解如何定義及個人化SMS傳送內容
feature: SMS
role: User
level: Beginner, Intermediate
version: Campaign v8, Campaign Classic v7
exl-id: 71d9376c-86e8-41ec-92dc-863455d40c7a
TQID: 'https://experienceleague.adobe.com/N4C8Rkg-Kl-82FCZAvJ12KofuRObW170ySJaCHgW5wM'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
subfeature_v2:
  - id: b1bd1421-1927-4c59-9bc6-ce292360e43b
    internal-label: SMS Messaging
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '362'
ht-degree: 1%
---
# 定義簡訊內容 {#sms-content}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何輸入簡訊、插入個人化欄位，以及選取收件者以預覽訊息，讓您檢查個人化設定。

>[!ENDSHADEBOX]

若要設定SMS傳送的內容：

1. 在&#x200B;**[!UICONTROL Text content]**&#x200B;索引標籤中輸入訊息的內容。

   ![已輸入訊息文字的SMS傳遞的文字內容索引標籤](assets/sms_content.png){zoomable="yes"}

1. 您可以插入個人化欄位（例如新增名字）或插入預先定義的個人化區塊（例如新增問候），以個人化您的訊息。 按一下個人化按鈕以新增下列專案：

   ![在SMS文字內容中開啟Personalization功能表，收件者子功能表顯示名字和其他欄位](assets/sms_perso.png){zoomable="yes"}

   例如，按一下&#x200B;**[!UICONTROL Recipient]** > **[!UICONTROL First name]**&#x200B;後，SMS內容會以個人化欄位更新，如下所示：

   ![簡訊內容，其名字個人化欄位已插入訊息中](assets/sms_perso_recipient.png){zoomable="yes"}

   在[開始使用個人化](../personalize.md)中進一步瞭解Adobe Campaign中的個人化。

1. 您可以從&#x200B;**[!UICONTROL Preview]**&#x200B;索引標籤預覽傳遞內容。 若要檢查您的個人化設定，請按一下&#x200B;**[!UICONTROL Test personalization]**&#x200B;下拉式清單，然後選取收件者。

   ![SMS的「預覽」索引標籤，並開啟測試個人化下拉式清單以選取收件者](assets/sms_preview.png){zoomable="yes"}

   您可以使用個人化來檢查簡訊預覽：

   ![以收件者值取代名字的簡訊預覽，以文字顯示，並在電話模型上顯示](assets/sms_preview_phone.png){zoomable="yes"}

>[!NOTE]
>
>* 若使用Latin-1 (ISO-8859-1)字碼頁，SMS訊息的長度上限為160個字元。 如果訊息是以Unicode撰寫，則不可超過70個字元。 某些特殊字元可能會影響訊息長度。 如需訊息長度的詳細資訊，請參閱[簡訊字母音譯](smpp-external-account.md#smpp-channel-settings)區段。
>
>* 當出現個人化欄位或條件內容欄位時，訊息的大小會因收件者而異。 進行個人化時，必須評估訊息的長度。
>
>*當您啟動分析時，會檢查訊息的長度，並在溢位事件中顯示警告。

建立傳遞內容後，您可以[選取對象](sms-audience.md)。
