---
product: campaign
title: 資料載入 (檔案)
description: 進一步瞭解資料載入（檔案）工作流程活動
feature: Workflows, Data Management Activity
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 10351620-115c-4bd8-b216-e5ad6f205ef3
TQID: 'https://experienceleague.adobe.com/XM-wH6gqH3EvqBp0qMShsy76VheGg1w6kul8Ui4f-pc'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: fcb46c0f-76e1-48bc-9dd0-fcf9d97526cf
    internal-label: Workflows
  - id: 97f7b899-98c8-5133-9446-bfaf99a51b9f
    internal-label: Data Management Activity
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1325'
ht-degree: 11%
---
# 資料載入 (檔案){#data-loading-file}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何預先處理檔案、定義檔案格式，以及從收集的檔案更新資料庫，以便您可以直接存取外部資料來源並在Adobe Campaign中使用它。

>[!ENDSHADEBOX]

## 使用 {#use}

**[!UICONTROL Data loading (File)]**&#x200B;活動可讓您直接存取外部資料來源，並在Adobe Campaign中使用它。 事實上，目標定位作業所需的所有資料並不一定都能在Adobe Campaign資料庫中找到：您可以在外部檔案中取得這些資料。

要載入的檔案可由轉變指定，或在此活動執行期間計算。 例如，它可以是受外部資料庫管理之客戶的10種最喜愛產品的清單。

此活動的設定視窗的上方區段可讓您定義檔案格式。 要執行此操作，請使用與要匯入的範例檔案格式相同的範例檔案。 此檔案可儲存在本機或伺服器上。

