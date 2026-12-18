---
product: campaign
title: 設定控制規則
description: 瞭解如何設定控制規則
feature: Typology Rules
version: Campaign v8, Campaign Classic v7
exl-id: 79e442ea-f856-41bf-b065-25cb2ad2c65b
TQID: 'https://experienceleague.adobe.com/xluD-4nygREOMWZyFT6OrenJvfvFVWTVf7i6-ZoYfTI'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c858a28b-ea19-49b0-8d48-828717fad89c
    internal-label: Prepare and test messages
subfeature_v2:
  - id: e5fb657f-3c0a-4fcc-9980-3589a23ab4de
    internal-label: Typology rules
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '499'
ht-degree: 1%
---
# 控制規則{#control-rules}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何使用現成可用的規則執行一般檢查、建立控制規則，以及在SQL中輸入控制公式，以便在傳遞前保證訊息的有效性和品質。

>[!ENDSHADEBOX]

控制規則可讓您在傳送之前保證訊息的有效性和品質：字元顯示、簡訊大小、位址格式等。

一組現成的規則可讓您執行一般的檢查。 這些檢查（在介面中以粗體顯示）包括：

* **[!UICONTROL Object approval]** （電子郵件）：檢查寄件者物件與地址是否不包含特殊字元，這可能造成某些郵件代理程式發生問題。
* **[!UICONTROL URL label approval]** （電子郵件）：檢查每個追蹤URL是否有標籤。
* **[!UICONTROL URL approval]** （電子郵件）：檢查追蹤URL （是否有「&amp;」字元）。
* **[!UICONTROL Message size approval]** （行動裝置）：檢查SMS訊息的大小。
* **[!UICONTROL Validity period check]** （電子郵件）：檢查傳遞的有效期是否足夠長，以傳送所有訊息。
* **[!UICONTROL Proof size check]** （所有管道）：如果校訂目標母體超過100個收件者，則產生錯誤訊息。
* **[!UICONTROL Wave scheduling check]** （電子郵件）：如果傳遞劃分為數個批次，則檢查最後一個傳遞批次是否已排程在有效期間結束前開始。
* **[!UICONTROL Unsubscription link approval]** （電子郵件）：檢查每個內容（HTML和文字）中是否有至少一個取消訂閱（選擇退出） URL。

## 建立控制規則 {#create-a-control-rule}

您可以建立新的控制規則以符合您的需求。 若要這麼做，請建立&#x200B;**[!UICONTROL Control]**&#x200B;型別規則，並在&#x200B;**[!UICONTROL Code]**&#x200B;索引標籤的SQL中輸入控制項公式。

**範例：**

在以下範例中，我們將建立規則以防止SMS選件傳送給超過100個收件者。 此規則將連結至行銷活動型別，然後連結至可使用相關選件的SMS傳送。

應用以下步驟：

1. 建立&#x200B;**[!UICONTROL Control]**&#x200B;型別規則。 Select **[!UICONTROL Warning]**&#x200B;警示等級。

   ![型別規則建立對話方塊，「一般」標籤：控制規則型別、簡訊頻道、反白顯示警告的層級下拉式清單。](assets/campaign_opt_create_control_01.png)

1. 在&#x200B;**[!UICONTROL Code]**&#x200B;索引標籤中，輸入指令碼以套用所需的臨界值，如下所示：

   ![型別規則[程式碼]索引標籤，其指令碼會在傳遞目標超過100個連絡人時記錄警告。](assets/campaign_opt_create_control_02.png)

   如果傳送目標超過100個連絡人，此指令碼會觸發警告：

   ```
   if( delivery.FCP == false && delivery.properties.toDeliver > 100 ) { logWarning("Significant number of SMS to deliver (" + delivery.properties.toDeliver + "). Please make sure the target is correct.") return false; } return true
   ```

1. 將此規則連結至行銷活動型別，並參考相關SMS傳送中的型別。

   ![傳遞屬性，「型別」標籤：「型別」下拉式清單列出可用型別中的行動裝置（最多100個）。](assets/campaign_opt_create_control_03.png)

1. 在傳遞分析期間，會套用規則並建立警告（如適用）。

   ![傳遞分析記錄檔顯示規則+100訊息偵測到問題的警告；確認傳遞可用。](assets/campaign_opt_create_control_04.png)

   但是，傳遞仍可傳送。

   如果您提高警示等級，將無法開始傳遞。

   ![型別規則[一般]索引標籤，其層級下拉式清單已開啟，且已選取[錯誤]而非[警告]。](assets/campaign_opt_create_control_05.png)

   分析結束時，**[!UICONTROL Confirm delivery]**&#x200B;按鈕將不可用。

   ![傳遞分析記錄檔因錯誤而結束，且[確認傳遞]按鈕已停用。](assets/campaign_opt_create_control_06.png)
