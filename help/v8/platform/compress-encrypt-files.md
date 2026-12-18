---
product: campaign
title: 壓縮及加密檔案
description: 瞭解如何壓縮及加密匯出的檔案，以及解壓縮和解密Campaign工作流程中的匯入檔案
feature: Data Management, Encryption
version: Campaign v8, Campaign Classic v7
audience: platform
content-type: reference
topic-tags: importing-and-exporting-data
exl-id: 4596638c-d75a-4e07-a2d8-5befcaad3430
TQID: 'https://experienceleague.adobe.com/mnkVYu3ibG6yFi1Zd5q1b1-CnzdheG8xvmM8q92-8vQ'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: afa4204e-6d08-4e29-bc35-26aafb656d48
    internal-label: Profiles and audiences
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
  - id: a7760dfc-5c44-4d77-bb68-c50b1e265c93
    internal-label: Security and privacy
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: f529d0bd-1401-4c88-9833-43228cc1d40f
    internal-label: Profiles
  - id: d6330382-c886-4f7a-a4f7-74e3f36c0d9c
    internal-label: Audiences
  - id: f5293531-9312-4099-bfa3-9e67df6a8750
    internal-label: Query Editor
  - id: efa38731-2723-4334-8d8b-a778af834835
    internal-label: Access management
  - id: d0dbac2b-cbd2-42b3-956e-60af02966728
    internal-label: Encryption
topic_v2:
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1281'
ht-degree: 7%
---

# 壓縮及加密檔案 {#compress-and-encrypt-files}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何在匯出前壓縮或加密檔案，並在匯入前解壓縮或解密，以便您可以將加密檔案中的資料匯出至SFTP伺服器，並匯入外部系統中加密的資料。

>[!ENDSHADEBOX]

Adobe Campaign可讓您匯出壓縮或加密的檔案，以及匯入壓縮或加密的檔案。 匯出檔案時，您可以套用後續處理至檔案，或在載入檔案之前進行前置處理。

## 先決條件 {#prerequisites}

若要壓縮、解壓縮、加密或解密檔案：

