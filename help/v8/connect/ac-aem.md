---
title: 合作使用Campaign與Adobe Experience Manager
description: 瞭解如何使用Campaign和Adobe Experience Manager
feature: Experience Manager Integration
role: Admin, User
level: Beginner
exl-id: e83893f7-a8be-48a3-a7a6-aced7b4d4f69
TQID: 'https://experienceleague.adobe.com/LM635Kjl7bucy1SMcEPuhCElUI7MNrO4B3fwo9fpyFQ'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
subfeature_v2:
  - id: df0d6518-6f49-46e2-b46e-3bcc513f553f
    internal-label: Experience Manager integration
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1018'
ht-degree: 0%
---
# 合作使用Campaign與Adobe Experience Manager {#ac-aem}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何連結Adobe Experience Manager as a Cloud Service、匯入電子郵件內容及匯入資產，以便直接在Adobe Experience Manager中管理電子郵件傳遞的內容。

>[!ENDSHADEBOX]

Adobe Campaign與Adobe Experience Manager的整合可讓您直接在Adobe Experience Manager中管理電子郵件傳送的內容及表單。

## 搭配Campaign網頁使用者介面使用Adobe Experience Manager as a Cloud Service {#aem-cs-web-ui}

透過Campaign網頁使用者介面，您可以連線您的Adobe Experience Manager as a Cloud Service環境以集中處理您的內容。 資產和範本的單一信任來源可讓您的電子郵件在各個管道保持一致，並避免兩個解決方案之間的重複內容。

