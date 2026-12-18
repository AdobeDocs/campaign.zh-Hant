---
product: campaign
title: 分支
description: 進一步瞭解分支工作流程活動
feature: Workflows
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 7b94776c-2478-4e12-82a6-c94be12e7e22
TQID: 'https://experienceleague.adobe.com/QdPwfYOVGD1YUdYSyTNHzvbTcg6WRwEprcYGjTXU-ls'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: fcb46c0f-76e1-48bc-9dd0-fcf9d97526cf
    internal-label: Workflows
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '411'
ht-degree: 2%
---
# 分支{#fork}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何設定Fork活動、以AND-join聯結其外站轉變，以及區隔查詢結果，以便您可以在相同工作流程中獨立執行數個活動。

>[!ENDSHADEBOX]

您可以使用&#x200B;**[!UICONTROL Fork]**&#x200B;活動來建立多個外站轉變，並在相同工作流程中獨立執行數個活動。

>[!IMPORTANT]
>
>您在&#x200B;**[!UICONTROL Fork]**&#x200B;活動後新增的出站轉變不會同時執行。 此行為可能會影響工作流程效能。 如果您需要獨立執行數個活動，請使用&#x200B;**[!UICONTROL Fork]**&#x200B;活動。 您可以選擇在工作流程的後續部分之前加入出站活動。

若要設定&#x200B;**[!UICONTROL Fork]**&#x200B;活動及其相關活動，請遵循下列步驟：

1. 開啟&#x200B;**[!UICONTROL Fork]**&#x200B;活動並定義出站轉變的名稱和標籤。

   ![具有四個轉變的分叉活動，以及用來編輯轉變4的名稱和標籤的「轉變」視窗。](assets/s_user_segmentation_fork.png)

1. 開啟並設定每個出站轉變。
1. 或者，若要聯結出站轉變，請新增AND — 聯結活動。 [了解更多資訊](and-join.md)。

   工作流程的後續部分只會在聯結的對外轉變完成後執行。

## 範例：細分

在此範例中，會將不同的電子郵件傳送至不同的母體群組。 查詢之後會使用&#x200B;**[!UICONTROL Fork]**&#x200B;活動，以同時執行兩個動作：

* 儲存查詢結果
* 將結果分段以傳送多個傳遞

  ![分叉活動會依循兩個查詢的交集，並在清單更新活動和分割活動之前。](assets/wkf_fork_example.png)

工作流程包含下列活動：

1. **[!UICONTROL Query]**&#x200B;活動

   選取兩個人口群組：女性和巴黎人。

1. **[!UICONTROL Intersection]**&#x200B;活動

   已選取查詢結果的交集，即巴黎女性。

1. **[!UICONTROL Fork]**&#x200B;活動

   已計算的母體會儲存，並同時分成兩個群組：

   1. 18至40歲的巴黎女性
   1. 40歲以上的巴黎女性

1. **[!UICONTROL Delivery]**&#x200B;活動

   會傳送不同的電子郵件給每個母體群組。

## 使用案例：傳送生日電子郵件

在收件者生日當天會傳送定期電子郵件給收件者清單。 **[!UICONTROL Fork]**&#x200B;活動用於包含閏年2月29日出生的收件者。 [進一步瞭解](send-a-birthday-email.md)此使用案例。

![分叉活動會依循測試活動，並在兩個查詢活動之前。](assets/birthday-workflow_usecase_1.png)

## 使用案例：使用工作流程自動化內容


然後您可以設定每個出站轉變，然後視需要使用[AND — 加入](and-join.md)活動將它們聯結在一起。 如此一來，工作流程的其餘部分只會在完成&#x200B;**[!UICONTROL Fork]**&#x200B;活動的出站轉變後執行。

## 相關主題

* [合併連結活動](and-join.md)
* [使用案例：生日電子郵件](send-a-birthday-email.md)
