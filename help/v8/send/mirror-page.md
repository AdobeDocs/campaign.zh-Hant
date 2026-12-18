---
title: 新增鏡像頁面連結
description: 了解如何新增和管理鏡像頁面連結
feature: Email
role: User
level: Beginner
version: Campaign v8, Campaign Classic v7
exl-id: 7bf3937c-484d-4404-8a9b-de7a10f5455a
TQID: 'https://experienceleague.adobe.com/IhK-z4Uj1G3O90YyCAlqdy39qACE6jcMvpjv875OhLc'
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
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: cc72dcf1-72e1-48cc-b434-e7c27d62d67c
    internal-label: Accessibility
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '525'
ht-degree: 46%
---
# 連結至鏡像頁面 {#mirror-page}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何新增連結至映象頁面、管理其產生，以及檢查收件者的連結，這樣如果使用者在收件匣中遇到轉譯問題或損壞的影像，您可以讓使用者線上上檢視您的電子郵件。

>[!ENDSHADEBOX]

## 關於映象頁面 {#about-mirror-page}

鏡像頁面是您電子郵件的線上版本。

雖然大部分電子郵件用戶端可以正確轉譯影像，但是某些預設集可以基於安全原因避免顯示影像。 使用者可以瀏覽到電子郵件的鏡像頁面，例如他們在嘗試在收件匣中檢視郵件時遇到轉譯問題或影像毀損。 我們建議基於存取性原因或鼓勵社交共享，提供線上版本。

Adobe Campaign 產生的鏡像頁面包含所有個人化資料。

![鏡像連結範例](assets/mirror-page-link.png){width="600"}

## 新增鏡像頁面連結 {#link-to-mirror-page}

插入鏡像頁面連結是很好的做法。 例如，此連結可以是「在瀏覽器中檢視此電子郵件」或「線上閱讀」。 它通常位於電子郵件的頁首或頁尾。

在 Adobe Campaign 中，您可以使用專屬 **個人化區塊**，將鏡像頁面連結插入電子郵件中。 內建的&#x200B;**鏡像頁面連結**&#x200B;個人化區塊會將以下程式碼插入電子郵件內容中：`<%@ include view='MirrorPage' %>`。

![電子郵件編輯器個人化功能表，其中已選取「包含，然後連結至映象頁面」](assets/mirror-page-insert.png){width="800"}


如需插入個人化內容區塊的詳細資訊，請參閱[個人化區塊](personalization-blocks.md)。

## 管理映象頁面的產生 {#mirror-page-generation}

依預設，如果電子郵件內容不是空的且包含鏡像頁面連結 (也稱為鏡像連結)，Adobe Campaign 會自動產生鏡像頁面。

您可以控制電子郵件鏡像頁面的產生模式。 傳遞屬性中有提供相關選項。 若要存取這些選項：

1. 瀏覽至電子郵件屬性的&#x200B;**[!UICONTROL Validity]**&#x200B;標籤。
1. 在&#x200B;**映象頁面管理**&#x200B;區段中，檢查&#x200B;**[!UICONTROL Mode]**&#x200B;下拉式清單。

![有效標籤，內含「映象頁面管理模式」下拉式清單，列出四個產生選項](assets/mirror-page-generation.png){width="800"}

除了預設模式外，還提供下列選項：

* **[!UICONTROL Force the generation of the mirror page]**：使用此模式來產生映象頁面，即使傳送中未插入任何映象頁面的連結。
* **[!UICONTROL Do not generate the mirror page]**：使用此模式來避免產生映象頁面，即使連結存在於傳遞中亦然。
* **[!UICONTROL Generates a mirror page accessible using only the message identifier]**：當電子郵件內容中不存在映象頁面連結時，請使用此選項在傳遞記錄視窗中啟用對映象頁面內容的存取，如下所述。

## 檢查收件者的映象頁面 {#mirror-page-access}

您可以存取傳送之特定收件者的映象頁面內容，其中包含個人化資料。

若要存取此映象頁面：

1. 傳送傳遞後，請開啟並瀏覽至其&#x200B;**[!UICONTROL Delivery]**&#x200B;標籤。

1. Select收件者並按一下&#x200B;**[!UICONTROL Display the mirror page for this message...]**&#x200B;連結。

   ![已選取記錄檔的傳遞記錄，並在左下角顯示此訊息連結的映象頁面](assets/mirror-page-display.png){width="800"}

   映象頁面會顯示在專用畫面中，其中包含所選收件者的個人化資料。
