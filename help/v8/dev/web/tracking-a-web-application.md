---
product: campaign
title: 追蹤網站應用程式的瀏覽次數
description: 追蹤網站應用程式的瀏覽次數
feature: Web Apps, Reporting, Monitoring
version: Campaign v8, Campaign Classic v7
exl-id: 07bd36ce-c701-4998-974f-81fd4fac22a0
TQID: 'https://experienceleague.adobe.com/TtUrQKKVdMc4ZttsgFG9ly8hTCdqCnb3bMm2Tn3E6ww'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
  - id: c309ee4e-82e4-4f7e-b608-ef345678c34e
    internal-label: Dynamic reporting
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: f391046b-0cf3-4e76-bd3b-97fe06654506
    internal-label: Web Apps
  - id: ed29abcd-b6a8-4d4b-ab8b-b7e746973281
    internal-label: Web Forms
  - id: d7be2b01-dc9c-40f7-aace-a151707504ed
    internal-label: Landing pages
  - id: b3a4149f-2b3a-44d1-894e-e3ac4c77fb47
    internal-label: Reporting interface
  - id: e519a22f-a06a-42fc-9d09-d78a3ab2c434
    internal-label: Monitoring guidelines
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '548'
ht-degree: 3%
---
# 追蹤網站應用程式的瀏覽次數{#tracking-a-web-application}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何使用追蹤標籤追蹤造訪、識別流量來源，以及在使用數位內容編輯器設計的頁面中插入標籤，以便您可以定義數個導覽路徑並評估其成功與否。

>[!ENDSHADEBOX]

Adobe Campaign可讓您插入追蹤標籤，藉此追蹤及測量網站應用程式頁面上的造訪次數。 此功能可用於所有網頁應用程式型別（表單、網頁等）。

因此，您可以定義數個導覽路徑並評估其成功與否。 接著，每個應用程式的報表中都會提供已復原的資料。

此版本主要改良功能如下：

* 可在相同頁面上插入數個追蹤標籤，以便簡化導覽路徑定義（例如購買、訂閱、退貨等）。
* 在網頁應用程式儀表板中檢視不同頁面的導覽路徑和追蹤標籤。

  ![網頁應用程式儀表板，包含追蹤標籤區段，列出轉換路徑及每個頁面上的追蹤標籤階段](assets/trackers_1.png)

* 產生完整追蹤報表。

  ![追蹤標籤分析報告，包含總造訪次數、不重複訪客、轉換率、跳出率和造訪圖表](assets/trackers_5.png)

  主要指標如下：

  * **轉換率**：顯示導覽路徑所有步驟的人數。
  * **跳出率**：僅顯示第一個步驟的人數
  * **轉換funnel**：每個步驟之間的遺失率。

  此外，**磁區**&#x200B;型別圖表會依據其來源顯示母體。

## 識別流量來源 {#identifying-the-traffic-source}

在存取Web應用程式時，可使用兩種不同的模式來識別訪客的來源：

1. 傳送特定傳遞以授予網頁應用程式頁面的存取權：在此案例中，流量來源是此傳遞，
1. 將Web應用程式關聯至專用的流量來源：在此情況下，它必須是外部「流量來源」型別的傳遞。 您可以從Web應用程式特性或目標對應中選取它。

   ![Web應用程式屬性的進階引數對話方塊，其流量來源欄位設定為Web傳遞](assets/trackers_6.png)

為了識別網頁應用程式中的流量來源，Adobe Campaign會連續尋找下列資訊：

1. 來源傳遞識別碼（如果存在） (nlId Cookie)，
1. 在Web應用程式屬性中定義的外部傳遞的識別碼（如果存在），
1. 目標對應中定義的外部傳遞的識別碼（如果存在）。

>[!NOTE]
>
>只有安裝Campaign時已在部署精靈中啟動選項時，才能使用匿名追蹤。

## 使用數位內容編輯器(DCE)設計的網頁應用程式 {#web-applications-designed-with-digital-content-editor--dce-}

使用HTML內容編輯器 — **數位內容編輯器(DCE)**&#x200B;建立Web應用程式時 — 會從編輯器的&#x200B;**[!UICONTROL Properties]**&#x200B;索引標籤插入追蹤標籤。 如需數位內容編輯器(DCE)的詳細資訊，請參閱[開始使用Campaign HTML編輯器](about-campaign-html-editor.md)。

![DCE頁面屬性標籤，其中追蹤標籤已指派目標，例如訂閱、轉換或更新](assets/trackers_2.png)

使用網頁介面時，必須從頁面屬性插入追蹤標籤。

![頁面對話方塊的屬性，追蹤標籤標籤，列出每個標籤及其階段和目標動作](assets/trackers_3.png)

**[!UICONTROL Display blocks]**&#x200B;圖示可讓您檢視針對頁面定義的追蹤標籤數目。

![在網頁編輯器中顯示區塊圖示，工具提示表示頁面中有2個追蹤標籤](assets/trackers_4.png)