>[!CAUTION]
>
>僅支援「平面」結構檔案（例如CSV、TXT等）。 不建議使用XML格式。 透過使用者端主控台，您可以載入大小上限為150MB的檔案。 在Web使用者介面中，載入檔案活動的限製為50MB。 [了解更多](https://experienceleague.adobe.com/docs/campaign-web/v8/wf/design-workflows/load-file.html?lang=zh-Hant){target="_blank"}

![使用範例檔案的資料載入（檔案）活動、欄預覽、檔案名稱選項和拒絕管理。](assets/s_advuser_wf_etl_file.png)

您可以定義在檔案匯入期間執行的預先處理程式，例如不必在伺服器上解壓縮檔案（因此可節省解壓縮檔案的空間），而要在檔案處理中包括解壓縮。 Select **[!UICONTROL Pre-process the file]**&#x200B;選項，並從3個選項中選擇一個： **[!UICONTROL None]**、**[!UICONTROL Decompression]** (zcat)或&#x200B;**[!UICONTROL Decrypt]** (gpg)。

![資料載入（檔案），預先處理選取的檔案和命令清單： None、Decompression、Decrypt。](assets/preprocessing-dataloading.png)

>[!IMPORTANT]
>
>無法解壓縮大於4Gb的壓縮檔。

## 定義檔案格式 {#defining-the-file-format}

載入檔案時，會自動偵測欄格式，以及每種資料型別的預設引數。 您可以修改這些預設參數，以指定要套用至資料的特定程式，尤其是當有錯誤或空值時。

若要這麼做，請在&#x200B;**[!UICONTROL Data loading (file)]**&#x200B;活動的主視窗中選取&#x200B;**[!UICONTROL Click here to change the file format...]**。 然後會開啟格式詳細資訊視窗。

![具有一般檔案設定的檔案格式視窗，以及具有資料型別、允許NULL和長度的Columns資料表。](assets/file_loading_columns_format.png)

然後，您可以修改檔案的一般格式以及每欄的格式。

一般檔案格式設定可讓您定義識別欄的方式（檔案編碼、使用的分隔符號等）。

欄格式化可讓您定義每列的值處理：

>[!NOTE]
>
>您可以視需要新增任意數目的欄。 每欄值的最大長度取決於所選的資料型別。

* **[!UICONTROL Ignore column]**：不會在資料載入期間處理此欄。
* **[!UICONTROL Data type]**：指定每欄所需的資料類型。
* **[!UICONTROL Allow NULLs]**：指定如何管理空值。

  * **[!UICONTROL Adobe Campaign default]**：僅為數字欄位產生錯誤，否則插入 NULL 值。
  * **[!UICONTROL Empty value allowed]**：授權空值。 因此插入值 NULL。
  * **[!UICONTROL Always populated]**：如果值為空，則產生錯誤。

* **[!UICONTROL Length]**：指定&#x200B;**字串**&#x200B;資料型別的字元數目上限。
* **[!UICONTROL Format]**：定義時間和日期格式。
* **[!UICONTROL Data transformation]**：定義是否需要在&#x200B;**字串**&#x200B;上套用字元大寫處理程式。

  * **[!UICONTROL None]**：未修改匯入的字串。
  * **[!UICONTROL First letter in upper case]**：字串中每個字詞的第一個字母都以大寫開頭。
  * **[!UICONTROL Upper case]**：字串中的所有字元都是大寫。
  * **[!UICONTROL Lower case]**：字串中的所有字元都是小寫。

* **[!UICONTROL White space management]**：指定字串中是否需要忽略某些空格。 **[!UICONTROL Ignore spaces]**&#x200B;值只允許忽略字串開頭和結尾的空格。
* **[!UICONTROL Error processings]**：會定義發生錯誤時的行為。

  * **[!UICONTROL Ignore the value]**：會忽略值。 會在工作流程執行記錄檔中產生警告。
  * **[!UICONTROL Reject line]**：不會處理整行。
  * **[!UICONTROL Use a default value in case of error]**：以在　**[!UICONTROL Default value]**　欄位中定義的預設值取代造成錯誤的值。
  * **[!UICONTROL Reject the line when there is no remapping value]**：除非已針對錯誤值定義對應（請參閱下方的&#x200B;**[!UICONTROL Mapping]**&#x200B;選項），否則不會處理整行。
  * **[!UICONTROL Use a default value in case the value is not remapped]**：以在&#x200B;**[!UICONTROL Default value]**&#x200B;欄位中定義的預設值取代造成錯誤的值，除非已針對錯誤值定義對應（請參閱下方的&#x200B;**[!UICONTROL Mapping]**&#x200B;選項）。

* **[!UICONTROL Default value]**：根據選取的錯誤處理指定預設值。
* **[!UICONTROL Mapping]**：此欄位僅在欄詳細資料設定（透過按兩下或欄清單右側的選項存取）中可用。 這會在匯入特定值時加以轉換。 例如，您可將　&quot;three&quot;　轉換為　&quot;3&quot;。

## 範例：收集資料並將其載入資料庫 {#example--collecting-data-and-loading-it-in-the-database}

以下範例可讓您每天在伺服器上收集檔案、載入其內容，並根據其中包含的資訊更新資料庫中的資料。 要收集的檔案包含客戶的相關資訊，這些客戶可能已購買（3,000歐元或以下）、要求購買退款，或是未購買任何東西就造訪商店。 根據此資訊，各種程式將套用至它們在資料庫中的設定檔。

![包含檔案收集器、資料載入（檔案）和分割的工作流程，依購買型別導致四個「更新」資料活動。](assets/s_advuser_load_file_sample_0.png)

1. 檔案收集器可讓您根據指定的頻率，復原儲存在目錄中的檔案。

   **[!UICONTROL Directory]**&#x200B;索引標籤包含要復原的檔案資訊。 在我們的範例中，將會復原名稱包含&#39;customers&#39;一字且儲存在伺服器的tmp/Adobe/Data/files目錄中的所有文字格式檔案。

   [檔案收集器](file-collector.md)區段中詳細說明使用&#x200B;**[!UICONTROL File collector]**。

   ![檔案收集器[目錄]索引標籤，其中包含伺服器目錄和客戶文字檔的篩選器。](assets/s_advuser_load_file_sample_1.png)

   **[!UICONTROL Schedule]**&#x200B;索引標籤可讓您排程收集器的執行，也就是指定檢查這些檔案是否存在的頻率。

   我們想要在每個工作日晚上9點觸發收集器。

   ![檔案收集器[排程]索引標籤，其中已檢查計畫執行，且每日9:00 PM觸發程式，再加上[變更]按鈕。](assets/s_advuser_load_file_sample_2.png)

   若要這麼做，請按一下編輯工具右下角的&#x200B;**[!UICONTROL Change...]**&#x200B;按鈕，並設定排程。

   有關詳細資訊，請參閱[排程器](scheduler.md)。

1. 然後設定資料載入（檔案）活動，以指出應如何讀取收集的檔案。 要執行此操作，請選取與要載入的檔案具有相同結構的範例檔案。

   ![資料載入（檔案）活動，包含範例檔案以及事件、lastname、firstname和其他資料行的預覽。](assets/s_advuser_load_file_sample_3.png)

   在此，檔案包含五欄：

   * 第一欄包含與事件一致的程式碼：購買（大於或小於3,000歐元）、一次或多次購買均不購買或退款。
   * 下列四欄包含使用者端的名字、姓氏、電子郵件和帳號。

   要載入之檔案的格式設定與Adobe Campaign中資料匯入期間定義的格式設定一致。

1. 在分割活動中，根據&#x200B;**Event**&#x200B;資料行值，指定要建立的子集。

   「分割」活動在一節中有詳細說明。

   ![分割無購買的子集，使用Edit連結開啟查詢，其中事件欄位被選取為運算式。](assets/s_advuser_load_file_sample_4.png)

   對於每個子集，請在&#x200B;**Event**&#x200B;資料行中指定其中一個值。

   ![子集的運算式Event (Event)等於0的查詢篩選條件。](assets/s_advuser_load_file_sample_5.png)

   因此，**[!UICONTROL Split]**&#x200B;活動將包含下列資訊：

   ![使用子集索引標籤分割活動，以進行3000次以下購買、無購買、回訪和超過3000次購買；未顯示購買。](assets/s_advuser_load_file_sample_6.png)

1. 然後指定針對每種母體型別執行的程式。 在我們的範例中，我們將前往資料庫中的&#x200B;**[!UICONTROL Update the data]**。 若要這麼做，請在分割活動的每個出站轉變的結尾處放置&#x200B;**[!UICONTROL Update data]**&#x200B;活動。

   **[!UICONTROL Update data]**&#x200B;活動在[更新資料](update-data.md)區段中詳細說明。
