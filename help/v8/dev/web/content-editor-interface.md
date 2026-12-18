---
product: campaign
title: 內容編輯器介面
description: 內容編輯器介面
feature: Web Apps, Web Forms, Landing Pages, Email Design
version: Campaign v8, Campaign Classic v7
exl-id: cb76f3dc-7f3a-49de-89cb-c106865ecb17
TQID: 'https://experienceleague.adobe.com/azxivK9YlO8E7jQzYWJX-8BechsrZiY51DNy2q6n8bw'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
  - id: b631758a-142d-425f-b9aa-f756d85cb979
    internal-label: Campaign Email Designer
subfeature_v2:
  - id: f391046b-0cf3-4e76-bd3b-97fe06654506
    internal-label: Web Apps
  - id: ed29abcd-b6a8-4d4b-ab8b-b7e746973281
    internal-label: Web Forms
  - id: d7be2b01-dc9c-40f7-aace-a151707504ed
    internal-label: Landing pages
  - id: c8da4fdd-eb94-4751-a43c-f82733fb2d6e
    internal-label: Email design
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '691'
ht-degree: 2%
---
# 內容編輯器介面{#content-editor-interface}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何使用編輯視窗、全域選項、區塊選項和內容工具列，以便您可以檢視、修改和檢查內容的狀態。

>[!ENDSHADEBOX]

## 編輯視窗 {#editing-window}

DCE編輯視窗分為三個不同的區段。 它們可讓您檢視、修改和檢查內容的狀態。

![DCE編輯視窗，包含三個編號區段：狀態訊息、內容區域及右側選項面板](assets/dce_decoupe_window_nb.png)

1. **top**&#x200B;區段是顯示給使用者的訊息區域。 這些訊息會指出網頁應用程式的狀態或正在建立的傳送，以及與內容相關的警告和錯誤訊息。 如需詳細資訊，請參閱[HTML內容狀態](content-editing-best-practices.md#html-content-statuses)。
1. 視窗&#x200B;**左側**&#x200B;的區段是編輯內容的區域。 在此區域中，使用者可以使用快顯工具列直接與內容互動：將連結插入影像中、變更字型、刪除欄位等。如需詳細資訊，請參閱[編輯表單](editing-content.md#editing-forms)。
1. 視窗&#x200B;**右側**&#x200B;的區段是控制面板區域。 此區域會將編輯器的不同選項分組，尤其是與設定頁面標題和區塊的一般選項相關的選項：新增邊框、將資料庫欄位與輸入區域連結、存取網頁屬性等。如需詳細資訊，請參閱[全域選項](#global-options)和[編輯內容](editing-content.md)區段。

## 全域選項 {#global-options}

編輯器的右上角可讓您存取全域選項，以便控制目前建立的內容。

![編輯器的右上角，區塊選項面板上方有四個全域選項圖示](assets/dce_global_options.png)

它有四個圖示：

![全域選項圖示：顯示/隱藏區塊、選擇其他內容、另存為範本和頁面的屬性](assets/dce_icons_sidebar.png)

* **顯示/隱藏區塊**&#x200B;圖示可讓您顯示內容區塊周圍的藍色框架（與`<div>`個HTML標籤相對應）。

* **選擇其他內容**&#x200B;圖示可讓使用者從範本（現有範本或現成可用的範本）載入新內容。

  ![選擇內容對話方塊，其中包含「從檔案」和可用的範本，例如「連絡人」和「點進」](assets/dce_popup_templatechoice.png)

  >[!CAUTION]
  >
  >選取的內容會取代目前的內容。

* **另存為範本**&#x200B;圖示可讓您將目前內容另存為範本。 您必須輸入範本的標籤和內部名稱。 範本儲存在&#x200B;**[!UICONTROL Resources > Templates > Content templates]**&#x200B;節點中。

  ![儲存為範本對話方塊，並包含標籤、內部名稱和資料夾欄位](assets/dce_popup_savetemplate.png)

  儲存後，範本即可使用，並可在建立新內容時選取。

  ![電子郵件傳送HTML內容索引標籤，內容範本中有已儲存的Music &amp; Arts範本](assets/dce_create_fromtemplate.png)

* **頁面屬性**&#x200B;圖示可讓您選取HTML頁面頂端的內容資訊。

  ![頁面對話方塊的屬性，包含HTML頁面標頭的「標題」、「關鍵字」和「說明」欄位](assets/dce_popup_headerhtml.png)

  >[!NOTE]
  >
  >此資訊對應至頁面上的&#x200B;**`<title>`**&#x200B;和&#x200B;**`<meta>`** HTML標籤。
  >
  >關鍵字必須以逗號分隔。

## 區塊選項 {#block-options}

編輯器右側的區段會將主要選項分組，讓您根據內容採取行動。 若要顯示這些選項，您必須選取區塊：這些選項的性質取決於選取的區塊。

![編輯器的右側區段，包含[區塊]選項：[可見度]條件、[框線]和[背景]色彩](assets/dce_right_section.png)

您可以：

* 決定一或多個區塊的顯示，請參閱[定義可見性條件](editing-content.md#defining-a-visibility-condition)，
* 定義邊框和框架，請參閱[新增邊框和背景](editing-content.md#adding-a-border-and-background)，
* 定義影像屬性（大小、標題），請參閱[編輯影像屬性](editing-content.md#editing-image-properties)，
* 將資料庫連結至表單元素（輸入區域、核取方塊），請參閱[變更表格的資料屬性](editing-content.md#changing-the-data-properties-for-a-form)，
* 將表單的一部分設為必要，請參閱[變更表單的資料屬性](editing-content.md#changing-the-data-properties-for-a-form)，
* 定義按鈕的動作，請參閱[新增動作至按鈕](editing-content.md#adding-an-action-to-a-button)。

## 內容工具列 {#content-toolbar}

工具列是DCE介面的&#x200B;**快顯專案**，會根據選取的區塊呈現不同的功能。

>[!CAUTION]
>
>特定工具列功能可讓您設定 HTML 內容的格式。 但是，如果頁面包含CSS樣式表，則樣式表中的&#x200B;**指示**&#x200B;可能會證明其優先順序為&#x200B;**高於**，高於工具列指定的指示。
