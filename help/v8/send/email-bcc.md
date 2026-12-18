---
title: 將郵件副本傳送至密件副本地址
description: 瞭解如何在Adobe Campaign中啟用電子郵件密件副本
feature: Email
role: User
level: Beginner
version: Campaign v8, Campaign Classic v7
exl-id: 35702b81-1984-4a62-8f00-c2bc32ab2b42
TQID: 'https://experienceleague.adobe.com/gBiPYIxSPqG0ks8b680AjfJK4eY1uCovk61e3ORbKug'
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
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '423'
ht-degree: 1%
---
# 將郵件副本傳送至密件副本地址 {#bcc}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何在傳遞範本上啟用電子郵件密件副本，並遵循護欄，以便您可以在密件副本地址中保留已傳送電子郵件的復本，以供外部系統處理和封存。

>[!ENDSHADEBOX]

<!--
>[!NOTE]
>
>This capability is available starting Campaign v8.3. To check your version, refer to [this section](../start/compatibility-matrix.md#how-to-check-your-campaign-version-and-buildversion)
-->

## 關於電子郵件密件副本 {#gs-bcc}

您可以設定Adobe Campaign以保留從您的平台傳送的電子郵件副本。 此選項可讓您將訊息傳送至專用的密件副本（密件副本）電子郵件地址，以便使用外部系統進行處理和封存。

>[!CAUTION]
>
>基於隱私權理由，密件副本電子郵件必須由能夠安全儲存個人識別資訊(PII)的封存系統處理。

Adobe Campaign本身不會管理封存的檔案。 與已傳送電子郵件相對應的.eml檔案可接著傳輸至遠端伺服器，例如SMTP電子郵件伺服器。

封存目的地是您選擇的密件副本電子郵件地址，傳遞收件者將看不到該地址。 定義密件副本電子郵件地址後，您必須在[傳遞範本](create-templates.md)層級啟用專用選項。

>[!NOTE]
>
>以Managed Cloud Services使用者身分，[聯絡Adobe](../start/campaign-faq-comprehensive.md#support){target="_blank"}以傳達要用於封存的密件副本電子郵件地址。

## 啟用電子郵件密件副本 {#enable-bcc}

若要啟用特定[傳遞範本](create-templates.md)的密件副本，請遵循下列步驟：

1. 從Campaign檔案總管瀏覽至傳遞範本資料夾。 依預設，傳遞範本會儲存在&#x200B;**[!UICONTROL Resources]** > **[!UICONTROL Templates]** > **[!UICONTROL Delivery templates]**&#x200B;資料夾中。
1. 編輯傳遞範本以使用密件副本進行更新。
1. 按一下 **[!UICONTROL Properties]** 按鈕。
1. 從&#x200B;**[!UICONTROL Delivery]**&#x200B;索引標籤，核取&#x200B;**[!UICONTROL Email BCC with Enhanced MTA]**&#x200B;選項。

   ![傳遞屬性「傳遞」索引標籤，其中電子郵件密件副本包含強調顯示的增強型動量選項](assets/email-bcc.png)

1. 按一下 **[!UICONTROL Ok]** 確認。

系統會根據此範本，將每次傳遞的所有已傳送訊息復本傳送至已針對您的平台設定的電子郵件密件副本地址。

## 護欄和建議 {#recommendations-bcc}

搭配Adobe Campaign使用電子郵件密件副本時，以下護欄和建議適用：

* 您只能使用一個密件副本電子郵件地址。

* 請確定密件副本位址有足夠的接收容量來封存所有傳送的電子郵件。

* 電子郵件BCC <!--with Enhanced MTA-->在傳遞給收件者之前會傳遞到BCC電子郵件地址，這可能會導致即使原始傳遞可能已退回，仍會傳送BCC訊息。 如需退信的詳細資訊，請參閱[瞭解傳遞失敗](delivery-failures.md)。

* 傳送至密件副本位址的電子郵件不應開啟或點進，因為傳送分析的&#x200B;**[!UICONTROL Total opens]**&#x200B;和&#x200B;**[!UICONTROL Clicks]**&#x200B;已考慮這些活動，可能會導致計算錯誤。

<!--Only successfully sent emails are taken in account, bounces are not.-->
