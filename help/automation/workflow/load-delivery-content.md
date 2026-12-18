---
product: campaign
title: 載入傳遞內容
description: 正在載入傳遞內容
feature: Workflows
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 08febcbc-1703-4d36-89e1-32c903618084
TQID: 'https://experienceleague.adobe.com/iTopl-qZwqJdSMV-ZiJ3ymveNdCsAb8IR-SXQmt9VhI'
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
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '414'
ht-degree: 2%
---
# 載入傳遞內容{#loading-delivery-content}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何定義外部帳戶、從S3、FTP或SFTP伺服器下載HTML檔案，以及載入傳遞活動指令碼，以便您可以輕鬆將此內容載入到Adobe Campaign傳遞中。

>[!ENDSHADEBOX]

如果您的傳送內容位於Amazon S3、FTP或SFTP伺服器上的HTML檔案中，可以輕鬆將此內容載入到Adobe Campaign傳送中。

操作步驟：

1. 如果您尚未定義Adobe Campaign與託管內容檔案的(S) FTP伺服器之間的連線，請在&#x200B;**[!UICONTROL Administration]** > **[!UICONTROL Platform]** > **[!UICONTROL External Accounts]**&#x200B;中建立新的S3、FTP或SFTP外部帳戶。 在此外部帳戶中指定用來建立與S3或(S) FTP伺服器連線的位址和認證。

   以下是S3外部帳戶的範例：

   ![已填入AWS S3型別、伺服器、AWS存取金鑰ID和機密存取金鑰欄位的外部帳戶建立表單](assets/delivery_loadcontent_filetransfertexamples3.png)

1. 建立新的工作流程，例如，從&#x200B;**[!UICONTROL Profiles and Targets]** > **[!UICONTROL Jobs]** > **[!UICONTROL Targeting workflows]**。
1. 將&#x200B;**[!UICONTROL File transfer]**&#x200B;活動新增至您的工作流程，並透過指定進行設定

   * 用來連線至S3或(S) FTP伺服器的外部帳戶。
   * S3或(S) FTP伺服器上的檔案路徑。

   ![檔案傳輸活動設定為[檔案下載]，使用外部帳戶和伺服器資料夾路徑指向HTML檔案](assets/delivery_loadcontent_filetransfertexample.png)

1. 新增&#x200B;**[!UICONTROL Delivery]**&#x200B;活動並將其連線到&#x200B;**[!UICONTROL File transfer]**&#x200B;活動的出站轉變。 請依照以下步驟設定：

   * 傳送：根據您的需求，可以是系統中已建立的特定傳送，或根據現有範本的新傳送。
   * 收件者：在此範例中，將視為在傳送本身中指定目標。
   * 內容：即使內容已匯入上一個活動，請選取&#x200B;**[!UICONTROL Specified in the delivery]**。 由於內容是從遠端伺服器上的檔案直接匯入，因此在工作流程處理時不會有任何識別碼，且無法識別為來自入站事件。
   * 要執行的動作： Select **[!UICONTROL Save]**&#x200B;可儲存傳遞，且執行工作流程後可從&#x200B;**[!UICONTROL Campaign management]** > **[!UICONTROL Deliveries]**&#x200B;存取。

   ![傳遞活動，其中包含來自範本的新傳遞、傳遞和動作中指定的內容儲存](assets/delivery_loadcontent_activityexample.png)

1. 在&#x200B;**[!UICONTROL Delivery]**&#x200B;活動的&#x200B;**[!UICONTROL Script]**&#x200B;索引標籤中，新增下列命令以載入傳遞中匯入檔案的內容：

   ```
   delivery.content.html.source=loadFile(vars.filename)
   ```

   使用命令delivery.content.html.source=loadFile(vars.filename)![&#128279;](assets/delivery_loadcontent_script.png)的傳遞活動的指令碼標籤

1. 儲存並執行工作流程。 已在&#x200B;**[!UICONTROL Campaign management]** > **[!UICONTROL Deliveries]**&#x200B;下建立包含載入內容的新傳遞。

