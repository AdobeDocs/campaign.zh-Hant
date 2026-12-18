---
title: 變更您的預設收件者表格
description: 瞭解如何使用自訂收件者表格
feature: Custom Resources, Profiles, Configuration
version: Campaign v8, Campaign Classic v7
role: User, Developer
level: Intermediate, Experienced
exl-id: 0b71c76b-03d9-4023-84fc-3ecc0df9261b
TQID: 'https://experienceleague.adobe.com/W67Z2xVEBDpju5xlL2WiE5ZTzvrFmhuByMvfPb4x6nM'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
  - id: afa4204e-6d08-4e29-bc35-26aafb656d48
    internal-label: Profiles and audiences
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: a2002dba-5e37-4dff-8e04-1cc3ec73558c
    internal-label: Custom resources
  - id: f529d0bd-1401-4c88-9833-43228cc1d40f
    internal-label: Profiles
  - id: a14877cc-63b1-41d9-bf0b-5f97cadd0417
    internal-label: Configuration guidelines
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '686'
ht-degree: 2%
---
# 使用自訂收件者表格{#gs-ac-custom-recipient}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解何時使用自訂收件者表格，以便避免任何進出Campaign資料庫的更新資料流、如何設定執行個體，以及套用哪些建議和限制。

>[!ENDSHADEBOX]

Adobe Campaign隨附內建的設定檔資料表： **nmsRecipient**。 此表格有許多預先定義的欄位和表格，可以輕鬆擴充。 在[內建設定檔資料表](datamodel.md#ootb-profiles)中進一步瞭解此資料表。

內建表格擴充功能提供靈活性，但不允許移除某些未使用的欄位或連結。 因此，當您的資料模型與Campaign內建的收件者表格結構完全不同，或您有大量設定檔時，使用自訂收件者表格可能是很好的選項。  不過，此方法在實作時需要特別注意。

使用自訂（或外部）收件者表格，可讓Campaign處理來自外部資料庫的資料，作為傳遞的一組設定檔。 它可讓您：

* 避免任何往來於Campaign資料庫的更新流：此資料表的資料可直接透過代管它的資料庫引擎更新。
* 讓在現有資料庫上操作的程式保持不變。
* 使用具有非標準結構的設定檔資料庫，並使用單一例項傳遞至儲存在具有各種結構的各種表格中的設定檔。
* 更新Campaign資料庫時，請避免任何變更或維護。
* 當您不需要內建收件者表格的大部分欄位，或資料庫模型未以收件者為中心時，請避免使用內建收件者表格。 使用大量設定檔時，包含少量欄位的表格也比較有效率。

若要瞭解本節中介紹的材料，您必須精通熒幕和結構描述設計的原則。

## 設定您的執行個體 {#configure-custom-recipient}

下列頁面說明在Campaign中對應表格的要點、套用至根據任何表格執行傳送的設定，以及如何讓使用者查詢如內建收件者表格一樣實用的介面：

* [結構描述特性](../configuration/schema-characteristics.md)
* [目標對應](../configuration/target-mapping.md)
* [設定介面](../configuration/configuring-the-interface.md)
* [種子地址](../configuration/seed-addresses.md)
* [建立篩選器](../configuration/creating-filters.md)
* [使用工作流程建立設定檔清單](../configuration/creating-a-profile-list-with-a-workflow.md)
* [管理工作流程](../configuration/managing-workflows.md)
* [管理報告](../configuration/managing-reports.md)

## 建議和限制 {#recommendations-and-limitations}

使用自訂收件者表格有下列限制：

* Campaign不支援連結至相同broadlog和/或trackinglog結構描述的多個收件者結構描述，也稱為目標定位結構描述。 否則，這可能會導致之後資料協調出現異常。

  下圖詳細說明每個自訂收件者綱要所需的關聯式結構：

  ![](assets/custom_recipient_limitation.png)

  我們建議：

  * 將&#x200B;**[!UICONTROL nms:BroadLogRcp]**&#x200B;和&#x200B;**[!UICONTROL nms:TrackingLogRcp]**&#x200B;結構描述專用於現成可用的&#x200B;**[!UICONTROL nms:Recipientschema]**。 這兩個記錄檔表格不應連結至任何其他自訂收件者表格。
  * 為每個新的自訂收件者綱要定義專用的自訂broadlog和trackinglog綱要。 當您設定目標對應時，可以自動完成此作業。 請參閱[目標對應](../configuration/target-mapping.md)。

* 您無法使用產品中提供的標準&#x200B;**[!UICONTROL Services and Subscriptions]**。 因此，[此區段](../start/subscriptions.md)中詳細描述的整體作業並不適用。

* 與&#x200B;**[!UICONTROL visitor]**&#x200B;表格的連結無法運作。 若要使用&#x200B;**[!UICONTROL Social Marketing]**&#x200B;模組，您必須設定儲存步驟以參考正確的資料表。 同樣地，當您使用轉介函式時，必須調整標準的初始訊息傳輸範本。

* 您無法在清單中手動新增設定檔。 因此，如果沒有其他組態，[此區段](../audiences/create-audiences.md)中詳述的程式將不適用。

  >[!NOTE]
  >
  >您仍然可以使用工作流程建立收件者清單。 請參閱[使用工作流程](../configuration/creating-a-profile-list-with-a-workflow.md)建立設定檔清單。

同時檢查不同現成組態中使用的預設值：根據您使用的功能，必須執行數個調整。 例如：

* 必須重新開發某些標準報告，特別是&#x200B;**互動**&#x200B;和&#x200B;**行動應用程式**&#x200B;所提供的報告。 請參閱[管理報告](../configuration/managing-reports.md)。
* 某些工作流程活動的預設設定會參考標準收件者表格(**[!UICONTROL nms:recipient]**)。 當您使用外部收件者表格時，請變更這些設定。 請參閱[管理工作流程](../configuration/managing-workflows.md)。
* 必須調整標準&#x200B;**[!UICONTROL Unsubscription link]**&#x200B;個人化區塊。
* 必須修改標準傳遞範本的目標對應。
* V4表單與外部收件者表格不相容：您必須使用網頁應用程式。