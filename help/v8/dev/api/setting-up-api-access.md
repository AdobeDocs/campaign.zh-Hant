---
title: 設定API存取
description: 瞭解如何設定Campaign Standard API的存取許可權。
audience: developing
content-type: reference
topic-tags: campaign-standard-apis
role: Developer
level: Experienced
exl-id: efbbd0cd-9c56-4ad0-8bcb-efba4b63c28b
TQID: 'https://experienceleague.adobe.com/bplbMEDlQOL-EDthA4nuoWmFF-sB30MWKaG1f8F6P-A'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: b12f6872-9271-4369-85e5-86969a0b99a2
    internal-label: APIs
subfeature_v2:
  - id: bf97c196-a4d1-4fa3-a151-e68a114c8ac0
    internal-label: REST API
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '494'
ht-degree: 2%
---
# 設定 API 存取 {#setting-up-api-access}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何檢查您是否有數位憑證、建立整合和OAuth伺服器對伺服器認證，以及收集ORGANIZATION、ACCESS_TOKEN和API_KEY值，以便您可以建立安全的服務對服務Adobe I/O API工作階段。

>[!ENDSHADEBOX]

Adobe Campaign Standard API存取權是透過下列步驟設定。 [Adobe Developer檔案](https://developer.adobe.com/developer-console/docs/guides/#!AdobeDocs/adobeio-auth/master/AuthenticationOverview/ServiceAccountIntegration.md)中會詳細說明這些步驟。

>[!IMPORTANT]
>
>若要在[Adobe Developer](https://developer.adobe.com/)中管理憑證，請確定您對該組織具有&#x200B;**系統管理員**&#x200B;許可權，或在Admin Console中擁有[開發人員帳戶](https://helpx.adobe.com/tw/enterprise/using/manage-developers.html)。

1. **檢查您是否有數位憑證**，或視需要建立一個憑證。 以下步驟需要憑證隨附的公開和私密金鑰。
1. **在[Adobe Developer](https://developer.adobe.com/)中建立與Adobe Campaign服務的新整合**&#x200B;並加以設定。 接著會產生您的認證（API金鑰、使用者端密碼……）。
1. **依照下列[實作步驟，建立OAuth伺服器對伺服器**&#x200B;認證](https://developer.adobe.com/developer-console/docs/guides/authentication/ServerToServerAuthentication/implementation/)

   >[!IMPORTANT]
   >
   >JWT （JSON Web權杖）目前正在淘汰中，將由OAuth取代。 此轉換將在Campaign即將發行的版本中逐步執行。 服務帳戶(JWT)憑證已標示為已棄用；這些憑證將繼續使用至2025年1月27日。 因此，您必須移轉應用程式或整合，才能在2025年1月27日之前使用新的OAuth伺服器對伺服器認證。 建議使用OAuth驗證。 您將在以下頁面上找到要從JWT驗證移轉至OAuth驗證的所有元素：
   >* [移轉](https://developer.adobe.com/developer-console/docs/guides/authentication/ServerToServerAuthentication/migration/)
   >* [實作](https://developer.adobe.com/developer-console/docs/guides/authentication/ServerToServerAuthentication/implementation/)
   >* [棄用JWT常見問題集](https://developer.adobe.com/developer-console/docs/guides/authentication/ServerToServerAuthentication/faqs/)

若要建立安全的服務對服務Adobe I/O API工作階段，對Adobe服務的每個請求都必須在Authorization標頭中包含以下資訊。

```bash
-X GET https://mc.adobe.io/<ORGANIZATION>/campaign/profileAndServices/profile \
-H 'Content-Type: application/json' \
-H 'Authorization: Bearer <ACCESS_TOKEN>' \
-H 'Cache-Control: no-cache' \
-H 'X-Api-Key: <API_KEY>'
```

* **&lt;組織>**：這是您的個人組織ID，Adobe會為您每個執行個體提供一個組織ID：

  * &lt;組織> ：您的生產執行個體，
  * &lt;ORGANIZATION-mkt-stage>：您的階段例項。

  若要取得組織ID值，請洽詢您的管理員或Adobe技術連絡人。 您也可以在建立新整合時，在授權清單中將其擷取到Adobe I/O （請參閱<a href="https://developer.adobe.com/developer-console/docs/guides/authentication/">Adobe Developer檔案</a>）。

* **&lt;ACCESS_TOKEN>**：您的個人存取權杖，這是透過POST要求交換您的JSON Web Token時擷取的。

* **&lt;API_KEY>**：您的個人API金鑰。 在建立Adobe Campaign服務的新整合後，可在Adobe I/O中提供。

  ![替代文字](assets/tenant.png)

## 疑難排解

在AdobeIO整合期間，如果出現下列錯誤：

```json
{ 
"code": 502, 
"message": "Oops. Something went wrong. Check your URI and try again." 
}
```


請洽詢您的管理員或Adobe技術連絡人，以檢查CNAME引數是否正確建立。
