---
title: Campaign外部帳戶
description: 設定外部帳戶，將Campaign連線至外部系統，例如POP3、FDA資料庫、CRM、儲存空間和Adobe解決方案。
feature: Application Settings, External Account
role: Admin
level: Beginner, Intermediate, Experienced
exl-id: 9634b576-2854-4ea9-ba0d-8efaab2c4aee
TQID: 'https://experienceleague.adobe.com/15Nn-l031JWcYJAEooiP6ZN4btvuwd9r1soU3a77Jqk'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: ca3c1dd6-bdd2-41a9-bc5a-e35f5cca9e63
    internal-label: Application settings
  - id: ebf2bfe1-e099-5c32-ac1e-1865f8050ffc
    internal-label: External Account
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
topic_v2:
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '2333'
ht-degree: 1%
---
# 設定外部帳戶 {#config-external-accounts}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何設定特定於Campaign的外部帳戶、外部資料庫的帳戶以及傳輸資料的帳戶，以便您設定與外部系統的連線。

>[!ENDSHADEBOX]

Adobe Campaign隨附一組預先定義的外部帳戶。 若要設定與外部系統的連線，您可以建立新的外部帳戶。

技術流程（例如技術工作流程或宣傳工作流程）會使用外部帳戶。 例如，在工作流程中或與任何其他應用程式（Adobe Target、Experience Manager等）進行資料交換時，您需要選取外部帳戶。

您可以從Adobe Campaign **[!UICONTROL Explorer]**&#x200B;存取外部帳戶：瀏覽至&#x200B;**[!UICONTROL Administration]** `>` **[!UICONTROL Platform]** `>` **[!UICONTROL External accounts]**。

![外部帳戶列在「管理>平台」下，Android路由帳戶在「一般」標籤開啟](assets/external-accounts.png)


>[!CAUTION]
>
>* 身為Managed Cloud Services使用者，外部帳戶已由Adobe針對您的執行個體設定，且不得修改。
>
>* 在[企業(FFDA)部署](../architecture/enterprise-deployment.md)的內容中，特定的&#x200B;**[!UICONTROL Full FDA]** (ffda)外部帳戶管理Campaign本機資料庫與雲端資料庫([!DNL Snowflake])之間的連線。
>

## 促銷活動特定外部帳戶 {#ac-external-accounts}

Adobe Campaign使用下列技術帳戶來啟用及執行特定流程。

### 退回郵件 {#bounce-mails-external-account}

>[!NOTE]
>
>自Campaign v8.3開始，即可使用適用於POP3功能的Microsoft Exchange Online OAuth 2.0驗證。 若要檢查您的版本，請參閱[Campaign v8相容性矩陣](../start/compatibility-matrix.md)。
>

**退回郵件**&#x200B;外部帳戶指定要用來連線至電子郵件服務的外部POP3帳戶。 所有設定為POP3存取的伺服器都可以用來接收傳回郵件。

