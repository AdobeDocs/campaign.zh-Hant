---
product: campaign
title: 載入 (SOAP)
description: 載入 (SOAP)
feature: Workflows
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 21c42a36-9a50-49b8-8a07-b041ba8b2026
TQID: 'https://experienceleague.adobe.com/CBO5ddwOwsFclqdXq-ahz6ZMg0fXVc4L8vIruKz17j4'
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
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '324'
ht-degree: 3%
---
# 載入 (SOAP){#loading-soap}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何使用XML範例或WSDL、檢閱已識別的資料行，並輸入初始化、反複和最終化指令碼，以便在無法透過外部資料庫中的FDA直接收集資料時可以收集資料。

>[!ENDSHADEBOX]

>[!CAUTION]
>
>**載入(SOAP)**&#x200B;活動只有在您已安裝&#x200B;**FDA （同盟資料存取）**&#x200B;模組時才可用。 請檢查您的授權合約。

無法直接透過FDA在外部資料庫中收集資料時，除了使用&#x200B;**資料載入(RDBMS)**&#x200B;活動之外，還會使用&#x200B;**載入(SOAP)**&#x200B;活動。

操作如下：

1. 使用XML範例或WSDL之間的Select。

   以下範例來自於訊息中心模組的技術工作流程。

   ![正在載入(SOAP)活動使用選取的範例XML、結果範例和初始化指令碼。](assets/load_soap_002.png)

1. 對於XML範例，請選取範例檔案。 分析檔案以建立結果範例。

   針對WSDL，輸入相符的存取URL，然後產生骨架代碼。 系統會自動更新並顯示選取的服務與呼叫。

   ![結果格式包含使用選取的WSDL、存取URL欄位及[產生骨架程式碼]連結。](assets/soap_load_003.png)

1. Select **[!UICONTROL Click here to view and edit analysis results]**&#x200B;以指定每個已識別的資料行。

   ![檔案格式視窗列出已識別的資料行，以及所選資料行的標籤、資料型別和內部名稱。](assets/soap_load_001.png)

   如果您要更新範例，請選取&#x200B;**[!UICONTROL Re-analyze the example]**。

1. 您可以使用行號做為識別碼和/或指定SOAP呼叫傳回幾個元素。
1. 根據功能輸入下列索引標籤指令碼：

   * **[!UICONTROL Initialization]**：建立SOAP連線。
   * **[!UICONTROL Iteration]**：執行對SOAP服務的呼叫。 此函式的傳回必須是一個與範例或WSDL的說明相容的XML物件。

     此標籤的程式碼將由Adobe Campaign在回圈中呼叫，直到傳回Null XML物件為止。

   * **[!UICONTROL Finalization]**：關閉連線和/或釋放處理期間建立的其他資源。
