---
title: Campaign 控制面板
description: 開始使用 Campaign 控制面板
feature: Control Panel, Monitoring
role: Admin
level: Beginner
exl-id: b8aa89ac-19f4-4df3-9f36-860aca61bea3
TQID: 'https://experienceleague.adobe.com/cAHOzLoUPZ4sRNzKa1MYQg8E5zaBB3XuBdTxrSTBlPU'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: ae9127b0-c11d-467b-903d-a84cef43f6ed
    internal-label: Control Panel
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: e519a22f-a06a-42fc-9d09-d78a3ab2c434
    internal-label: Monitoring guidelines
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '550'
ht-degree: 78%
---
# Campaign 控制面板 {#ac-control-panel}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何存取Campaign控制面板，並使用它來管理SFTP、監視子網域和憑證，以及管理執行個體設定，這樣您就可以在不連絡Adobe的情況下變更設定。

>[!ENDSHADEBOX]

您可以透過「Campaign 控制面板」，以 Adobe Campaign 產品管理員的身分，管理每個執行個體的設定並追蹤每個執行個體的使用量，協助您提高工作效率。 其直覺式介面可讓您輕鬆監視主要資產的使用情況，並執行管理工作，例如 IP 位址允許清單新增、SFTP 儲存空間監控、金鑰管理等等。

主要優點：

* 自行快速變更設定，而無需聯絡 Adobe 支援部門。
* 根據不同時間的不同業務需求進行設定。
* 根據需求控制存取設定，以加強安全性。

您也可以使用「Campaign控制面板」來設定執行個體設定（例如IP允許清單、URL許可權），以及擷取有關執行個體的資訊。

深入瞭解[Campaign控制面板檔案](https://experienceleague.adobe.com/docs/control-panel/using/control-panel-home.html?lang=zh-Hant){target="_blank"}。

## 如何存取控制面板？ {#ac-control-panel-access}

您可以直接從[!DNL Adobe CX Enterprise]使用「控制面板」。 僅供管理員使用者存取。

>[!IMPORTANT]
>
>依預設情況，只有屬於「管理員」產品設定檔的管理員使用者，才能存取控制面板。 根據貴組織的設定，產品設定檔可以有不同的名稱（「admin」、「admins」、「approval admin」等）。 **任何名稱有包含「admin」字詞的產品設定檔，都會自動授予「控制面板」存取權。**
>
>請仔細審核您的產品設定檔命名，確保只有經授權的使用者，才能存取控制面板。

[按一下這裡](https://experienceleague.adobe.com/docs/control-panel/using/discover-control-panel/accessing-control-panel.html?lang=zh-Hant){target="_blank"}以獲得更多資訊。

## 「控制面板」常見問答集 {#ac-control-faq}

[按一下這裡](https://experienceleague.adobe.com/docs/control-panel/using/faq.html?lang=zh-Hant#control-panel){target="_blank"} 以存取 Campaign 控制面板常見問答集。

## SFTP 管理 {#ac-control-sftp}

在「控制面板」中，您可以與所有連線至您可存取之 Campaign 執行個體的 SFTP 伺服器互動。 您可以監視其儲存容量、管理允許清單上的 IP 地址和公共 SSH 金鑰。 [按一下這裡](https://experienceleague.adobe.com/docs/control-panel/using/sftp-management/about-sftp-management.html?lang=zh-Hant#sftp-management){target="_blank"}以獲得更多資訊。

## 子網域和憑證 {#ac-control-subdomain}

瞭解如何監視您的子網域及其憑證。

* [監視子網域](https://experienceleague.adobe.com/docs/control-panel/using/subdomains-and-certificates/monitoring-subdomains.html?lang=zh-Hant){target="_blank"}
* [設定新的子網域](https://experienceleague.adobe.com/docs/control-panel/using/subdomains-and-certificates/setting-up-new-subdomain.html?lang=zh-Hant){target="_blank"}
* [監視子網域的SSL憑證](https://experienceleague.adobe.com/docs/control-panel/using/subdomains-and-certificates/monitoring-ssl-certificates.html?lang=zh-Hant){target="_blank"}

## 效能監視

控制面板提供數種功能，協助您監視執行個體並確保最佳效能。 [按一下這裡](https://experienceleague.adobe.com/docs/control-panel/using/performance-monitoring/about-performance-monitoring.html?lang=zh-Hant){target="_blank"}

對於Campaign v8 Managed Cloud Services，Adobe也會代表您監控基礎架構、平台和軟體流程。 深入瞭解[Adobe管理的監視](../start/monitor.md#adobe-cloud-monitoring)。


## 執行個體設定

瞭解如何在「控制面板」中管理Campaign執行個體設定。
* [允許清單上的IP](https://experienceleague.adobe.com/docs/control-panel/using/instances-settings/ip-allow-listing-instance-access.html?lang=zh-Hant){target="_blank"}
* [URL 權限](https://experienceleague.adobe.com/docs/control-panel/using/instances-settings/url-permissions.html?lang=zh-Hant){target="_blank"}
* [執行個體詳細資訊](https://experienceleague.adobe.com/docs/control-panel/using/instances-settings/instance-details.html?lang=zh-Hant){target="_blank"}
* [GPG 金鑰管理](https://experienceleague.adobe.com/docs/control-panel/using/instances-settings/gpg-keys-management.html?lang=zh-Hant){target="_blank"}
