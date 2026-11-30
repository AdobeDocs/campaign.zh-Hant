---
title: 與 Adobe Experience Cloud 解決方案共用客群
description: 了解如何與 Adobe Experience Cloud 解決方案共用客群
feature: Audiences
role: User
level: Beginner
hide: true
exl-id: c4d30771-db5e-40be-8af6-50f0fab9f9af
TQID: 'https://experienceleague.adobe.com/Q7eY7lPXlHWEcaj-Hx4Bbqj-hwzMvrlxGGYeN5AxzRE'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: afa4204e-6d08-4e29-bc35-26aafb656d48
    internal-label: Profiles and audiences
subfeature_v2:
  - id: d6330382-c886-4f7a-a4f7-74e3f36c0d9c
    internal-label: Audiences
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
source-git-commit: 7061094293c7c6c0d43219463dd81edf76a9e3fb
workflow-type: tm+mt
source-wordcount: '346'
ht-degree: 40%
---
# 與[!DNL Adobe CX Enterprise]解決方案共用對象{#shared-audiences}


>[!CAUTION]
>
>若要與Adobe CX Enterprise解決方案共用閱聽眾，您必須實作Adobe Identity Management系統(IMS)。 [進一步瞭解如何連線至Adobe ID](connect.md)。

透過Adobe Campaign，您可以與Adobe CX Enterprise服務共用受眾和區段。 有兩個可用選項：

* **選項1： Adobe Experience Platform來源和目的地。** 將Adobe Experience Platform區段資料傳送至Adobe Campaign。 若要實作此整合，您需要將Real-Time Customer Data Platform (RTCDP)連結至Campaign。 [在本節了解更多資訊](https://experienceleague.adobe.com/docs/experience-platform/destinations/catalog/email-marketing/adobe-campaign.html?lang=zh-Hant){target="_blank"}
* **選項2： Adobe People核心服務或Adobe Audience Manager。** 將&#x200B;**Adobe Campaign**&#x200B;與&#x200B;**People核心服務**&#x200B;或Adobe Audience Manager整合。 之後，您將能夠：

  * 從不同的[!DNL CX Enterprise]解決方案匯入共用的對象/區段至Adobe Campaign。 您可以透過 Adobe Campaign 中的清單匯入客群。
  * 以[!DNL CX Enterprise]個共用對象的形式匯出清單。 這些對象可用於您所使用的不同[!DNL CX Enterprise]解決方案。 在工作流程中目標定位後，可使用專用的 **[!UICONTROL Update shared audience]** 活動匯出客群。

此整合支援兩種類型的 Adobe Experience Cloud ID：

* **訪客 ID**：此類型的識別碼可協調 Adobe Experience Cloud 訪客與 Adobe Campaign 收件者。
* **宣告 ID**：此類型的識別碼可協調所有類型的資料與 Adobe Campaign 資料庫中的元素。 在 Adobe Campaign 中以預先定義的調解金鑰呈現。

  >[!NOTE]
  >
  > 已宣告的 ID 資料來源現在也可搭配 People 核心服務整合使用。
  >
  >如果您使用People核心服務整合，且想要新增Audience Manager整合，則需要Adobe Audience Manager顧問的協助，以避免在Adobe Audience Manager內容中轉換為使用此宣告ID資料來源時，所收集的ID同步全部遺失。

查看：

[Adobe Audience Manager檔案](https://experienceleague.adobe.com/docs/experience-cloud-kcs/kbarticles/KA-16471.html?lang=zh-Hant){target="_blank"}

[Adobe Experience Cloud中央介面元件指南](https://experienceleague.adobe.com/docs/core-services/interface/services/audiences/audience-library.html?lang=zh-Hant){target="_blank"}

