---
product: campaign
title: 附加檔案
description: 附加檔案
feature: Email
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 27d13642-2971-466b-818d-39328c198b14
TQID: 'https://experienceleague.adobe.com/4GMBlA0-rTnn8kBciPmJLozcPU1qmwM9-5sTFhxkua4'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: 50d1fd2e-0fc9-5627-bbc9-02dbc9d15e08
    internal-label: Email
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1321'
ht-degree: 3%
---
# 將檔案附加到電子郵件{#attaching-files}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何遵循附件護欄、附加本機檔案及建立計算的附件，以便您為每個收件者個人化附件內容。

>[!ENDSHADEBOX]

## 關於電子郵件附件 {#about-email-attachments}

您可以將一或多個檔案附加至電子郵件傳遞。

>[!NOTE]
>
>為避免出現效能問題，建議每封電子郵件不要包含多個附件。 您可以從Campaign選項清單設定建議的臨界值。 請參閱[Campaign Classic檔案](https://experienceleague.adobe.com/docs/campaign-classic/using/installing-campaign-classic/appendices/configuring-campaign-options.html?lang=zh-Hant#delivery)。

有兩種可能的情況：

* Select檔案並將其附加至傳送的原樣。
* 為每位收件者個人化附件內容。 在此情況下，您需要建立&#x200B;**計算的附件**：根據收件者，會在每封郵件傳遞時計算附件的名稱。 如果您有&#x200B;**可變數位列印**&#x200B;選項，內容也可以在傳遞時個人化並轉換為PDF格式。

>[!NOTE]
>
>這類設定通常會在傳遞範本中執行。 如需關於此項目的詳細資訊，請參閱此[頁面](../send/create-templates.md)。

## 護欄 {#attachments-guardrails}

為避免效能問題，電子郵件中包含的影像不能超過100 KB。 預設設定的此限制可以從`NmsDelivery_MaxDownloadedImageSize`選項變更。 不過，Adobe強烈建議您在電子郵件傳送中避免大型影像。

Adobe也建議限制附加檔案的大小和數量。 依預設，您只能新增一個檔案作為電子郵件的附件。 此臨界值可從`NmsDelivery_MaxRecommendedAttachments`選項設定。

在[Campaign Classic檔案](https://experienceleague.adobe.com/docs/campaign-classic/using/installing-campaign-classic/appendices/configuring-campaign-options.html?lang=zh-Hant#delivery)的Campaign選項清單中瞭解更多。

## 附加本機檔案 {#attaching-a-local-file}

若要將本機檔案附加至傳遞，請遵循下列步驟。

>[!NOTE]
>
>您可以將多個檔案附加至傳遞。 附件可以是任何格式，包括壓縮格式。

1. 按一下&#x200B;**[!UICONTROL Attachments]**&#x200B;連結。
1. 按一下 **[!UICONTROL Add]** 按鈕。
1. 按一下&#x200B;**[!UICONTROL File...]**&#x200B;以選取要附加至傳遞的檔案。

   ![編輯附加檔案對話方塊，其中開啟[新增]功能表並選取[檔案]，以將檔案附加至電子郵件傳遞](assets/s_ncs_user_wizard_email_attachement.png)

您也可以直接將檔案拖放至傳遞&#x200B;**[!UICONTROL Attachments]**&#x200B;欄位，或使用傳遞助理工具列的&#x200B;**[!UICONTROL Attach]**&#x200B;圖示，

在傳遞助理工具列中電子郵件引數區段旁的![附加圖示](assets/s_ncs_user_wizard_add_file_ico.png)

選取檔案後，會立即將其上傳至伺服器，以便在傳送時可用。 它列在&#x200B;**[!UICONTROL Attachments]**&#x200B;欄位中。

![已上傳檔案的電子郵件引數列在附件欄位](assets/s_ncs_user_wizard_email_attachement_e.png)

## 建立計算附件 {#creating-a-calculated-attachment}

當您建立已計算的附件時，可在分析或傳遞每封郵件期間計算附件的名稱，並可視收件者而定。 您也可以將其個人化並轉換至PDF。

![編輯附加檔案對話方塊，其中已開啟[新增]功能表並選取[計算的附件]](assets/s_ncs_user_wizard_attachment.png)

若要建立個人化附件，請遵循下列步驟：

1. 按一下&#x200B;**[!UICONTROL Attachments]**&#x200B;連結。
1. 按一下&#x200B;**[!UICONTROL Add]**&#x200B;按鈕，然後選取&#x200B;**[!UICONTROL Calculated attachment]**。
1. 從&#x200B;**[!UICONTROL Type]**&#x200B;下拉式清單中Select計算型別：

![附件定義對話方塊，其中的[型別]下拉式清單顯示四個已計算的附件選項](assets/s_ncs_user_wizard_email01_136.png)

可以使用以下選項：

* 建立傳遞範本時指定了&#x200B;**檔案名稱**
* **檔案的內容已個人化，並在每則訊息傳遞期間轉換至PDF**
* **檔案名稱是在傳遞分析期間計算的（它不能依賴收件者設定檔）**
* **檔案名稱是在每個收件者的傳遞時計算的（可以取決於收件者）**

### 附加本機檔案 {#attach-a-local-file}

如果附件是本機檔案，請選取選項： **[!UICONTROL File name is specified when creating the delivery template]**。 檔案會在本機選取並上傳至伺服器。 請遵循以下步驟：

1. 在&#x200B;**[!UICONTROL Local file]**&#x200B;欄位中Select要上傳的檔案。
1. 必要時指定標籤。 在傳訊系統中檢視時，標籤會取代檔案名稱。 如果未指定任何專案，預設會使用檔案名稱。

   ![附件定義[一般]索引標籤，包含[型別]、[標籤]和[本機檔案]欄位，以及伺服器上的[上傳檔案]選項](assets/s_ncs_user_wizard_email_calc_attachement_02.png)

1. 必要時，請選取&#x200B;**[!UICONTROL Upload file on the server]**，然後按一下&#x200B;**[!UICONTROL Update on server]**&#x200B;以開始傳輸。

   ![上傳進度視窗列出記錄訊息，並在100%](assets/s_ncs_user_wizard_email_calc_attachement_01.png)顯示檔案傳輸至伺服器

然後，伺服器上便可使用檔案，將其附加至從此範本建立的不同傳送。

### 附加個人化訊息 {#attach-a-personalized-message}

選項&#x200B;**[!UICONTROL The file content is personalized and converted into PDF format at the time of delivery for each message]**&#x200B;可讓您選取包含個人化欄位的檔案，例如預期收件者的姓氏和名字。

![包含PDF附件之收件者名字與姓氏個人化欄位的Word處理器檔案](assets/s_ncs_user_wizard_email_calc_attachement_06.png)

對於此類附件，請套用下列設定步驟：

1. Select要上傳的檔案。
1. 必要時指定標籤。
1. Select **[!UICONTROL Upload file on the server]**，然後按一下&#x200B;**[!UICONTROL Update on server]**&#x200B;開始傳輸。
1. 您可以顯示預覽。 若要這麼做，請選取收件者。

   ![附件定義對話方塊，預覽從預覽清單選取之收件者的個人化PDF](assets/s_ncs_user_wizard_email_calc_attachement_07.png)

1. 分析您的傳遞，然後開始進行。

   每位收件者都會收到附加至傳遞的個人化PDF。

   ![已收到包含個人化PDF附件的電子郵件，已開啟以在問候語中顯示收件者名稱](assets/s_ncs_user_wizard_email_calc_attachement_08.png)



### 附加計算檔案 {#attach-a-calculated-file}

您可以在準備傳遞期間計算附件名稱。 若要這麼做，請選取選項&#x200B;**[!UICONTROL The file name is calculated during delivery analysis (it cannot depend on the recipient)]**。

>[!NOTE]
>
>只有在外部程式或工作流程傳送傳遞時，才會使用此選項。

1. 指定您要套用至附件的標籤。
1. 在定義視窗中指定檔案的存取路徑及其確切名稱。

   >[!IMPORTANT]
   >
   >伺服器上必須有檔案。

   ![在傳遞分析期間使用指令碼計算檔案路徑和名稱（包括日期）的附件定義](assets/s_ncs_user_wizard_email_calc_attachement_04.png)

1. 分析，然後開始您的傳遞。

   可以在分析記錄檔中看到檔案名稱計算。

   ![傳遞分析記錄，其行顯示反白顯示的計算附件檔案名稱結果](assets/s_ncs_user_wizard_email_calc_attachement_05.png)

### 附加個人化檔案 {#attach-a-personalized-file}

選取附件時，您可以選擇選項&#x200B;**[!UICONTROL The file name is calculated during delivery for each recipient (it can depend on the recipient)]**。 然後，您可以使用要傳送的檔案名稱來對應收件者個人化資料。

>[!NOTE]
>
>只有在外部程式或工作流程傳送傳遞時，才會使用此選項。

1. 指定您要套用至附件的標籤。
1. 在定義視窗中指定檔案的存取路徑及其確切名稱。 如果檔案名稱已個人化，您可以使用相關值的個人化欄位。

   ![使用檔案路徑中收件者姓氏的附件定義，為每個收件者挑選不同的檔案](assets/s_ncs_user_wizard_email_calc_attachement_010.png)

   >[!IMPORTANT]
   >
   >伺服器上必須有檔案。

1. 分析，然後開始您的傳遞。

   在以下範例中，附加檔案是根據名稱選擇的，其定義使用合併欄位。

   ![已收到一個附加檔案的電子郵件，其名稱是從收件者姓氏建置的](assets/s_ncs_user_wizard_email_calc_attachement_011.png)

### 附件設定 {#attachment-settings}

對於前兩個選項，您可以選取適當的選項來選擇&#x200B;**[!UICONTROL Upload file on the server]**。 **[!UICONTROL Update the file on the server]**&#x200B;連結可讓您開始上傳。

![附件定義[一般]索引標籤，其中上載檔案在選取的伺服器上，更新在伺服器上](assets/s_ncs_user_wizard_email01_137.png)

系統會顯示一則訊息，告知您檔案已上傳至伺服器：

![顯示檔案的附件定義已存在於伺服器訊息](assets/s_ncs_user_wizard_email01_1371.png)上

對於檔案的變更，會顯示警告訊息：

![附件定義顯示本機檔案不等於伺服器上的檔案的警告](assets/s_ncs_user_wizard_email01_1372.png)

**[!UICONTROL Advanced]**&#x200B;索引標籤可讓您定義附加檔案的進階選項：

* 您可以定義篩選選項，以避免將附加檔案傳送給所有收件者。 選項&#x200B;**[!UICONTROL Enable filtering of recipients who will receive the attachment]**&#x200B;會啟動用來定義收件者選擇指令碼的輸入欄位，必須在JavaScript中輸入該指令碼。
* 您可以編寫檔案名稱的指令碼，以便進行個人化。

  在視窗中輸入文字，並使用下拉式清單中可用的個人化欄位。 在以下範例中，檔案名稱經過個人化，包含今天的日期和收件者名稱。

  ![進階索引標籤，內含個人化附件檔案名稱的指令碼，以及顯示結果名稱的電子郵件](assets/s_ncs_user_wizard_email_calc_attachement_09.png)