在[此頁面](https://experienceleague.adobe.com/docs/campaign/automation/workflows/wf-activities/event-activities/inbound-emails.html?lang=zh-Hant){target="_blank"}中進一步瞭解傳入電子郵件。

![使用伺服器、連線埠、帳戶、密碼、加密和函式欄位來退回郵件(POP3)外部帳戶](assets/bounce_external_1.png)

若要設定&#x200B;**[!UICONTROL Bounce mails (defaultPopAccount)]**&#x200B;外部帳戶：

* **[!UICONTROL Server]** - POP3伺服器的URL。

* **[!UICONTROL Port]** - POP3連線埠號碼。 預設連線埠為110。

* **[!UICONTROL Account]** — 使用者名稱。

* **[!UICONTROL Password]** — 使用者帳戶密碼。

* **[!UICONTROL Encryption]** — 選擇的加密型別，介於&#x200B;**[!UICONTROL By default]**、**[!UICONTROL POP3 + STARTTLS]**、**[!UICONTROL POP3]**&#x200B;或&#x200B;**[!UICONTROL POP3S]**&#x200B;之間。

* **[!UICONTROL Function]** — 傳入電子郵件或SOAP路由器。

![已勾選Microsoft OAuth 2.0退回郵件外部帳戶，顯示Azure租使用者、使用者端ID、密碼和URL欄位](assets/bounce_external_2.png)

>[!CAUTION]
>
>使用Microsoft OAuth 2.0設定POP3外部帳戶之前，您必須先在Azure入口網站中註冊應用程式。 如需關於此項目的詳細資訊，請參閱此[頁面](https://docs.microsoft.com/en-us/azure/active-directory/develop/quickstart-register-app){target="_blank"}。
>

若要使用Microsoft OAuth 2.0設定POP3外部帳戶，請核取&#x200B;**[!UICONTROL Microsoft OAuth 2.0]**&#x200B;選項並填寫下列欄位：

* **[!UICONTROL Azure tenant]** - Azure ID (或目錄（租使用者） ID)可以在Azure入口網站應用程式概觀的&#x200B;**Essentials**&#x200B;下拉式清單中找到。

* **[!UICONTROL Azure Client ID]** — 使用者端ID (或應用程式（使用者端） ID)可在Azure入口網站應用程式概觀的&#x200B;**Essentials**&#x200B;下拉式清單中找到。

* **[!UICONTROL Azure Client secret]** — 使用者端密碼識別碼可在Azure入口網站應用程式的&#x200B;**憑證與密碼**&#x200B;功能表的&#x200B;**使用者端密碼**&#x200B;欄中找到。

* **[!UICONTROL Azure Redirect URL]** — 可在Azure入口網站應用程式的&#x200B;**驗證**&#x200B;功能表中找到重新導向URL。 它應該以下列語法`nl/jsp/oauth.jsp`結束，例如`https://redirect.adobe.net/nl/jsp/oauth.jsp`。

輸入認證後，按一下&#x200B;**[!UICONTROL Setup the connection]**&#x200B;完成外部帳戶設定。

### 路由 {#routing}

**[!UICONTROL Routing]**&#x200B;外部帳戶可讓您根據安裝的套件，設定Adobe Campaign中可用的每個管道。

深入瞭解[分割傳遞執行](../architecture/architecture.md#split)中的外部帳戶管理和傳遞執行。

### 執行執行個體 {#execution-instance}

在異動訊息的內容中，執行例項會連結至控制例項並連線它們。 將異動訊息範本部署至執行例項。 深入瞭解[訊息中心架構](../architecture/architecture.md#transac-msg-archi)中的訊息中心架構。

## 存取外部系統外部帳戶 {#external-syst-external-accounts}

### 同盟資料存取 (FDA) {#fda-external-accounts}

**外部資料庫**&#x200B;型別外部帳戶是用來透過同盟資料存取(FDA)連線到外部資料庫。 深入瞭解[使用Campaign和外部資料庫(FDA)](../connect/fda.md)中的同盟資料存取(FDA)選項。

>[!NOTE]
>
>與Adobe Campaign v8相容的外部資料庫列在[相容性矩陣](../start/compatibility-matrix.md)中。 FDA連線使用ODBC驅動程式；透過Adobe Campaign Managed Cloud Services，ODBC驅動程式和外部帳戶設定是由Adobe設定。

外部帳戶組態設定取決於資料庫引擎。 透過Adobe Campaign Managed Cloud Services，外部帳戶設定由Adobe執行。

如需Campaign Web使用者介面(v8)的相關資訊，請參閱：

* [建立外部帳戶](https://experienceleague.adobe.com/zh-hant/docs/campaign-web/v8/conf/external-accounts/create-external-account){target="_blank"}
* [外部資料庫帳戶](https://experienceleague.adobe.com/zh-hant/docs/campaign-web/v8/conf/external-accounts/external-account-database){target="_blank"}

Campaign Web UI頁面提供&#x200B;**外部資料庫**&#x200B;提供者型別的更完整清單，包括：

* **[Amazon Redshift](https://experienceleague.adobe.com/zh-hant/docs/campaign-web/v8/conf/external-accounts/external-account-database#amazon-redshift){target="_blank"}** / **[Amazon Redshift （舊版）](https://experienceleague.adobe.com/zh-hant/docs/campaign-web/v8/conf/external-accounts/external-account-database#amazon-redshift-legacy){target="_blank"}** — 將Campaign連線至AWS Redshift雲端資料倉儲環境。
* **[Azure Synapse Analytics](https://experienceleague.adobe.com/zh-hant/docs/campaign-web/v8/conf/external-accounts/external-account-database#azure-synapse-analytics){target="_blank"}** — 將Campaign連線至Microsoft Azure Synapse專用SQL集區。
* **[Databricks](https://experienceleague.adobe.com/zh-hant/docs/campaign-web/v8/conf/external-accounts/external-account-database#databricks){target="_blank"}** — 將Campaign連線至Databricks SQL和Lakehouse工作負載。
* **[Google BigQuery](https://experienceleague.adobe.com/zh-hant/docs/campaign-web/v8/conf/external-accounts/external-account-database#google-bigquery){target="_blank"}** — 將Campaign連線至Google Cloud BigQuery分析資料集。
* **[Microsoft SQL Server](https://experienceleague.adobe.com/zh-hant/docs/campaign-web/v8/conf/external-accounts/external-account-database#microsoft-sql-server){target="_blank"}** — 將Campaign連線至內部部署或託管的SQL Server資料庫。
* **[MySQL](https://experienceleague.adobe.com/zh-hant/docs/campaign-web/v8/conf/external-accounts/external-account-database#mysql){target="_blank"}** — 將Campaign連線至MySQL資料庫，以進行同盟查詢和工作流程。
* **[Netezza](https://experienceleague.adobe.com/zh-hant/docs/campaign-web/v8/conf/external-accounts/external-account-database#netezza){target="_blank"}** — 將Campaign連線至IBM Netezza /效能伺服器系統。
* **[ODBC (Sybase ASE， Sybase IQ)](https://experienceleague.adobe.com/zh-hant/docs/campaign-web/v8/conf/external-accounts/external-account-database#odbc-sybase-ase-sybase-iq){target="_blank"}** — 透過ODBC連線Campaign至Sybase資料庫引擎。
* **[HTTP轉送至遠端資料庫](https://experienceleague.adobe.com/zh-hant/docs/campaign-web/v8/conf/external-accounts/external-account-database#http-relay-to-remote-database){target="_blank"}** — 透過HTTP轉送端點連線至遠端資料庫。
* **[Oracle](https://experienceleague.adobe.com/zh-hant/docs/campaign-web/v8/conf/external-accounts/external-account-database#oracle){target="_blank"}** — 針對同盟存取使用案例，將Campaign連線至Oracle資料庫。
* **[PostgreSQL](https://experienceleague.adobe.com/zh-hant/docs/campaign-web/v8/conf/external-accounts/external-account-database#postgresql){target="_blank"}** — 使用FDA外部帳戶將Campaign連線至PostgreSQL資料庫。
* **[SAP HANA](https://experienceleague.adobe.com/zh-hant/docs/campaign-web/v8/conf/external-accounts/external-account-database#sap-hana){target="_blank"}** — 將Campaign連線至SAP HANA記憶體中的資料庫環境。
* **[Snowflake](https://experienceleague.adobe.com/zh-hant/docs/campaign-web/v8/conf/external-accounts/external-account-database#snowflake){target="_blank"}** — 將Campaign連線至Snowflake雲端資料平台環境。
* **[Teradata](https://experienceleague.adobe.com/zh-hant/docs/campaign-web/v8/conf/external-accounts/external-account-database#teradata){target="_blank"}** — 將Campaign連線至Teradata企業資料倉儲系統。
* **[Vertica Analytics](https://experienceleague.adobe.com/zh-hant/docs/campaign-web/v8/conf/external-accounts/external-account-database#vertica-analytics){target="_blank"}** — 將Campaign連線至OpenText Vertica分析資料庫。
* **[Microsoft Fabric](https://experienceleague.adobe.com/zh-hant/docs/campaign-web/v8/conf/external-accounts/external-account-database#fabric){target="_blank"}** — 將Campaign連線至Microsoft Fabric SQL和儲存服務。

如需舊版使用者端主控台詳細資訊和其他參考資料，請參閱[Adobe Campaign Classic v7檔案](https://experienceleague.adobe.com/zh-hant/docs/campaign-classic/using/installing-campaign-classic/accessing-external-database/external-accounts){target="_blank"}。

#### 資料庫外部帳戶 {#databricks-external-accounts}

Databricks FDA連線使用Databricks ODBC驅動程式。 從Campaign v8.9.1開始，Databricks外部帳戶透過服務主體（非互動式使用者端憑證流程）支援OAuth2驗證，為同盟資料存取提供安全驗證。

在[Microsoft檔案](https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/service-principals){target="_blank"}中進一步瞭解服務主體。

若要透過Campaign中的服務主體設定OAuth2驗證：

1. Databricks Workspace管理員會在Databriks Workspace上啟用服務主體並產生認證。 若要透過OAuth授權存取您的Azure Databricks資源，請建立OAuth密碼（用來產生OAuth存取權杖以供驗證）。
2. 在Adobe Campaign中，建立或編輯Databricks外部帳戶，並開啟&#x200B;**OAuth**&#x200B;索引標籤。
3. 將認證貼入Databriks外部帳戶的OAuth標籤欄位中。
4. 使用&#x200B;**[!UICONTROL Test the connection]**&#x200B;驗證組態。

#### Snowflake外部帳戶 {#snowflake-external-accounts}

Snowflake FDA連線使用Snowflake ODBC驅動程式。 從Campaign v8.9.1開始，Snowflake外部帳戶支援OAuth2驗證，為同盟資料存取提供安全驗證。

在[Snowflake檔案](https://docs.snowflake.com/en/user-guide/oauth-intro){target="_blank"}中進一步瞭解Snowflake中的OAuth。

首先，您需要在Snowflake上執行下列步驟：

1. 使用OAuth 2.0設定Snowflake外部帳戶之前，您必須先在Snowflake中建立OAuth安全性整合。 需要&#x200B;**ACCOUNTADMIN**&#x200B;角色才能建立安全性整合。

   在[Snowflake檔案](https://docs.snowflake.com/en/sql-reference/sql/create-security-integration-oauth-snowflake){target="_blank"}中進一步瞭解建立OAuth安全性整合。

1. 接著，您可以使用下列專案查詢使用者端ID和使用者端密碼：

   ```sql
   select system$show_oauth_client_secrets('OAUTH_INTEGRATION_ABC'); // use uppercase letters
   ```

若要在Campaign中設定OAuth2驗證，請遵循下列步驟：

1. 在Adobe Campaign中，建立或編輯Snowflake外部帳戶，並核取&#x200B;**[!UICONTROL Use OAuth 2.0]**&#x200B;選項。

1. 設定伺服器、資料庫和結構描述，並開啟&#x200B;**[!UICONTROL OAuth]**&#x200B;標籤。

1. 設定&#x200B;**[!UICONTROL Client ID]**、**[!UICONTROL Client Secret]**&#x200B;和&#x200B;**[!UICONTROL Redirect URL]**&#x200B;安全性整合引數。 這些引數是從您的Snowflake OAuth安全性整合取得。 請參閱[Snowflake檔案](https://docs.snowflake.com/en/user-guide/oauth-custom){target="_blank"}。

1. 按一下&#x200B;**[!UICONTROL Proceed to Sign in]**&#x200B;執行手動登入。 將會開啟新的瀏覽器視窗，提示您輸入Snowflake使用者憑證。

1. 完成驗證程式後，帳戶會在Snowflake OAuth安全性整合（使用`OAUTH_REFRESH_TOKEN_VALIDITY`引數）中定義的天數內驗證。 重新整理權杖儲存在外部帳戶中。

>[!CAUTION]
>
>請注意，重新導向URL應該一律以HTTPS （連線埠443）上Campaign應用程式伺服器電腦上的`oauth.jsp`為目標。 此外，使用OAuth時不支援有底線的伺服器網域。 如果您打算使用OAuth，請使用不含底線的伺服器網域。

### X （先前稱為Twitter） {#twitter-external-account}

**Twitter**&#x200B;型別外部帳戶可用來將Campaign連線至您的X帳戶，以代表您張貼訊息。 深入瞭解[使用Campaign和X (Twitter)](../connect/ac-tw.md)中的X整合。

## Adobe解決方案整合外部帳戶 {#adobe-integration-external-accounts}

* **Adobe Experience Cloud** - **[!UICONTROL Adobe Experience Cloud]**&#x200B;外部帳戶用於實作Adobe Identity Management Service (IMS)以連線至Adobe Campaign。 在[登入Adobe Identity Management &#x200B;](../start/connect.md#logon-to-ac)中進一步瞭解Adobe Campaign服務(IMS)。

* **網站分析** - **[!UICONTROL Web Analytics (Adobe Analytics)]**&#x200B;外部帳戶用於設定從Adobe Analytics到Adobe Campaign的資料傳輸。 深入瞭解Adobe Campaign - Adobe Analytics在[使用Campaign和Adobe Analytics](../connect/ac-aa.md)中的整合。

* **Adobe Experience Manager** - **[!UICONTROL AEM]**&#x200B;外部帳戶可讓您直接在Adobe Experience Manager中管理電子郵件傳遞的內容以及表單。 深入瞭解Adobe Campaign - Adobe Experience Manager在[使用Campaign和Adobe Experience Manager](../connect/ac-aem.md)中的整合。


## CRM聯結器外部帳戶 {#crm-external-accounts}

* **Microsoft Dynamics CRM** - **[!UICONTROL Microsoft Dynamics CRM]**&#x200B;外部帳戶可讓您將Microsoft Dynamics資料匯入及匯出至Adobe Campaign。 深入瞭解Adobe Campaign - [使用Campaign和Microsoft Dynamics CRM整合](../connect/ac-ms-dyn.md)。

* **Salesforce.com** - **[!UICONTROL Salesforce CRM]**&#x200B;外部帳戶可讓您將Salesforce資料匯入及匯出至Adobe Campaign。 深入瞭解Adobe Campaign - Salesforce.com [使用Campaign和SFDC](../connect/ac-sfdc.md)中的CRM整合。

## 傳輸資料外部帳戶 {#transfer-data-external-accounts}

這些外部帳戶可用來匯入或匯出資料至Adobe Campaign （使用&#x200B;**[!UICONTROL Transfer file]**&#x200B;工作流程活動）。 深入瞭解[此頁面](https://experienceleague.adobe.com/docs/campaign/automation/workflows/wf-activities/event-activities/file-transfer.html?lang=zh-Hant){target="_blank"}工作流程中的&#x200B;**檔案傳輸**。

* **FTP和SFTP** - **FTP**&#x200B;外部帳戶可讓您設定並測試對Adobe Campaign外部伺服器的存取權。 若要設定與外部系統（例如用於檔案傳輸的SFTP或FTP伺服器）的連線，您可以建立自己的外部帳戶。

  若要這麼做，請在此外部帳戶中指定用來建立與SFTP或FTP伺服器連線的位址和認證。

  >[!NOTE]
  >
  >從版本8.5開始，您現在可以在設定SFTP外部帳戶時，使用私密金鑰安全地驗證。 [進一步瞭解金鑰管理](https://experienceleague.adobe.com/docs/control-panel/using/sftp-management/key-management.html?lang=zh-Hant){target="_blank"}。

* **Amazon Simple Storage Service (S3)** - **AWS S3**&#x200B;聯結器可用來使用&#x200B;**[!UICONTROL Transfer file]**&#x200B;工作流程活動將資料匯入或匯出至Adobe Campaign。 設定此外部帳戶時，您需要提供下列詳細資料：

  * **[!UICONTROL AWS S3 Account Server]**：您伺服器的URL，格式為`<S3bucket name>.s3.amazonaws.com/<s3object path>`。

  * **[!UICONTROL AWS access key ID]**：在[Amazon檔案](https://docs.aws.amazon.com/general/latest/gr/aws-sec-cred-types.html#access-keys-and-secret-access-keys){target="_blank"}中瞭解如何尋找您的AWS存取金鑰ID。

  * **[!UICONTROL Secret access key to AWS]**：在[AWS檔案](https://aws.amazon.com/fr/blogs/security/wheres-my-secret-access-key/){target="_blank"}中瞭解如何尋找Amazon的秘密存取金鑰。

  * **[!UICONTROL AWS Region]**：在[AWS檔案](https://aws.amazon.com/about-aws/global-infrastructure/regions_az/){target="_blank"}中進一步瞭解Amazon地區。

  * **[!UICONTROL Use server-side encryption]**&#x200B;核取方塊可讓您以S3加密模式儲存檔案。 在[Amazon檔案](https://docs.aws.amazon.com/general/latest/gr/aws-sec-cred-types.html#access-keys-and-secret-access-keys){target="_blank"}中瞭解如何尋找存取金鑰ID和機密存取金鑰。

* **Azure Blob儲存體** - **Azure**&#x200B;外部帳戶可用來使用&#x200B;**[!UICONTROL Transfer file]**&#x200B;工作流程活動將資料匯入或匯出至Adobe Campaign。 若要設定&#x200B;**Azure**&#x200B;外部帳戶以搭配Adobe Campaign使用，您必須提供下列詳細資料：

  * **[!UICONTROL Server]**： Azure Blob儲存伺服器的URL。

  * **[!UICONTROL Encryption]**：加密型別： **[!UICONTROL None]**&#x200B;或&#x200B;**[!UICONTROL SSL]**。

  * **[!UICONTROL Access key]**：在[Microsoft檔案](https://docs.microsoft.com/en-us/azure/storage/common/storage-account-keys-manage?tabs=azure-portal){target="_blank"}中瞭解如何尋找您的&#x200B;**[!UICONTROL Access key]**。

  >[!NOTE]
  >
  >Azure Blob儲存體會依名稱首碼（而非模式）篩選檔案。 檔案遮罩中的尾端星號(`*`)已移除，因此`TEST_EXPORT_AZURE_*`會比對所有以`TEST_EXPORT_AZURE_`開頭的檔案。 不支援星號後的字元，例如`TEST_EXPORT_AZURE_*.csv`。 [在Microsoft檔案中進一步瞭解](https://learn.microsoft.com/en-us/rest/api/storageservices/list-blobs){target="_blank"}。

* **Microsoft光纖** - **Microsoft光纖**&#x200B;外部帳戶可讓您使用&#x200B;**[!UICONTROL Transfer file]**&#x200B;工作流程活動，在Microsoft光纖和Adobe Campaign之間匯入及匯出資料。 若要設定此整合，請提供下列詳細資料：

  * **[!UICONTROL Server]**： Microsoft Fabric儲存伺服器的URL。

  * **[!UICONTROL Application ID]**：用來驗證及存取Microsoft Fabric資源之應用程式的唯一識別碼。

  * **[!UICONTROL Client secret]**：與應用程式關聯的驗證金鑰或密碼，必須安全地連線到Microsoft Fabric。
