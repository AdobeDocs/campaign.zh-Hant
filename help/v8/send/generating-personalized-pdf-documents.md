---
product: campaign
title: 產生個人化 PDF 文件
description: 瞭解如何產生個人化PDF檔案
feature: Personalization
role: User
version: Campaign v8, Campaign Classic v7
exl-id: f4a329e3-70d2-43cd-a04a-0bbd5e3ca390
TQID: 'https://experienceleague.adobe.com/qfSKBHeQUkAYJb-PSeTxYMxGp-WicmITitT9qh8tHBs'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: 13af5358-448e-5a4a-850b-0db592bb0f8f
    internal-label: Personalization
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '552'
ht-degree: 4%
---
# 產生個人化 PDF 文件{#generating-personalized-pdf-documents}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何產生電子郵件附件的變數PDF檔案、建置動態表格和插入外部影像，以便您可以使用與電子郵件個人化相同的JavaScript功能來個人化檔案。

>[!ENDSHADEBOX]

## 關於變數PDF檔案 {#about-variable-pdf-documents}

Adobe Campaign可讓您從LibreOffice或Microsoft Word檔案，產生電子郵件附件的可變PDF檔案。

支援下列擴充功能： 「.docx」、「.doc」和「.odt」。

若要個人化您的檔案，可使用與電子郵件個人化相同的JavaScript功能。

您必須啟用&#x200B;**[!UICONTROL "The content of the file is personalized and converted to PDF during the delivery of each message"]**&#x200B;選項。 將檔案附加至傳遞電子郵件時，可存取此選項。 有關附加計算檔案的詳細資訊，請參閱[Campaign v8檔案](attaching-files.md)。

若要透過URL產生動態表格或包含影像，您必須依照特定程式操作。

## 產生動態表格 {#generating-dynamic-tables}

產生動態表格的程式如下：

* 建立包含三行以及所需欄數的表格，然後設定其版面配置（框線等）。
* 將游標放在表格上，然後按一下&#x200B;**[!UICONTROL Table > Table properties]**&#x200B;功能表。 移至&#x200B;**[!UICONTROL Table]**&#x200B;標籤，並輸入以&#x200B;**NlJsTable**&#x200B;開頭的名稱。
* 在第一行的第一個儲存格中，定義一個回圈（例如「for」），可讓您在表格中顯示值的反複專案。
* 在表格第二行的每個儲存格中，插入傳回顯示值的指令碼。
* 關閉表格第三行和最後一行的回圈。

## 插入外部影像 {#inserting-external-images}

>[!IMPORTANT]
>
>8.9.3版包含外部URL允許清單的更新。 確認附件中用於外部影像的網域已新增至執行個體的已核准允許清單，以便資源能夠繼續載入而不會中斷。 作為Campaign管理員，請使用「控制面板」新增及管理允許清單的URL。 如需步驟，請參閱[新增 URL 權限](https://experienceleague.adobe.com/zh-hant/docs/control-panel/using/instances-settings/url-permissions){target="_blank"}。

例如，如果您想要個人化包含其URL已輸入收件者欄位中的影像的檔案，則插入外部影像會很有用。

若要這麼做，您需要設定個人化區塊，然後在附件中包含對個人化區塊的呼叫。

**範例：根據收件者的國家/地區插入個人化標誌**

**步驟1：建立附件：**

* 將呼叫插入個人化區塊： **&lt;%@包含view=&quot;blockname&quot; %>**。
* 將您的內容（無論是否個人化）插入檔案內文。

**步驟2：建立個人化區塊：**

* 前往Adobe Campaign主控台的&#x200B;**[!UICONTROL Resources > Campaign management > Personalization blocks]**&#x200B;功能表。
* 以「My_Logo」作為內部名稱，建立新的「My Logo」個人化區塊。
* 按一下&#x200B;**[!UICONTROL Advanced parameters...]**&#x200B;連結，然後核取&#x200B;**[!UICONTROL "The content of the block is included in an attachment"]**&#x200B;選項。 這可讓您將個人化區塊的定義直接複製到OpenOffice檔案的內容中。

  ![我的標誌個人化區塊及其內容型別與編輯器中的OpenOffice XML定義](assets/s_ncs_pdf_bloc_option.png)

  您需要在個人化區塊中區分兩種型別的宣告：

  * 個人化欄位的Adobe Campaign程式碼，「開啟」和「關閉」V形箭號必須替換為逸出字元（分別為`&lt;`和`&gt;`）。
  * 整個OpenOffice XML程式碼將會複製到OpenOffice檔案中。

在範例中，個人化區塊看起來像這樣：

```html
<% if (recipient.country.label == "Germany") { %>
<draw:frame svg:width="4cm" svg:height="3cm">
<draw:image xlink:href=https://..../logo_germany.png />
</draw:frame>
<% } else
if (recipient.country.label == "USA")
{ %>
<draw:frame svg:width="4cm" svg:height="3cm">
<draw:image xlink:href=https://..../logo_USA.png />
</draw:frame>
<% } %>
```

根據收件者的國家/地區，個人化會顯示在連結至傳遞的檔案中：
