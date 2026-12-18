---
title: 與Adobe Experience Platform共用及同步對象和設定檔屬性
description: 瞭解如何將Adobe Experience Platform對象和設定檔屬性與Campaign同步
feature: Experience Platform Integration
role: Developer
level: Beginner
exl-id: 21cf5611-ccaa-4e83-8891-a1a2353515aa
TQID: 'https://experienceleague.adobe.com/sQgS-ig3-OfCLseGyqsbismNI-qqy1E2io6P17HZsUU'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
subfeature_v2:
  - id: eb007b6d-6e57-46ab-9485-3f24d6102304
    internal-label: Experience Platform integration
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '666'
ht-degree: 0%
---
# 與Adobe Experience Platform共用和同步受眾 {#gs-ac-aep}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何將Adobe Experience Platform對象傳送至Campaign、將傳遞和追蹤記錄傳送回Adobe Experience Platform進行分析，以及同步設定檔屬性，以便定期更新。

>[!ENDSHADEBOX]

Adobe Campaign Managed Cloud Service Destination和Source聯結器可緊密整合Adobe Campaign和Adobe Experience Platform。 透過這項整合，您可以：

* 將Adobe Experience Platform受眾傳送至Adobe Campaign，並將傳送和追蹤記錄傳回至Adobe Experience Platform進行分析，
* 將Adobe Experience Platform設定檔屬性匯入Adobe Campaign並建立同步程式，以便定期更新。

## 將Adobe Experience Platform對象傳送至Campaign {#audiences}

將Adobe Experience Platform對象傳送至Adobe Campaign並傳回傳送和追蹤記錄的主要步驟如下：

* 使用Adobe Campaign Managed Cloud Services **目的地連線**&#x200B;將Experience Platform區段傳送至Adobe Campaign：

  1. 存取Adobe Experience Platform目的地目錄並建立新的&#x200B;**[!UICONTROL Adobe Campaign Managed Cloud Services]**&#x200B;連線。
  1. 提供要使用的Campaign執行個體的詳細資料，並選擇&#x200B;**[!UICONTROL Audience sync]**&#x200B;做為同步型別。

     ![在Experience Platform中設定新的目的地頁面，並將Select同步型別設定為Audience sync](assets/aep-audience-sync.png){width="800" align="center"}

  1. Select要傳送至Adobe Campaign的區段。
  1. 設定您要在對象中匯出的屬性。
  1. 設定好流量後，即可在Adobe Campaign中啟用選取的對象。

     ![Adobe Campaign Audiences資料夾的AEP主控台清單，顯示同步區段和對象詳細資料](assets/aep-destination.png){width="800" align="center"}

  有關如何設定目的地的詳細資訊，請參閱[Adobe Campaign Managed Cloud Services連線檔案](https://www.adobe.com/go/destinations-adobe-campaign-managed-cloud-services-en){target="_blank"}

* 使用Adobe Campaign Managed Cloud Services **Source連線**&#x200B;將Adobe Campaign傳遞和追蹤記錄傳送至Adobe Experience Platform：

  若要這麼做，請設定新的Adobe Campaign Managed Cloud Services **Source連線**，將Campaign事件擷取至Adobe Experience Platform。 提供要使用的Campaign執行個體和結構描述的詳細資訊，選取應擷取資料的資料集，然後設定要擷取的欄位。 [瞭解如何建立Adobe Campaign Managed Cloud Services來源連線](https://www.adobe.com/go/sources-campaign-ui-en)

  ![包含已擷取記錄、批次和成功狀態的Adobe Campaign追蹤記錄資料集活動頁面](assets/aep-logs.png){width="800" align="center"}

## 在Adobe Experience Platform和Adobe Campaign之間同步設定檔屬性 {#profile}

透過將Adobe Campaign與Adobe Experience Platform連線，您可以引進其他設定檔屬性，這些屬性繫結至Adobe Experience Platform上的設定檔，並建立同步程式，以便在Adobe Campaign資料庫中更新。

例如，假設您擷取Adobe Experience Platform中的選擇加入和選擇退出值。 透過此連線，您可以將這些值帶入Adobe Campaign並建立同步程式，以便定期更新。

>[!NOTE]
>
>設定檔屬性同步可用於Adobe Campaign資料庫中已存在的設定檔。

將Adobe Experience Platform設定檔屬性與Adobe Campaign同步的主要步驟如下：

1. 存取Adobe Experience Platform目的地目錄並建立新的&#x200B;**[!UICONTROL Adobe Campaign Managed Cloud Services]**&#x200B;連線。
1. 提供要使用的Campaign執行個體的詳細資料，並選擇&#x200B;**[!UICONTROL Profile sync (Update only)]**&#x200B;做為同步型別。

   ![在Experience Platform中設定新的目的地頁面，並將Select同步型別設定為設定檔同步（僅限更新）](assets/aep-profile-sync.png){width="800" align="center"}

1. Select區段鎖定要更新至Adobe Campaign資料庫的設定檔。
1. 設定您要更新至Adobe Campaign的設定檔屬性。
1. 設定流量後，選取的設定檔屬性將與Adobe Campaign同步，並針對目的地中設定的區段定位的所有設定檔進行更新。

有關如何設定目的地的詳細資訊，請參閱[Adobe Campaign Managed Cloud Services連線檔案](https://www.adobe.com/go/destinations-adobe-campaign-managed-cloud-services-en){target="_blank"}