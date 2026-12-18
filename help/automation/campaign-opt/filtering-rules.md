---
product: campaign
title: 設定篩選規則
description: 瞭解如何設定篩選規則
feature: Typology Rules
version: Campaign v8, Campaign Classic v7
exl-id: 17507cdf-211f-4fa2-abb9-33d4f6dc47bb
TQID: 'https://experienceleague.adobe.com/4dOJKJq9bGT93592ugAfrbQU27OBBpUp25QRpzDqtW0'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: c858a28b-ea19-49b0-8d48-828717fad89c
    internal-label: Prepare and test messages
subfeature_v2:
  - id: e5fb657f-3c0a-4fcc-9980-3589a23ab4de
    internal-label: Typology rules
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: aac46a68179f8261bd6a985beee8eb9853e5ebca
workflow-type: tm+mt
source-wordcount: '693'
ht-degree: 0%
---
# 篩選規則{#filtering-rules}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何建立篩選規則，以根據查詢中定義的條件排除訊息、在連結的傳遞或傳遞大網中設定條件，以及使用篩選型別。

>[!ENDSHADEBOX]

使用篩選規則，根據查詢中定義的條件來選取要排除的訊息。 這些規則會連結至目標維度。

篩選規則可以連結到其他型別的規則（控制、壓力等） 在型別中，或分組在專用的&#x200B;**篩選**&#x200B;型別中。 [了解更多資訊](#create-and-use-a-filtering-typology)。

## 建立篩選規則 {#create-a-filtering-rule}

例如，您可以篩選新聞稿訂閱者，以防止將通訊傳送給未成年的收件者。

若要定義此篩選，請套用下列步驟：

1. 瀏覽至Campaign匯出程式的&#x200B;**[!UICONTROL Administration > Campaign management > Typology management > Typology rules]**&#x200B;資料夾，然後按一下&#x200B;**新增**&#x200B;圖示以建立型別規則。
1. 建立適用於所有管道的&#x200B;**[!UICONTROL Filtering]**&#x200B;型別規則。

   ![新的型別規則，在[頻道]清單中選取[篩選]作為規則型別和[所有頻道]選項。](assets/campaign_opt_create_filter_01.png)

1. 從&#x200B;**篩選器**&#x200B;索引標籤將預設目標維度變更為&#x200B;**訂閱** (**nms:subscription**)。

   ![篩選標籤，其中訂閱(nms)結構描述已選取為目標維度。](assets/campaign_opt_create_filter_02.png)

1. 使用&#x200B;**[!UICONTROL Edit the query from the targeting dimension...]**&#x200B;連結建立篩選器。

   ![編輯篩選查詢對話方塊，目標型別步驟，已選取篩選條件。](assets/campaign_opt_create_filter_03.png)

1. 依收件者年齡篩選並儲存篩選條件。

   ![條件年齡（收件者/@age）大於18的編輯篩選查詢對話方塊。](assets/campaign_opt_create_filter_03b.png)

1. 從&#x200B;**型別**&#x200B;索引標籤，將此規則連結至行銷活動型別並儲存。

   ![篩選規則的[型別]索引標籤，其中已選取[新增型別]對話方塊和[新聞稿]型別。](assets/campaign_opt_create_filter_04.png)

在傳送中使用此規則時，系統會自動排除未成年訂閱者。 特定訊息會指出何時套用規則：

![套用排除位址和排除網域規則的行上具有箭頭的傳遞分析記錄。](assets/campaign_opt_create_filter_05.png)

## 設定篩選規則的條件 {#condition-a-filtering-rule}

您可以根據連結的傳遞或傳遞大網限制篩選規則的應用程式欄位。

若要這麼做，請前往型別規則的&#x200B;**[!UICONTROL General]**&#x200B;標籤，選取要套用的限制型別，並建立篩選器。
<!--
![](assets/campaign_opt_create_filter_06.png)
-->


在此情況下，即使規則已連結至所有傳送，它僅會套用至符合已定義篩選條件的那些傳送。

>[!NOTE]
>
>型別與篩選規則可用於&#x200B;**[!UICONTROL Delivery outline]**&#x200B;活動的工作流程。 [了解更多資訊](../workflow/delivery-outline.md)。

## 建立並使用篩選型別 {#create-and-use-a-filtering-typology}

您可以建立&#x200B;**[!UICONTROL Filtering]**&#x200B;型別：它們只包含篩選規則。

![型別清單設為[篩選]的型別，其[規則]索引標籤列出要套用的篩選規則。](assets/campaign_opt_create_typo_filtering.png)

選取目標時，這些特定型別可以連結至傳遞：在傳遞精靈中，按一下&#x200B;**[!UICONTROL To]**&#x200B;連結，然後按一下&#x200B;**[!UICONTROL Exclusions]**&#x200B;索引標籤。

![Select目標對話方塊，「排除專案」索引標籤，並在「篩選規則」底下具有「新增篩選規則」連結。](assets/campaign_opt_apply_typo_filtering.png)

然後選取要套用至傳遞的篩選型別。 若要這麼做，請按一下&#x200B;**[!UICONTROL Add]**&#x200B;按鈕並選取要套用的型別。

您也可以透過此索引標籤直接連結篩選規則，而不需將其分組在型別中。 要執行此操作，請使用視窗的下半部。

![排除索引標籤，其中包含篩選型別及透過兩個[新增]按鈕新增的篩選規則。](assets/campaign_opt_select_typo_filtering.png)

>[!NOTE]
>
>只有型別和篩選規則可在選取視窗中使用。
>
>這些設定可在傳遞範本中定義，以自動套用至使用範本建立的所有新傳遞。
>

## 預設傳遞能力排除規則 {#default-deliverability-exclusion-rules}

預設提供兩種篩選規則： **[!UICONTROL Exclude addresses]** ( **[!UICONTROL addressExclusions]** )和&#x200B;**[!UICONTROL Exclude domains]** ( **[!UICONTROL domainExclusions]** )。 在電子郵件分析期間，這些規則會將收件者電子郵件地址與包含在加密全域隱藏清單（在傳遞能力執行個體中管理）中的禁止地址或網域名稱進行比較。 如果有相符專案，則不會傳送訊息給該收件者。

這是為了避免因惡意活動（尤其是使用Spamtrap）而加入封鎖清單。 例如，如果使用Spamtrap透過您的網路表單進行訂閱，則會自動傳送確認電子郵件給該Spamtrap，而您的地址會自動新增至封鎖清單中。

>[!NOTE]
>
>全域隱藏清單中包含的位址和網域名稱會隱藏。 傳遞分析記錄中只會指出已排除的收件者數量。
