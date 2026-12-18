---
title: 簡訊選取對象
description: 瞭解如何設定SMS傳送的對象
feature: SMS
role: User
level: Beginner, Intermediate
version: Campaign v8, Campaign Classic v7
exl-id: e0603a4d-cde1-4199-a164-bf0c992ba937
TQID: 'https://experienceleague.adobe.com/4cHoMu9X1jYoyfbhCdwp5ecssubi-WDpzjXUzfyIq3I'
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
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '563'
ht-degree: 6%
---
# Select SMS傳送的對象 {#sms-audience}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何從Adobe Campaign資料庫選取目標並新增限制篩選器，或使用外部檔案傳送不在資料庫中的對象。

>[!ENDSHADEBOX]

在選取您的對象之前，[在此瞭解更多有關對象的資訊](../../audiences/gs-audiences.md)。

在大多數情況下，傳遞的主要目標會從Adobe Campaign資料庫（預設模式）擷取。 不過，閱聽眾也可以儲存在外部檔案中。 [在本章節了解更多資訊](#external-audience)。

## Adobe Campaign中的受眾

若要選取您傳送的對象，請遵循下列步驟：

1. 在傳遞編輯器中，按一下&#x200B;**[!UICONTROL To]**&#x200B;連結。 您將會開啟&#x200B;**[!UICONTROL Select target]**&#x200B;視窗

1. 由於對象儲存在Adobe Campaign資料庫中，請在&#x200B;**[!UICONTROL Main target]**&#x200B;索引標籤中選擇&#x200B;**[!UICONTROL Defined in the database]**&#x200B;選項。

   ![已選取[在資料庫中定義]選項的Select目標對話方塊，從[收件者]連結開啟](assets/audience_to.png){zoomable="yes"}

1. Select下拉式清單中的&#x200B;**[!UICONTROL Target mapping]**。 Adobe Campaign預設目標對應是收件者，根據&#x200B;**[!UICONTROL nms:recipient]**&#x200B;結構描述。

   有其他目標對應可供使用，其中一些可能與您的特定設定相關。 如需目標對應的詳細資訊，請參閱[使用目標對應](../../audiences/target-mappings.md)。

1. 按一下 **[!UICONTROL Add]** 按鈕來定義限制篩選器。

   然後，您可以選取要套用的篩選型別：

   ![Select目標元素對話方塊，列出目標型別和使用者篩選器，以便從](assets/audience_filters.png){zoomable="yes"}中選擇

   若要使用目標型別，請選取它並按一下&#x200B;**[!UICONTROL Next]**&#x200B;按鈕。

   以下是預設提供的目標型別：

   * **[!UICONTROL Filtering conditions]**：可讓您定義查詢並顯示結果。
   * **[!UICONTROL A list of recipients]**：可讓您選取您準備的包含對象清單
   * **[!UICONTROL A recipient]**：讓您直接在表格中選取收件者。
   * **[!UICONTROL Recipients included in a folder]**：讓您在瀏覽器導覽樹狀結構中選取資料夾
   * **[!UICONTROL Recipients of a delivery]**：可讓您選取先前傳遞的對象
   * **[!UICONTROL Recipients of deliveries belonging to a folder]**：可讓您選取指定資料夾中所有傳送的對象
   * **[!UICONTROL Subscribers of an information service]**：此選項可讓您選取收件者必須訂閱的Newsletter，才能由正在建立的傳遞定位。
   * **[!UICONTROL User filters]**：可讓您使用預先定義的篩選器。

   選項&#x200B;**[!UICONTROL Exclude recipients from this segment]**&#x200B;可讓您鎖定不符合已定義之目標條件的收件者。 若要使用此選項，請選取適當的方框，然後套用定位 (如先前所定義) 以排除產生的設定檔。

1. 在標籤欄位中輸入對象名稱，然後按一下&#x200B;**[!UICONTROL Finish]**&#x200B;按鈕以驗證對象。

   ![具有行動標籤的目標元素定義不是空的、行動裝置上的篩選器以及反白顯示的完成](assets/audience_finish.png){zoomable="yes"}

   您可以按一下&#x200B;**[!UICONTROL Add]**&#x200B;按鈕，視需要新增目標母體。 您也可以按一下標籤後方的十字以刪除部分標籤。

## 外部檔案中的對象 {#external-audience}

您可以使用Adobe Campaign，針對不在資料庫中、但位於外部檔案的對象傳送傳遞。

以下是此專案的步驟：

1. 在傳遞編輯器中，按一下&#x200B;**[!UICONTROL To]**&#x200B;連結。 您將會開啟&#x200B;**[!UICONTROL Select target]**&#x200B;視窗

1. 選取 **[!UICONTROL Defined in an external file]** 選項。

   ![已選取[在外部檔案中定義]選項的Select目標對話方塊，以及[檔案格式定義]連結](assets/audience_externalfile.png){zoomable="yes"}

1. 依預設，收件者會匯入資料庫中。 在這種情況下，您需要選取&#x200B;**[!UICONTROL Target mapping]**。 如需目標對應的詳細資訊，請參閱[使用目標對應](../../audiences/target-mappings.md)。

   否則，您也可以選擇&#x200B;**[!UICONTROL Do not import the recipients into the database]**。

1. 匯入檔案時，按一下&#x200B;**[!UICONTROL File format definition…]**&#x200B;連結以選取並設定外部檔案。

1. 按一下&#x200B;**[!UICONTROL Finish]**&#x200B;按鈕以驗證您的對象。