1. 使用[控制面板](https://experienceleague.adobe.com/docs/control-panel/using/instances-settings/gpg-keys-management.html?lang=zh-Hant){target="_blank"}管理您的GPG金鑰：

   * 若要&#x200B;**加密**&#x200B;匯出的資料，請為您的執行個體安裝GPG金鑰組。 [了解更多](https://experienceleague.adobe.com/docs/control-panel/using/instances-settings/gpg-keys-management.html?lang=zh-Hant#encrypting-data){target="_blank"}
   * 若要&#x200B;**解密**&#x200B;匯入的資料，請產生公開/私密金鑰組。 [了解更多](https://experienceleague.adobe.com/docs/control-panel/using/instances-settings/gpg-keys-management.html?lang=zh-Hant#decrypting-data){target="_blank"}

   >[!NOTE]
   >
   >控制面板僅供管理員使用者存取。 授予使用者管理員存取權限的步驟已詳載於[本頁](https://experienceleague.adobe.com/docs/control-panel/using/discover-control-panel/managing-permissions.html?lang=zh-Hant#discover-control-panel){target="_blank"}中。 [進一步瞭解「控制面板」](https://experienceleague.adobe.com/docs/control-panel/using/discover-control-panel/key-features.html?lang=zh-Hant){target="_blank"}。

1. 請連絡[Adobe客戶服務](https://helpx.adobe.com/tw/enterprise/admin-guide.html/enterprise/using/support-for-experience-cloud.ug.html){target="_blank"}，在伺服器上安裝必要的公用程式（例如GPG或GZIP）。

## 匯出前先壓縮或加密檔案 {#zipping-or-encrypting-a-file}

Adobe Campaign可讓您匯出壓縮或加密的檔案。 透過&#x200B;**[!UICONTROL Data extraction (file)]**&#x200B;活動定義匯出時，您可以將後處理定義為zip或加密檔案。

然後，您可以在活動的&#x200B;**[!UICONTROL Script]**&#x200B;索引標籤或&#x200B;**[!UICONTROL JavaScript code]**&#x200B;活動中使用命令或程式碼。 以下的使用案例中提供範例。

**相關主題：**

* [匯入前先解壓縮或解密檔案](#unzipping-or-decrypting-a-file-before-processing)
* [資料擷取（檔案）活動](https://experienceleague.adobe.com/docs/campaign/automation/workflows/wf-activities/action-activities/extraction-file.html?lang=zh-Hant){target="_blank"}

### 使用案例：使用安裝於控制面板的金鑰加密及匯出資料 {#use-case-gpg-encrypt}

在此使用案例中，我們將建立工作流程，以使用安裝於控制面板的金鑰加密及匯出資料。

![](assets/how-to-video.png) [在影片中探索此功能](#video-encrypt)

執行此使用案例的步驟如下：

1. 使用GPG公用程式產生GPG金鑰組（公用/私用），然後將公用金鑰安裝至「控制面板」。 詳細步驟可在[控制面板檔案](https://experienceleague.adobe.com/docs/control-panel/using/instances-settings/gpg-keys-management.html?lang=zh-Hant#encrypting-data)中取得。

1. 在Campaign中，建立工作流程以匯出資料，並使用已透過「控制面板」安裝的私密金鑰進行加密。 為此，我們將建立工作流程，如下所示：

   ![](assets/gpg-workflow-encrypt.png)

   * **[!UICONTROL Query]**&#x200B;活動：在此範例中，我們要執行查詢，以定位要匯出之資料庫中的資料。
   * **[!UICONTROL Data extraction (file)]**&#x200B;活動：將資料擷取到檔案中。
   * **[!UICONTROL JavaScript code]**&#x200B;活動：加密要擷取的資料。
   * **[!UICONTROL File transfer]**&#x200B;活動：將資料傳送至外部來源（在此範例中為SFTP伺服器）。

1. 設定&#x200B;**[!UICONTROL Query]**&#x200B;活動，從資料庫中鎖定所需的資料。 請參閱[Campaign v8檔案](https://experienceleague.adobe.com/docs/campaign/automation/workflows/wf-activities/targeting-activities/query.html?lang=zh-Hant){target="_blank"}。

1. 開啟&#x200B;**[!UICONTROL Data extraction (file)]**&#x200B;活動，然後根據您的需求進行設定。 有關如何設定活動的全域概念可在[Campaign v8檔案](https://experienceleague.adobe.com/docs/campaign/automation/workflows/wf-activities/action-activities/extraction-file.html?lang=zh-Hant){target="_blank"}中取得。

   ![](assets/gpg-data-extraction.png)

1. 開啟&#x200B;**[!UICONTROL JavaScript code]**&#x200B;活動，然後複製並貼上下列命令以加密要擷取的資料。

   >[!IMPORTANT]
   >
   >請確定您將命令中的&#x200B;**指紋**&#x200B;值取代為控制面板上安裝的公開金鑰指紋。

   ```
   var cmd='gpg ';
   cmd += ' --trust-model always';
   cmd += ' --batch --yes';
   cmd += ' --recipient fingerprint';
   cmd += ' --encrypt --output ' + vars.filename + '.gpg ' + vars.filename;
   execCommand(cmd,true);
   vars.filename=vars.filename + '.gpg'
   ```

   ![](assets/gpg-script.png)

1. 開啟&#x200B;**[!UICONTROL File transfer]**&#x200B;活動，然後指定您要傳送檔案的SFTP伺服器。 有關如何設定活動的全域概念可在[Campaign v8檔案](https://experienceleague.adobe.com/docs/campaign/automation/workflows/wf-activities/event-activities/file-transfer.html?lang=zh-Hant){target="_blank"}中取得。

   ![](assets/gpg-file-transfer.png)

1. 您現在可以執行工作流程。 一旦執行後，查詢的資料目標將會匯出至SFTP伺服器加密的.gpg檔案中。

### 教學課程影片 {#video-encrypt}

本影片說明如何使用GPG金鑰加密資料。

>[!VIDEO](https://video.tv.adobe.com/v/36399?quality=12)

## 匯入前先解壓縮或解密檔案 {#unzipping-or-decrypting-a-file-before-processing}

Adobe Campaign可讓您匯入壓縮或加密的檔案。 在[資料載入（檔案）](https://experienceleague.adobe.com/docs/campaign/automation/workflows/wf-activities/action-activities/data-loading-file.html?lang=zh-Hant){target="_blank"})活動中讀取檔案之前，您可以定義解壓縮或解密檔案的預先處理。

>[!IMPORTANT]
>
>無法解壓縮大於4Gb的壓縮檔。

接著，您即可在工作流程中使用所需的前置處理命令：

1. 在您的工作流程中新增及設定&#x200B;**[!UICONTROL File transfer]**&#x200B;活動。
1. 新增&#x200B;**[!UICONTROL Data loading (file)]**&#x200B;活動並定義檔案格式。
1. 核取 **[!UICONTROL Pre-process the file]** 選項。
1. Select您要套用的前置處理命令。
1. 新增其他活動以管理來自檔案的資料。
1. 儲存並執行您的工作流程。

以下的使用案例中提供範例。

**相關主題：**

* [資料載入（檔案）活動](https://experienceleague.adobe.com/docs/campaign/automation/workflows/wf-activities/action-activities/data-loading-file.html?lang=zh-Hant){target="_blank"}。
* [匯出前先壓縮或加密檔案](#zipping-or-encrypting-a-file)

### 使用案例：匯入使用控制面板產生的金鑰加密的資料 {#use-case-gpg-decrypt}

在此使用案例中，我們將建置工作流程，以使用在「控制面板」中產生的金鑰，匯入已在外部系統中加密的資料。

![](assets/how-to-video.png) [在影片中探索此功能](#video-decrypt)

執行此使用案例的步驟如下：

1. 使用「控制面板」產生金鑰組（公用/私用）。 詳細步驟可在[控制面板檔案](https://experienceleague.adobe.com/docs/control-panel/using/instances-settings/gpg-keys-management.html?lang=zh-Hant#decrypting-data)中取得。

   * 公開金鑰將與外部系統共用，外部系統將使用公開金鑰來加密要傳送至Campaign的資料。
   * Campaign將使用私密金鑰來解密傳入的加密資料。

   ![](assets/gpg_generate.png)

1. 在外部系統中，使用從「控制面板」下載的公開金鑰，將資料加密並匯入Campaign。

1. 在Campaign中，建立工作流程以匯入加密資料，並使用已透過「控制面板」安裝的私密金鑰加以解密。 為此，我們將建立工作流程，如下所示：

   ![](assets/gpg_import_workflow.png)

   * **[!UICONTROL File transfer]**&#x200B;活動：將檔案從外部來源傳輸至Campaign。 在此範例中，我們要從SFTP伺服器傳輸檔案。
   * **[!UICONTROL Data loading (file)]**&#x200B;活動：將檔案中的資料載入資料庫，並使用在「控制面板」中產生的私密金鑰加以解密。

1. 開啟&#x200B;**[!UICONTROL File transfer]**&#x200B;活動，然後指定您要匯入加密.gpg檔案的外部帳戶。

   ![](assets/gpg_key_transfer.png)

   有關如何設定活動的全域概念可在[Campaign v8檔案](https://experienceleague.adobe.com/docs/campaign/automation/workflows/wf-activities/event-activities/file-transfer.html?lang=zh-Hant){target="_blank"}中取得。


1. 開啟&#x200B;**[!UICONTROL Data loading (file)]**&#x200B;活動，然後根據您的需求進行設定。 有關如何設定活動的全域概念可在[Campaign v8檔案](https://experienceleague.adobe.com/docs/campaign/automation/workflows/wf-activities/action-activities/data-loading-file.html?lang=zh-Hant){target="_blank"}中取得。

   為活動新增前置處理階段，以便解密傳入的資料。 若要這麼做，請選取&#x200B;**[!UICONTROL Pre-process the file]**&#x200B;選項，然後從&#x200B;**[!UICONTROL Command]**&#x200B;下拉式清單中選取&#x200B;**[!UICONTROL Decrypt]**：

   ![](assets/gpg_load.png)

   >[!NOTE]
   >
   >如需變更可用命令，您可以聯絡[Adobe客戶服務](https://helpx.adobe.com/tw/enterprise/admin-guide.html/enterprise/using/support-for-experience-cloud.ug.html)以調整preProcessCommand設定。

1. 按一下&#x200B;**[!UICONTROL OK]**&#x200B;以確認活動設定。

1. 您現在可以執行工作流程。 執行之後，您可以在工作流程記錄檔中籤入已執行解密，且檔案中的資料已匯入。

   ![](assets/gpg_run.png)

### 教學課程影片 {#video-decrypt}

本影片說明如何使用GPG金鑰來解密資料。

>[!VIDEO](https://video.tv.adobe.com/v/36482?quality=12)
