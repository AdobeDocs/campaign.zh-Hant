---
product: campaign
title: 追蹤網站應用程式
description: 追蹤網站應用程式
feature: Web Apps
version: Campaign v8, Campaign Classic v7
exl-id: 82c5c610-8161-4686-aa79-1b690e763765
TQID: 'https://experienceleague.adobe.com/AVV-TybR3s6d68N7DS0TSKBN46-etor1Ezhlaah-MJs'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
subfeature_v2:
  - id: f391046b-0cf3-4e76-bd3b-97fe06654506
    internal-label: Web Apps
  - id: ed29abcd-b6a8-4d4b-ab8b-b7e746973281
    internal-label: Web Forms
  - id: d7be2b01-dc9c-40f7-aace-a151707504ed
    internal-label: Landing pages
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '461'
ht-degree: 2%
---
# 追蹤網站應用程式{#translating-a-web-application}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何在DCE中標示HTML區塊、收集要翻譯的字串，以及翻譯和核准這些區塊，以便您可以選取想要的語言來預覽翻譯。

>[!ENDSHADEBOX]

您可以翻譯使用Adobe Campaign數位內容編輯器(DCE)建立的網頁應用程式頁面。

如果您透過Web應用程式的&#x200B;**[!UICONTROL Properties]**&#x200B;中的&#x200B;**[!UICONTROL Localization]**&#x200B;索引標籤至少選取一種其他語言，則在使用DCE編輯的頁面中新增HTML內容區塊時，便可使用新選項。

此選項可讓您指定是否必須翻譯區塊內容。

要翻譯的字串收集方式與網頁應用程式的其他字串收集方式相同，是透過應用程式的&#x200B;**[!UICONTROL Translations]**&#x200B;索引標籤進行。 如需詳細資訊，請參閱[翻譯網路表單](translating-a-web-form.md)。

標幟要翻譯的字串：

1. 在Web應用程式中開啟使用DCE編輯的內容頁面。

   ![網頁應用程式編輯器，其頁面活動在預先載入、頁面、儲存、結束流程中反白顯示](assets/dce_translation_3.png)

1. Select和HTML區塊。
1. 在右側的引數區塊中，**[!UICONTROL Localization]**&#x200B;選項可讓您標幟所選區塊的內容。 依預設，僅翻譯頁面標題。

   ![封鎖具有本地化區段的選項，並反白顯示其[翻譯是/否]切換按鈕](assets/dce_translation_1.png)

   >[!NOTE]
   >
   >字串不得超過1023個字元。

   有三個特定案例：

   * 當選取的區塊包含數個字串/區塊時，系統會將其標示為單一字串以供翻譯。 然後，字串會包含此區塊內元素的HTML程式碼。
   * 當您想要標幟包含數個字串的區塊時，如果至少其中一個字串已經標幟，則會顯示警告。 然後，您可以從隔離字串中移除標幟，並新增整個區塊。

     ![群組確認對話方塊已包含2個要轉譯的元素之警告](assets/dce_translation_4.png)

   * 當您想要從已標幟的區塊中包含的字串中移除標幟時，無法直接修改字串轉譯選項。 不過，您可以存取包含字串的區塊以進行變更。

     ![本地化區段警告，指出元素已在要翻譯的區塊中，並附有Select區塊按鈕](assets/dce_translation_2.png)

1. 完成標幟字串後，請返回Web應用程式並選取&#x200B;**[!UICONTROL Translations]**&#x200B;標籤。
1. 選取 **[!UICONTROL Collect the strings to translate]**。 在DCE中標幟的字串會新增至Web應用程式的字串。

   >[!NOTE]
   >
   >收集到字串後，如果您在DCE中移除翻譯旗標，就不會從清單中移除這些字串。 這可讓您將其保留在翻譯記憶庫中。

1. 翻譯及核准字串。

   然後，您可以從Web應用程式的&#x200B;**[!UICONTROL Preview]**&#x200B;索引標籤中選取所需的語言來預覽翻譯。
