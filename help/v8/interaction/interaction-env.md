---
title: 使用Campaign互動環境
description: 瞭解如何建立Campaign互動環境
feature: Interaction, Offers
role: User, Admin
level: Beginner
exl-id: 31f38870-1781-4185-9022-d4fd6a31c94a
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/SQgbIgxLE5Ef10i6wI07XBeEgBsTpxpMrFIMjgv5Lwo'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: 65702805-0026-5ca1-843a-144fa79f0883
    internal-label: Interaction
  - id: ea08db70-4682-59a2-9408-9aedd9548e07
    internal-label: Offers
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '516'
ht-degree: 1%
---
# 使用環境{#work-with-environments}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解Design和Live環境如何運作，以及如何建立匿名互動的環境，讓連絡人根據此連絡人是否識別而可以使用不同的優惠方案。

>[!ENDSHADEBOX]

## 即時和設計環境{#live-design-environments}

互動適用於兩種型別的優惠方案環境：

* **[!UICONTROL Design]**&#x200B;優惠方案環境，其中包含正在編輯且可以變更的優惠方案。 這些優惠方案尚未經過核准週期，因此不會傳送給連絡人。
* **[!UICONTROL Live]**&#x200B;優惠方案環境包含向連絡人展示的已核准優惠方案。 此環境中的選件是唯讀的。

![總管樹狀結構，包含設計和即時優惠方案環境，每個環境都包含優惠方案空間和管理資料夾。](assets/offer_environments_overview_001.png)

每個&#x200B;**[!UICONTROL Design]**&#x200B;環境都連結到&#x200B;**[!UICONTROL Live]**&#x200B;環境。 當優惠方案完成時，其內容和適用性規則會受限於核准週期。 此週期完成後，相關選件會自動部署至&#x200B;**[!UICONTROL Live]**&#x200B;環境。 從現在開始，該檔案將可供傳送。

依預設，Campaign會提供&#x200B;**[!UICONTROL Design]**&#x200B;環境以及連結至它的&#x200B;**[!UICONTROL Live]**&#x200B;環境。 兩個環境都已預先設定為以[內建的收件者資料表](../dev/datamodel.md#ootb-profiles)為目標。

>[!NOTE]
>
>若要鎖定收件者表格，您必須使用目標對應助理員來建立環境。 [了解更多資訊](#creating-an-offer-environment)。

![設計環境一般索引標籤，其中的[設計]型別及其[連結的即時環境]欄位已反白顯示。](assets/offer_environments_overview_002.png)

傳遞管理員只能檢視&#x200B;**[!UICONTROL Live]**&#x200B;環境並利用選件來傳遞它們。 優惠方案管理員可以檢視及使用&#x200B;**[!UICONTROL Design]**&#x200B;環境，以及檢視&#x200B;**[!UICONTROL Live]**&#x200B;環境。 [了解更多](interaction-operators.md)

## 建立匿名互動的環境{#create-an-offer-environment}

依預設，Campaign附帶內建環境，可鎖定收件者表格（已識別的優惠）。 若要鎖定其他表格（例如造訪您網站進行傳入互動的匿名設定檔），您必須更新設定。

請遵循以下步驟：

1. 瀏覽至&#x200B;**[!UICONTROL Administration]** > **[!UICONTROL Campaign management]** > **[!UICONTROL Target mappings]**，用滑鼠右鍵按一下您要使用的目標對應並選取&#x200B;**[!UICONTROL Actions]** > **[!UICONTROL Modify the options of the targeting dimension]**。

   ![目標對應清單包含[動作]功能表和[修改所選目標維度的選項]。](assets/offer_env_anonymous_001.png)

1. 按一下&#x200B;**[!UICONTROL Next]**，選取&#x200B;**[!UICONTROL Generate a storage schema for propositions]**&#x200B;選項，然後按一下&#x200B;**[!UICONTROL Save]**。

   精靈的![擴充功能步驟，產生所選主張的儲存結構描述。](assets/offer_env_anonymous_002.png)

   >[!NOTE]
   >
   >如果已核取選項，請取消核取該選項，然後重新核取它。

1. Adobe Campaign使用先前啟用的目標對應中的目標定位資訊，建立兩個環境 — **[!UICONTROL Design]**&#x200B;和&#x200B;**[!UICONTROL Live]**。 環境已預先設定目標定位資訊。

如果您已啟用&#x200B;**[!UICONTROL Visitor]**&#x200B;對應，系統會自動在環境的&#x200B;**[!UICONTROL General]**&#x200B;索引標籤中勾選&#x200B;**[!UICONTROL Environment dedicated to incoming anonymous interactions]**&#x200B;方塊。

此選項可讓您啟用匿名互動的特定功能，尤其是在設定環境優惠方案空間時。 您也可以設定選項來讓您從「已識別」環境切換至「匿名」環境。

例如，您可以將收件者環境優惠方案空間（已識別的連絡人）與符合訪客環境（未識別的連絡人）的優惠方案空間連結。 如此一來，聯絡人便可獲得不同的優惠方案，具體取決於是否識別此聯絡人。 如需詳細資訊，請參閱[建立優惠方案空間](interaction-offer-spaces.md)。

![訪客設計和即時環境，並核取專用於傳入匿名互動的選項。](assets/offer_env_anonymous_003.png)

>[!NOTE]
>
>如需傳入頻道上匿名互動的詳細資訊，請參閱[匿名互動](anonymous-interactions.md)。