* **Assets**：在Adobe Experience Manager Assets中管理您的資產，並直接在電子郵件內容中重複使用它們。 [了解更多](https://experienceleague.adobe.com/zh-hant/docs/campaign-web/v8/integrations/aem-assets){target="_blank"}
* **範本**：在Adobe Experience Manager as a Cloud Service中建立並核准電子郵件範本，然後在您的傳遞中作為內容範本使用。 [了解更多](https://experienceleague.adobe.com/zh-hant/docs/campaign-web/v8/integrations/aem-content){target="_blank"}

連線依賴使用者端主控台中設定的&#x200B;**[!UICONTROL AEM]**&#x200B;外部帳戶。 檢視[外部帳戶](../config/external-accounts.md)。

## 透過使用者端主控台使用Adobe Experience Manager {#aem-console}

以下各節說明Campaign使用者端主控台中的整合。

[在本檔案中進一步瞭解Adobe Experience Manager](https://experienceleague.adobe.com/docs/experience-manager-65/administering/integration/campaignonpremise.html?lang=zh-Hant#aem-and-adobe-campaign-integration-workflow){target="_blank"}。


>[!NOTE]
>
>作為Managed Cloud Services使用者，[請聯絡Adobe](../start/campaign-faq-comprehensive.md#support)以將Adobe Experience Manager與Campaign整合。

## 從Adobe Experience Manager匯入內容 {#integrating-with-aem}

例如，這項整合可用於在Adobe Experience Manager中建立電子報，接著在Adobe Campaign中作為電子郵件促銷活動的一部分使用。

來自Adobe Experience Manager的&#x200B;**：**

1. 導覽至您的[!DNL Adobe Experience Manager]作者執行個體，然後按一下頁面左上角的Adobe Experience 。 從功能表選擇&#x200B;**[!UICONTROL Sites]**。

   ![Adobe Experience Manager導覽功能表的Sites選項反白顯示](assets/aem_authoring_1.png)

1. 存取&#x200B;**[!UICONTROL Campaigns > Name of your brand (here we.Shopping) > Main Area > Email]**。

1. 按一下&#x200B;**[!UICONTROL Create]**，然後從下拉式功能表中選取&#x200B;**[!UICONTROL Page]**。

   ![已開啟[建立]功能表且已選取[頁面]的AEM Sites電子郵件資料夾](assets/aem_authoring_2.png)

1. Select **[!UICONTROL Adobe Campaign Email]**&#x200B;範本並命名您的Newsletter。

1. 建立頁面之後，存取&#x200B;**[!UICONTROL Page information]**&#x200B;功能表並按一下&#x200B;**[!UICONTROL Open Properties]**。

   ![Newsletter頁面編輯器，其[頁面資訊]功能表已開啟且[開啟屬性]已反白顯示](assets/aem_authoring_3.png)

1. 透過新增元件來自訂您的電子郵件內容，例如來自Adobe Campaign的個人化欄位。 進一步瞭解[Adobe Experience Manager檔案](https://experienceleague.adobe.com/docs/experience-manager-65/content/sites/authoring/aem-adobe-campaign/campaign.html?lang=zh-Hant#editing-email-content){target="_blank"}。

1. 電子郵件準備就緒後，請瀏覽至&#x200B;**[!UICONTROL Page information]**&#x200B;功能表並按一下&#x200B;**[!UICONTROL Start workflow]**。

   ![Newsletter頁面編輯器，[頁面資訊]功能表已開啟且[開始工作流程]已反白顯示](assets/aem_authoring_4.png)

1. 從第一個下拉式清單中，選取&#x200B;**[!UICONTROL Approve Adobe Campaign]**&#x200B;作為工作流程模型，然後按一下&#x200B;**[!UICONTROL Start workflow]**。

   ![開始工作流程對話方塊，並選取Adobe Campaign的核准作為工作流程模型](assets/aem_authoring_5.png)

1. 免責宣告會顯示在您的頁面頂端，顯示`This page is subject to the workflow Approve for Adobe Campaign`。 按一下免責宣告旁的&#x200B;**[!UICONTROL Complete]**&#x200B;以確認檢閱，然後按一下&#x200B;**[!UICONTROL Ok]**。

1. 再按一下&#x200B;**[!UICONTROL Complete]**&#x200B;並在&#x200B;**[!UICONTROL Next Step]**&#x200B;下拉式清單中選取&#x200B;**[!UICONTROL Newsletter approval]**。

   ![完成工作專案對話方塊，其中在[下一步]清單中選取[電子報核准]，並按[確定]按鈕](assets/aem_authoring_6.png)

您的Newsletter現已準備就緒，並已在Adobe Campaign中同步。

來自Adobe Campaign的&#x200B;**：**

1. 從&#x200B;**[!UICONTROL Campaigns]**&#x200B;索引標籤，按一下&#x200B;**[!UICONTROL Deliveries]**&#x200B;然後&#x200B;**[!UICONTROL Create]**。

1. 從&#x200B;**[!UICONTROL Delivery template]**&#x200B;下拉式功能表中選擇&#x200B;**[!UICONTROL Email delivery with AEM content (mailAEMContent)]**&#x200B;範本。

   ![已選取AEM內容(mailAEMContent)的電子郵件傳遞的行銷活動傳遞範本清單](assets/aem_authoring_7.png)

1. 新增&#x200B;**[!UICONTROL Label]**&#x200B;至您的傳遞，然後按一下&#x200B;**[!UICONTROL Continue]**。

1. 按一下&#x200B;**[!UICONTROL Synchronize]**&#x200B;以存取您的AEM傳遞。

   如果您的介面中看不到該按鈕，請瀏覽至&#x200B;**[!UICONTROL Properties]**&#x200B;按鈕並存取&#x200B;**[!UICONTROL Advanced]**&#x200B;標籤。 請確定&#x200B;**[!UICONTROL Content editing mode]**&#x200B;欄位已設定為&#x200B;**[!UICONTROL AEM]**，並在&#x200B;**[!UICONTROL AEM account]**&#x200B;欄位中輸入您的AEM執行個體詳細資料。

   ![醒目提示「同步」按鈕的Campaign電子郵件傳遞工具列](assets/aem_authoring_8.png)

1. Select先前在[!DNL Adobe Experience Manager]中建立的AEM傳遞，並按一下&#x200B;**[!UICONTROL Ok]**&#x200B;以確認。

   ![與AEM內容對話方塊同步，列出已核准的AEM電子郵件，並選取Newsletter列](assets/aem_authoring_11.png)

1. 請確保在對AEM傳遞進行修改時按一下&#x200B;**[!UICONTROL Refresh content]**&#x200B;按鈕。

   ![已同步處理電子郵件傳遞，並反白顯示[重新整理內容]按鈕和[取消同步]按鈕](assets/aem_authoring_12.png)

1. 若要移除Experience Manager與Campaign之間的連結，請按一下&#x200B;**[!UICONTROL Desynchronize]**。

您的電子郵件現在已準備好傳送給您的對象。

## 從Adobe Experience Manager Assets資料庫匯入資產 {#assets-library}

您也可以在Adobe Campaign中編輯電子郵件或登入頁面時，直接從[!DNL Adobe Experience Manager Assets Library]插入資產。 [Adobe Experience Manager Assets檔案](https://experienceleague.adobe.com/docs/experience-manager-65/content/assets/managing/manage-assets.html?lang=zh-Hant){target="_blank"}中會詳細說明此功能。

來自Adobe Experience Manager的&#x200B;**：**

1. 導覽至您的[!DNL Adobe Experience Manager]作者執行個體，然後按一下頁面左上角的Adobe Experience 。 從功能表選擇&#x200B;**[!UICONTROL Assets]** `>` **[!UICONTROL Files]**。

   ![AEM Assets導覽功能表的[檔案]選項反白顯示](assets/aem_assets_1.png)

1. 按一下&#x200B;**「建立」**，然後按&#x200B;**「檔案」**，將您的資產匯入至&#x200B;**Adobe Experience Manager Assets資料庫**。 進一步瞭解[Adobe Experience Manager檔案](https://experienceleague.adobe.com/docs/experience-manager-65/content/assets/managing/manage-assets.html?lang=zh-Hant#uploading-assets){target="_blank"}。

   ![開啟[建立]功能表並選取[檔案]以上傳資產的[AEM Assets檔案]檢視](assets/aem_assets_2.png)

1. 視需要重新命名您的資產，並選取&#x200B;**上傳**。

您的資產現已上傳至&#x200B;**Adobe Experience Manager Assets資料庫**。

來自Adobe Campaign的&#x200B;**：**

1. 在Adobe Campaign中，瀏覽至&#x200B;**行銷活動**&#x200B;索引標籤，按一下&#x200B;**傳遞**，然後按一下現有傳遞清單上方的&#x200B;**建立**&#x200B;按鈕，以建立新的傳遞。

   ![行銷活動索引標籤上的行銷活動傳遞清單，其中的「建立」按鈕反白顯示](assets/aem_assets_3.png)

1. Select **傳遞範本**，然後為您的傳遞命名。

1. 定義及個人化訊息內容。 [了解更多](../send/email.md)

1. 若要使用您的&#x200B;**Adobe Experience Manager Assets資料庫**，請存取AEM傳遞的&#x200B;**[!UICONTROL Properties]**&#x200B;並選取&#x200B;**[!UICONTROL Advanced]**&#x200B;索引標籤。

   選擇您的&#x200B;**AEM帳戶**&#x200B;並啟用&#x200B;**[!UICONTROL Use above AEM instance as shared asset library]**&#x200B;選項。

   ![傳遞屬性進階索引標籤，其中已啟用AEM帳戶集和共用資產庫選項](assets/aem_authoring_9.png)

1. 從&#x200B;**影像**&#x200B;圖示，存取&#x200B;**[!UICONTROL Select a shared asset]**&#x200B;功能表。

   ![使用Select的Campaign電子郵件編輯器影像功能表醒目提示共用資產](assets/aem_assets_4.png)

1. 從選取視窗中，選取您&#x200B;**Adobe Experience Manager Assets資料庫**&#x200B;的影像，然後選取&#x200B;**Select**。

   ![Select共用資產視窗中列出已選取jogging-newsletter.jpg的AEM Assets資料庫檔案](assets/aem_assets_5.png)

您的資產現在已上傳至您的電子郵件傳送。 您現在可以指定目標對象、確認傳送，然後繼續傳送。
