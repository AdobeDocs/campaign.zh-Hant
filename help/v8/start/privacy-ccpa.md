---
title: 選擇退出個人資訊銷售 (CCPA)
description: 瞭解如何在Adobe Campaign中儲存及追蹤選擇退出個人資料銷售
feature: Privacy
role: Admin
level: Beginner
exl-id: 8e308a9f-14a4-4a25-9fd0-8d4bdbcf74ce
version: Campaign v8, Campaign Classic v7
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a7760dfc-5c44-4d77-bb68-c50b1e265c93
    internal-label: Security and privacy
subfeature_v2:
  - id: ac9c0a9c-8a76-4419-bd64-9c34c5782666
    internal-label: Privacy
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
source-git-commit: 328a684d48416caff692ff4348b3fda82a7a3e4a
workflow-type: tm+mt
source-wordcount: '705'
ht-degree: 71%
---
# 選擇退出個人資訊銷售 (CCPA) {#sale-of-personal-information-ccpa}



**加州消費者隱私保護法 (CCPA)** 為加州居民提供新的個資權利，並對在加州經營業務的特定實體賦予資料保護責任。

GDPR 和 CCPA 都很常使用存取及刪除要求的設定與使用情況。 本節說明專屬於 CCPA 的選擇退出個人資訊銷售。

除了 Adobe Campaign 提供的[同意管理](../config/security.md#consent)工具以外，您還可以追蹤消費者是否選擇退出個人資訊銷售。

聯絡人可以透過您的系統決定不允許將其個人資訊銷售給第三方。 您將可在 Adobe Campaign 中儲存及追蹤此資訊。

為了達到此目的，您需要延伸「輪廓」表格並新增&#x200B;**[!UICONTROL Opt-Out for CCPA]**&#x200B;欄位。

>[!IMPORTANT]
>
>您身為資料控制方，有責任接收資料主體的要求並追蹤 CCPA 的要求日期。 身為技術提供者，我們只提供選擇退出的方式。 有關您身為資料控制方的詳細資訊，請參閱[個人資料和角色](../config/security.md#personal-data)。

## 先決條件 {#ccpa-prerequisite}

若要利用此資訊，您需要在Adobe Campaign中建立此欄位。 為此，您將向 **[!UICONTROL Recipient]** 表格新增一個布林欄位。 建立新欄位時，Campaign API 會自動支援該欄位。

如果您使用自訂收件者表格，您也需要執行此作業。

有關如何建立新欄位的詳細資訊，請參閱[結構描述版本文件](https://experienceleague.adobe.com/zh-hant/docs/campaign/campaign-v8/developer/schemas-forms/schemas){target="_blank"}。

>[!IMPORTANT]
>
>修改結構描述是敏感性作業，僅能由專家用戶執行。

1. 前往&#x200B;**[!UICONTROL Tools]** > **[!UICONTROL Advanced]** > **[!UICONTROL Add new fields]**，選擇&#x200B;**[!UICONTROL Recipients]**&#x200B;作為&#x200B;**[!UICONTROL Document type]**，然後按一下&#x200B;**[!UICONTROL Next]**。 如需將欄位新增至表格的詳細資訊，請參閱[自訂您的執行個體](../dev/customize.md)。

   ![新增欄位精靈，並將收件者選取為檔案型別。](assets/privacy-ccpa-1.png)

1. 對於&#x200B;**[!UICONTROL Field type]**，選擇&#x200B;**[!UICONTROL SQL field]**。 對於標籤，請使用&#x200B;**[!UICONTROL Opt-Out for CCPA]**。 選擇 **[!UICONTROL 8-bit integer (boolean)]** 類型並定義以下唯一&#x200B;**[!UICONTROL Relative path]**：@OPTOUCCPA。 按一下 **[!UICONTROL Finish]**。

   ![具有CCPA標籤選擇退出及@OPTOUTCCPA相對路徑的欄位建立畫面。](assets/privacy-ccpa-2.png)

   這將擴充或建立 **[!UICONTROL Recipient (cus)]** 結構描述。 按一下以驗證欄位，確認欄位已正確新增。

   ![收件者(cus)結構描述顯示CCPA欄位的新選擇退出。](assets/privacy-ccpa-3.png)

1. 按一下探索工具的&#x200B;**[!UICONTROL Configuration]** > **[!UICONTROL Input forms]**&#x200B;節點。 在&#x200B;**[!UICONTROL Recipient (nms)]**&#x200B;的「一般套件」下，新增 `<input>` 元素，並使用步驟 2 中定義的相對路徑作為 xpath 值。 如需定義表格的詳細資訊，請參閱[本節](https://experienceleague.adobe.com/zh-hant/docs/campaign/campaign-v8/developer/schemas-forms/forms){target="_blank"}。

   ```
   <input  colspan="2" type="checkbox" xpath="@OPTOUTCCPA"/>
   ```

   ![收件者輸入表單已針對CCPA選擇退出欄位新增輸入專案。](assets/privacy-ccpa-4.png)

1. 斷開連線並重新連線。 請依照下一節所述的步驟，確認收件者的詳細資料上有該欄位。

## 使用情況 {#usage}

資料控制方應負責填入欄位的值，並遵循關於資料銷售的 CCPA 準則和規則。

若要填入值，可使用數種方法：

* 編輯收件者的詳細資料，以使用Campaign的介面
* 使用 API
* 透過資料匯入工作流程

然後，您應確保絕不向任何第三方出售已選擇退出的輪廓的個人資訊。

1. 若要變更選擇退出的狀態，請前往 **[!UICONTROL Profiles and Target]** > **[!UICONTROL Recipients]**&#x200B;並選取收件者。 在 **[!UICONTROL General]** 標籤中，您會看到在上一節中設定的欄位。

   ![包含CCPA欄位選擇退出的收件者詳細資料[一般]索引標籤。](assets/privacy-ccpa-5.png)

1. 設定收件者清單以顯示選擇退出欄位。 如要瞭解如何設定清單，請參閱[詳細文件](https://experienceleague.adobe.com/zh-hant/docs/campaign/campaign-v8/config/settings/ui-settings#customize-lists){target="_blank"}。

   ![顯示選擇退出資料行的收件者清單設定。](assets/privacy-ccpa-6.png)

1. 您可以按一下該欄位，以依據選擇退出資訊來排序收件者。 您也可以建立篩選，只顯示已選擇退出的收件者。 如需篩選器的詳細資訊，請參閱[Campaign v8 （主控台）檔案](https://experienceleague.adobe.com/zh-hant/docs/campaign/campaign-v8/audience/create-filters){target=_blank}。


   ![依選擇退出欄排序的收件者清單。](assets/privacy-ccpa-7.png)
