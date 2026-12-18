---
product: campaign
title: 依儲存格列出的產品建議
description: 依儲存格列出的產品建議
feature: Workflows, Targeting Activity, Interaction
role: User
version: Campaign v8, Campaign Classic v7
exl-id: e2216dfd-1ef8-4747-b716-576fd6498fa6
TQID: 'https://experienceleague.adobe.com/rcPG-VXEtEll374z7DpQTQOcZ3MXauiZwPTwByTUSEk'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: 65702805-0026-5ca1-843a-144fa79f0883
    internal-label: Interaction
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: fcb46c0f-76e1-48bc-9dd0-fcf9d97526cf
    internal-label: Workflows
  - id: ff84ab2f-a7c2-4ced-a3c8-5113f4348d99
    internal-label: Targeting Activity
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '211'
ht-degree: 5%
---
# 依儲存格列出的產品建議{#offers-by-cell}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何選取優惠方案空間、使用篩選和限制規則定義子集，以及在「互動」中選擇每個子集的優惠方案，以便您可以指定呈現給每個區段的優惠方案。

>[!ENDSHADEBOX]

**[!UICONTROL Offers by cell]**&#x200B;活動可讓您將入站母體（例如從查詢）分配至數個區段，並指定要針對每個區段呈現的選件。

此活動只能與&#x200B;**互動**&#x200B;搭配使用。 深入瞭解[行銷活動互動 — 優惠方案管理](../../v8/interaction/interaction.md)中的優惠方案管理。

操作步驟：

1. 在指定目標母體後，新增&#x200B;**[!UICONTROL Offers by cell]**&#x200B;活動，然後開啟它。
1. 在&#x200B;**[!UICONTROL General]**&#x200B;索引標籤中，選取您要顯示優惠方案的優惠方案空間。
1. 在&#x200B;**[!UICONTROL Cells]**&#x200B;索引標籤中，使用&#x200B;**[!UICONTROL Add]**&#x200B;按鈕指定不同的子集：

   * 使用可用的篩選和限制規則指定子集母體。
   * 接著，選取您要呈現給子集的選件。 可用的優惠方案是在上一步驟中選取的優惠方案空間上符合資格的優惠方案。

     ![依儲存格區分之優惠方案的子集視窗：篩選和記錄限制選項、優惠方案空間和優惠方案清單。](assets/int_offer_per_cell1.png)

1. 然後，設定與您所選管道對應的傳送活動。 請參閱[跨通道傳遞](cross-channel-deliveries.md)。
