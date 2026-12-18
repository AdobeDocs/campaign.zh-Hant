---
title: 合作使用Campaign與Adobe Experience Cloud觸發程式
description: 瞭解如何使用Campaign和Adobe Experience Cloud觸發程式
feature: Triggers
role: Admin, User
level: Beginner, Intermediate
exl-id: a2ab85c3-ef5f-49fd-a6c4-2fd397c8d21b
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/ngfwa9MAOa50OLoM-fqHX890vu4ef2D9P9P8LqsQAL8'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
subfeature_v2:
  - id: c3bf7e1e-1db5-4c72-9293-e2f0b1ab73d0
    internal-label: Triggers
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '426'
ht-degree: 6%
---
# 合作使用Campaign與Experience Cloud觸發程式

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何檢閱觸發程式架構和先決條件，然後建立OAuth專案、在Adobe Campaign中新增其認證，以及設定管道，以便在使用者動作後立即執行行銷動作。

>[!ENDSHADEBOX]

>[!NOTE]
>
>作為Managed Cloud Services使用者，[請聯絡Adobe](../start/campaign-faq-comprehensive.md#support)以透過Campaign實作Experience Cloud觸發器。 這項功能無法立即在產品中使用。

您可以使用Experience Cloud觸發器，透過管道在Adobe Campaign和Adobe Analytics之間連線資料。 管道會從您的網站擷取使用者的動作或觸發器。 放棄購物車就是一個觸發器例子。 在Adobe Campaign中處理觸發器，以近乎即時地傳送電子郵件。

觸發器會在使用者動作後的短時間內執行行銷動作。 一般回應時間不到一小時。 觸發器允許更敏捷的整合，因為設定最小且不包括第三方。 它們也支援高流量而不影響行銷活動的效能：例如，整合每小時可處理一百萬個觸發器。

探索如何[建立Experience Cloud觸發程式](https://experienceleague.adobe.com/docs/experience-cloud/triggers/create.html?lang=zh-Hant){target="_blank"}，並識別、定義及監控重要的消費者行為。

## 觸發器架構 {#triggers-architecture}

管線流程一律在Adobe Campaign行銷伺服器上執行。 它會連線至管道、擷取事件，並立即處理。

![](assets/triggers_2.png)

此管線處理序使用驗證服務登入Adobe CX Enterprise並傳送私密金鑰。 驗證服務會傳回權杖。 Token用於擷取事件時進行驗證。

## 先決條件 {#adobe-io-prerequisites}

開始實作之前，請檢查您是否擁有：

* 有效的&#x200B;**組織識別碼**：組織ID是Adobe CX Enterprise中的唯一識別碼，例如用於訪客ID服務和IMS單一登入(SSO)。 [了解更多](https://experienceleague.adobe.com/docs/core-services/interface/administration/organizations.html?lang=zh-Hant){target="_blank"}
* 您組織的&#x200B;**開發人員存取權**。 組織的系統管理員必須遵循&#x200B;**將開發人員新增至單一產品設定檔**&#x200B;程式（在此頁面[&#128279;](https://helpx.adobe.com/tw/enterprise/using/manage-developers.html){target="_blank"}中詳述），以提供與觸發器相關聯之Adobe Analytics產品的`Analytics - {tenantID}`產品設定檔的開發者存取權。

## 實施步驟 {#implement}

若要實施Campaign和Experience Cloud觸發程式，請建立OAuth專案、在Adobe Campaign中新增其認證，並設定管道。 設定步驟在[設定管道](../integrations/configuring-pipeline.md)中有詳細說明。
