---
title: 限制 PI 檢視
description: 瞭解如何限制PI檢視
feature: PI, Privacy, Configuration
version: Campaign v8, Campaign Classic v7
role: Developer
level: Intermediate, Experienced
exl-id: 1b833745-71d7-430d-ac7d-c830c78ea232
TQID: 'https://experienceleague.adobe.com/MRPX97V84a4r1eVIIyrU2Z7ZwiNkn-RHMZGQG3YV9ec'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: b82389f8-9b5e-4083-8e3b-3cef299fb8b9
    internal-label: Schemas
  - id: a7760dfc-5c44-4d77-bb68-c50b1e265c93
    internal-label: Security and privacy
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: cfc95e9b-b035-4403-a6a9-b27a8a053a37
    internal-label: PI
  - id: ac9c0a9c-8a76-4419-bd64-9c34c5782666
    internal-label: Privacy
  - id: a14877cc-63b1-41d9-bf0b-5f97cadd0417
    internal-label: Configuration guidelines
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '469'
ht-degree: 1%
---
# 限制 PI 檢視{#restricting-pii-view}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何將accessibleIf屬性套用至結構描述欄位，並保護記錄表，以便您可以隱藏收件者個人資訊，不讓行銷使用者使用，並防止資料被濫用。

>[!ENDSHADEBOX]

## 概觀 {#overview}

如果您希望行銷使用者能夠存取資料記錄，但不希望他們看到收件者個人資訊(PI) （例如名字、姓氏或電子郵件地址），請套用以下准則來保護隱私權，並防止資料被一般行銷活動操作員濫用。

## 實作 {#implementation}

可套用至任何元素或屬性的特定屬性已新增至結構描述，它補充了現有的屬性&#x200B;**[!UICONTROL visibleIf]**。 此屬性是： **[!UICONTROL accessibleIf]**。 當包含與目前使用者內容相關的XTK運算式時，它可以利用&#x200B;**[!UICONTROL HasNamedRight]**&#x200B;或&#x200B;**[!UICONTROL $(login)]**，例如。

您可以找到收件者綱要擴充功能的範例，此範例顯示以下用法：

```xml
<srcSchema desc="Recipient table (profiles" entitySchema="xtk:srcSchema" extendedSchema="xxl:nmsRecipientXl"
           img="nms:recipient.png" label="Recipients" labelSingular="Recipient"
           name="recipient" namespace="sec" xtkschema="xtk:srcSchema">
  <element desc="Recipient table (profiles" img="xxl:recipient.png" label="Recipients"
           labelSingular="Recipient" name="recipient">
    <attribute name="firstName" accessibleIf="$(login)=='admin'"/>
    <attribute name="lastName" visibleIf="$(login)=='admin'"/>
    <attribute name="email" accessibleIf="$(login)=='admin'"/>
  </element>
</srcSchema>
```

主要屬性為：

* **[!UICONTROL visibleIf]**：隱藏中繼資料中的欄位，因此無法在結構描述檢視、資料行選取或[運算式產生器](../../v8/start/filter-conditions.md#list-of-functions)中存取它們。 但這不會隱藏任何資料，如果手動在運算式中輸入欄位名稱，則會顯示值。
* **[!UICONTROL accessibleIf]**：隱藏產生的查詢中的資料（以空白值取代）。 如果visibleIf空白，則會取得與&#x200B;**[!UICONTROL accessibleIf]**&#x200B;相同的運算式。

在Campaign中使用此屬性的後果如下：

* 將不會使用主控台中的一般查詢編輯器顯示資料。
* 資料不會顯示在概述清單和記錄清單（主控台）中。
* 詳細檢視中的資料將變成唯讀。
* 資料只能在篩選器中使用（這表示使用某些二分法策略，您仍然可以猜測值）。
* 任何使用受限制欄位建立的運算式也會受到限制： lower(@email)會變得像@email一樣可供存取。
* 在工作流程中，您可以將受限制的欄新增至目標母體，作為轉變的額外欄，但Adobe Campaign使用者仍無法存取。
* 將目標母體儲存在群組（清單）中時，所儲存欄位的特性與資料來源相同。
* 依預設，JS程式碼無法存取資料。

>[!IMPORTANT]
>
>在關鍵引數（例如複合索引鍵中的引數）上使用&#x200B;**accessibleIf**&#x200B;屬性可能會導致使用者因隱藏資料而無法讀取資料的錯誤。 這可能會導致查詢失敗或意外的行為。 確保基本引數可供存取，以避免中斷。

## 建議 {#recommendations}

在每次傳遞中，電子郵件地址都會複製到&#x200B;**[!UICONTROL broadLog]**&#x200B;和&#x200B;**[!UICONTROL forecastLog]**&#x200B;資料表中：因此，這些欄位也需要受到保護。

以下為實作此專案的記錄表擴充功能範例：

```xml
<srcSchema entitySchema="xtk:srcSchema" extendedSchema="nms:broadLogRcp" img="nms:broadLog.png"
           label="Recipient delivery logs" labelSingular="Recipient delivery log"
           name="broadLogRcp" namespace="sec" xtkschema="xtk:srcSchema">
  <element img="nms:broadLog.png" label="Recipient delivery logs" labelSingular="Recipient delivery log"
           name="broadLogRcp">
    <attribute accessibleIf="$(login)=='admin'" name="address"/>
  </element>
</srcSchema>
<srcSchema desc="Delivery messages being prepared." entitySchema="xtk:srcSchema"
           extendedSchema="nms:tmpBroadcast" img="" label="Messages being prepared"
           labelSingular="Message" name="tmpBroadcast" namespace="sec" xtkschema="xtk:srcSchema">
  <element desc="Delivery messages being prepared." label="Messages being prepared"
           labelSingular="Message" name="tmpBroadcast">
    <attribute accessibleIf="$(login)=='admin'" name="address"/>
  </element>
</srcSchema>
<srcSchema entitySchema="xtk:srcSchema" extendedSchema="nms:excludeLogRcp" img="nms:excludeLog.png"
           label="Recipient exclusion logs" labelSingular="Recipient exclusion log"
           name="excludeLogRcp" namespace="sec" xtkschema="xtk:srcSchema">
  <element img="nms:excludeLog.png" label="Recipient exclusion logs" labelSingular="Recipient exclusion log"
           name="excludeLogRcp">
    <attribute accessibleIf="$(login)=='admin'" name="address"/>
  </element>
</srcSchema>
```

>[!CAUTION]
>
>此限制僅適用於非技術使用者，且不會隔離資料：具有相關許可權的技術使用者可以擷取資料。
