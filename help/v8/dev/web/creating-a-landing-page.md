---
product: campaign
title: 設定登陸頁面
description: 設定登陸頁面
feature: Landing Pages
version: Campaign v8, Campaign Classic v7
exl-id: 71c737c2-b0d6-4ae8-a5df-28a08dff82d7
TQID: 'https://experienceleague.adobe.com/-IwRJsJKykm7pbLwdlXjLa1YP3TuJX2zvbrJGd2zLto'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
subfeature_v2:
  - id: f391046b-0cf3-4e76-bd3b-97fe06654506
    internal-label: Web Apps
  - id: ed29abcd-b6a8-4d4b-ab8b-b7e746973281
    internal-label: Web Forms
  - id: d7be2b01-dc9c-40f7-aace-a151707504ed
    internal-label: Landing pages
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1082'
ht-degree: 1%
---
# 設定登陸頁面{#creating-a-landing-page}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何在Adobe Campaign主控台中建立登入頁面Web應用程式、載入HTML範本、連結表單欄位至資料庫欄位，以及發佈內容，以便您儲存所提供的資訊。

>[!ENDSHADEBOX]

>[!NOTE]
>
>針對最常見的使用案例，請在Campaign網頁使用者介面中建立您的登入頁面，以便您輕鬆設計及發佈。 如本節所述，在使用者端主控台中建立的登入頁面可提供更多設定，並涵蓋更進階的使用案例。
>
>[進一步瞭解Campaign網頁使用者介面的登入頁面](https://experienceleague.adobe.com/zh-hant/docs/campaign-web/v8/landing-pages/get-started-lp){target="_blank"}



## 關於建立登入頁面 {#about-landing-pages-creation}

此使用案例顯示如何使用數位編輯器從Adobe Campaign主控台建立登入頁面。

開始在Adobe Campaign中設定登入頁面之前，請確定您有&#x200B;**一或多個範本**&#x200B;可代表HTML頁面。

此使用案例的主要目的，是使用DCE中的函式，將登入頁面表單欄位對應至Adobe Campaign中的內部欄位。

## 建立登入頁面 {#creating-the-landing-page}

若要建立新的登入頁面型別Web應用程式，請使用下列步驟：

1. 前往&#x200B;**[!UICONTROL Campaigns]**&#x200B;標籤，按一下&#x200B;**[!UICONTROL Web application]**&#x200B;連結，然後按一下&#x200B;**[!UICONTROL Create]**&#x200B;按鈕。
1. Select **[!UICONTROL New landing page]**&#x200B;範本並輸入標籤，然後按一下&#x200B;**[!UICONTROL Save]**。

   ![新增Web應用程式對話方塊，其中包含新登入頁面範本、標籤和Web應用程式資料夾](assets/dce_uc1_newlandingpage.png)

1. 按一下「**[!UICONTROL Edit]**」標籤。
1. 刪除&#x200B;**結束**&#x200B;活動。
1. 在&#x200B;**[!UICONTROL Storage]**&#x200B;活動後新增&#x200B;**[!UICONTROL Page]**&#x200B;活動。
1. 編輯&#x200B;**頁面2**&#x200B;活動，然後在&#x200B;**[!UICONTROL Properties]**&#x200B;索引標籤中取消勾選&#x200B;**[!UICONTROL Activate outbound transitions]**&#x200B;選項。

   ![名稱為「頁面2」的「頁面活動屬性」索引標籤，「啟用出站轉變」已清除](assets/dce_uc1_transition.png)

1. 儲存變更。

接著，您會取得下列順序：

![網頁應用程式流程：預先載入、頁面、儲存和頁面2活動依序連線](assets/dce_uc1_edition_activity.png)

>[!NOTE]
>
>如需建立Web應用程式的詳細資訊，請參閱[建立新的Web應用程式](creating-a-new-web-application.md)。

## 步驟1 — 選取和載入範本 {#step-1---selecting-and-loading-templates}

在本節中，我們將瞭解如何為網頁應用程式的每個頁面&#x200B;**匯入HTML內容**。

範本必須包含：

* **HTML**&#x200B;檔案（必要）
* 一或多個&#x200B;**CSS**&#x200B;檔案（選擇性）
* 一或多個&#x200B;**影像** （選擇性）

若要在第一頁載入範本，請套用下列步驟：

1. 開啟網頁應用程式的前&#x200B;**[!UICONTROL Page]**&#x200B;個活動。
1. Select **[!UICONTROL From a file]**&#x200B;以擷取您的內容範本。

   ![選擇內容對話方塊列出範本：從檔案、連絡人、詳細點進、點進和贏取](assets/dce_uc1_selectmodel.png)

1. Select要使用的HTML檔案。
1. 按一下&#x200B;**開啟**&#x200B;開始匯入。

   在載入期間，會顯示共用檔案的清單。 匯入系統會檢查所有連結至選定HTML的檔案是否都存在（CSS、影像等）。

   匯入完成後，按一下&#x200B;**[!UICONTROL Close]**&#x200B;按鈕。

   ![發佈已上傳CSS、影像和指令碼檔案的資源記錄，結尾為100%成功訊息](assets/dce_uc1_import.png)

   >[!CAUTION]
   >
   >您必須等到收到下列訊息後再關閉： **[!UICONTROL The external resources have been successfully published]** 。

1. 按一下「**[!UICONTROL Properties]**」標籤。
1. 為每個頁面輸入&#x200B;**標籤** （例如：頁面1=收集，頁面2=感謝您）。

   ![已選取標籤「集合」和「啟用外站轉變」的「頁面活動屬性」索引標籤](assets/dce_uc1_pagelabel.png)

請針對Web應用程式中插入的每個頁面套用這些步驟。

>[!CAUTION]
>
>**DCE會針對載入的HTML頁面執行JavaScript程式碼。** HTML範本中的JavaScript錯誤，可能會顯示在Adobe Campaign介面中。 這些錯誤與編輯器無關。 若要檢查匯入的檔案中是否沒有錯誤，建議您在將檔案匯入DCE之前，先在網頁瀏覽器中測試它們。

## 步驟2 — 設定內容 {#step-2---configuring-the-content}

在本節中，我們將調整匯入的內容，並將資料庫的欄位連結至網頁的形式。 先前建立的Web應用程式為：

![具有預先載入、集合、儲存和感謝活動的網頁應用程式流程，依序連線](assets/dce_uc1_lp_enchainement.png)

### 修改內容 {#modifying-content}

讓我們從變更頁面的顏色開始。 操作步驟：

1. 開啟&#x200B;**[!UICONTROL Collection]**&#x200B;頁面。
1. 按一下背景。
1. 按一下右側的&#x200B;**背景顏色**。
1. Select為新的背景顏色。
1. 按一下&#x200B;**確定**&#x200B;以確認變更。

   ![頁面編輯器使用檢色器對話方塊，變更選取的超文字連結按鈕的背景顏色](assets/dce_uc1_changecolor.png)

1. 套用這些相同的程式以變更按鈕的顏色

   ![產生的登錄檔單頁面，包含FirstName、電子郵件、電話和位址列位，以及重新錄製的SEND IT按鈕](assets/dce_uc1_finalcolor.png)

### 連結表單欄位 {#linking-form-fields}

我們將連結頁面中的欄位與資料庫中的欄位，以儲存提供的資訊。

1. Select表單欄位。
1. 編輯編輯器右側的&#x200B;**[!UICONTROL Field]**&#x200B;區段。
1. Select您要連結至所選欄位的資料庫欄位。

   ![選取名字的收件者對話方塊欄位，以將輸入區域對應到資料庫欄位](assets/dce_uc1_mapping.png)

1. 對頁面上的每個欄位重複此程式。

您可以將欄位設為必要欄位：例如，按一下&#x200B;**[!UICONTROL Email]**&#x200B;欄位，然後啟用&#x200B;**必要欄位**&#x200B;選項。

![表單資料區段](assets/dce_uc1_fieldmandatory.png)中強制選項設為「是」的頁面編輯器輸入區域設定

### 建立下一頁的連結 {#creating-a-link-to-the-next-page}

此步驟為必要步驟，因為它可讓Web應用程式決定後續步驟的順序：將收集的資料儲存在資料庫中，然後顯示下一頁（**感謝您**&#x200B;頁）。

1. Select **[!UICONTROL Collection]**&#x200B;頁面的&#x200B;**[!UICONTROL Send it!]**&#x200B;按鈕。
1. 按一下&#x200B;**[!UICONTROL Action]**&#x200B;下拉式功能表。
1. Select **[!UICONTROL Next page]**&#x200B;動作。

   ![超文字連結設定，其中的「動作」下拉式清單已開啟，且已選取「下一頁」](assets/dce_uc1_actionbouton.png)

### 插入個人化欄位 {#inserting-a-personalization-field}

此步驟可讓您個人化「感謝您」頁面。 操作步驟：

1. 開啟&#x200B;**[!UICONTROL Thank you]**&#x200B;頁面。
1. 將游標放在您要插入收件者名字的文字區域中。
1. 工具列&#x200B;**[!UICONTROL Insert]**&#x200B;功能表中的Select **[!UICONTROL Personalization field]**。
1. Select的名字。

   ![已選取Personalization欄位且在[插入專案]對話方塊中選取名字欄位的[插入]功能表](assets/dce_uc1_persochamp.png)

編輯器中的個人化欄位有黃色背景。

![使用以黃色反白顯示名字個人化欄位的「感謝您」頁面標題](assets/dce_uc1_edit_champperso.png)

## 步驟3 — 發佈內容 {#step-3---publishing-content}

內容會從網頁應用程式儀表板發佈。 按一下&#x200B;**[!UICONTROL Publish]**&#x200B;按鈕以執行。

![具有[發佈]按鈕的Web應用程式儀表板，以及必須發佈應用程式的訊息](assets/dce_uc1_pub_dashboard.png)

發佈期間會顯示記錄。 發佈系統會分析在網頁應用程式中找到的所有內容

![Web應用程式發佈記錄檔的結尾是[處理完成] （有警告）和[關閉]按鈕](assets/dce_uc1_pub_dashboard_journal.png)

>[!NOTE]
>
>在發佈記錄檔中，警告和錯誤會依活動排序。

此表單現已可用：其URL可在應用程式控制面板中存取，並可傳送給收件者。
