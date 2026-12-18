---
title: 使用目標對應
description: 瞭解如何使用及建立目標對應
feature: Audiences, Profiles
role: User, Developer
level: Beginner, Intermediate
exl-id: 5256fc15-1878-4064-9c75-7876a3826b83
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/ArJJi775HkzlpPOu-SoKg8UTcYTperTC1ySmXrHHpJg'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: b82389f8-9b5e-4083-8e3b-3cef299fb8b9
    internal-label: Schemas
  - id: afa4204e-6d08-4e29-bc35-26aafb656d48
    internal-label: Profiles and audiences
subfeature_v2:
  - id: cfc95e9b-b035-4403-a6a9-b27a8a053a37
    internal-label: PI
  - id: d6330382-c886-4f7a-a4f7-74e3f36c0d9c
    internal-label: Audiences
  - id: f529d0bd-1401-4c88-9833-43228cc1d40f
    internal-label: Profiles
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '484'
ht-degree: 4%
---
# 使用目標對應{#gs-target-mappings}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何檢閱內建的目標對應並建立自訂目標對應，以便在自訂收件者表格或其他篩選維度上鎖定傳送。

>[!ENDSHADEBOX]

根據預設，電子郵件和簡訊傳遞範本的目標為&#x200B;**[!UICONTROL Recipients]**。 因此，它們的目標對應使用&#x200B;**nms:recipient**&#x200B;資料表的欄位。

對於推播通知，預設的目標對應是連結到收件者資料表的&#x200B;**訂閱者應用程式(nms:appSubscriptionRcp)**。

您可以針對傳遞使用其他目標對應，或建立新的目標對應。

## 內建目標對應 {#ootb-mappings}

Adobe Campaign隨附下列內建目標對應：

| 名稱 | 使用至 | 結構描述 |
|---|---|---|
| 收件者 | 傳遞給收件者（內建收件者表格） | nms:recipient |
| 訪客 | 傳遞給已透過轉介（病毒式行銷）針對例如收集設定檔的訪客。 | nms:visitor |
| 訂閱 | 傳遞給已訂閱資訊服務（例如電子報）的收件者 | nms:subscription |
| 訪客訂閱 | 傳遞給訂閱資訊服務的訪客 | nms:visitorSub |
| 運算子 | 傳遞給Adobe Campaign操作者 | nms:operator |
| 外部檔案 | 透過包含傳遞所需所有資訊的檔案傳遞 | 沒有連結的結構描述，沒有輸入目標 |
| 訂閱者應用程式 | 傳遞給已訂閱應用程式的收件者 | nms:appSubscriptionRcp |


## 建立目標對應 {#new-mapping}

您也可以建立目標對應。 例如，在下列情況下，您可能需要新增自訂目標對應：

* 您使用自訂收件者表格，
* 您可以設定與目標對應畫面上內建目標維度不同的篩選維度。

在[變更您的預設收件者表格](../dev/custom-recipient.md)中進一步瞭解自訂收件者表格。

Adobe Campaign目標對應建立精靈會協助您建立使用自訂目標對應所需的所有結構描述。

1. 從Adobe Campaign總管瀏覽至&#x200B;**[!UICONTROL Administration]** `>` **[!UICONTROL Campaign Management]** `>` **[!UICONTROL Target mappings]**。

1. 建立新的目標對應，並選取您的自訂結構描述作為目標維度。

   ![新目標對應精靈的Select目標維度步驟，包含「標籤使用者端」和「目標維度合約」。](assets/new-target-mapping.png)


1. 表示儲存設定檔資訊的欄位：姓氏、名字、電子郵件、地址等。

   ![編輯地址表單步驟，其中每個傳遞位址列位（例如電子郵件）都連結到新維度的欄位。](assets/wf_new_mapping_define_join.png)

1. 指定資訊儲存的引數，包括可輕鬆識別的擴充功能結構描述的尾碼。

   ![儲存步驟，包含用於儲存排除專案和訊息的名稱空間、擴充功能結構描述尾碼和排除專案選項。](assets/wf_new_mapping_define_names.png)

   您可以選擇是否要儲存排除專案(**excludelog**)、包含訊息(**broadlog**)或是在個別的資料表中。

   您也可以選擇是否要管理此傳遞對應(**trackinglog**)的追蹤。

1. 然後選取要考慮的擴充功能。 擴充功能型別取決於您的Campaign設定和附加元件。

   ![擴充功能步驟，在優惠方案引擎下選取產生主張的儲存結構描述選項。](assets/wf_new_mapping_define_extensions.png)

   按一下&#x200B;**[!UICONTROL Save]**&#x200B;按鈕以啟動傳遞對應建立：所有連結表格都會根據選取的引數自動建立。
