---
product: campaign
title: 傳遞控制
description: 進一步瞭解傳遞控制工作流程活動
feature: Workflows
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 09fe638d-5e1c-49d1-9196-6300c1e56703
TQID: 'https://experienceleague.adobe.com/C-BZfQ-iFGx5GJu1iEfUci-IJa6zBHQYkQe0Rii4agw'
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
source-wordcount: '215'
ht-degree: 4%
---
# 傳遞控制{#delivery-control}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何開始、暫停或停止傳遞，並產生外站轉變，以避免在啟動時重複先前工作流程活動已執行的步驟。

>[!ENDSHADEBOX]

**傳遞控制**&#x200B;型別動作可讓您開始、暫停或停止傳遞。

這可以是轉變中指定的傳遞、明確選取的傳遞或指令碼計算的傳遞。 如需詳細資訊，請參閱[傳遞](delivery.md)。

![傳遞的傳遞控制活動已在轉換中指定，動作開始並產生出站轉換](assets/edit_diffusion_act.png)

如果您選取&#x200B;**[!UICONTROL Start]**，活動將會執行啟動傳送所需的所有步驟（目標計算、內容準備、傳送）。 如果先前的工作流程活動已執行其中某些步驟，則不會再執行這些步驟。 例如，如果目標估計已由&#x200B;**[!UICONTROL Delivery]**&#x200B;型別活動（請參閱[傳送](delivery.md)）執行，**[!UICONTROL Act on the delivery]**&#x200B;活動將啟動其餘步驟（內容準備和傳送）。

可以使用以下選項：

* **[!UICONTROL Generate an outbound transition]**

  建立將在執行結束時啟用的出站轉變。 您可以選擇是否要擷取傳出傳遞的目標。

* **[!UICONTROL Processing errors]**

  請參閱[處理錯誤](monitor-workflow-execution.md#processing-errors)。

## 輸入引數 {#input-parameters}

* deliveryId

  傳遞識別碼（如果選取的動作是&#x200B;**[!UICONTROL Specified in the transition]**）。
