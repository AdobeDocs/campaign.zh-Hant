---
product: campaign
title: 等待
description: 進一步瞭解等待工作流程活動
feature: Workflows
version: Campaign v8, Campaign Classic v7
exl-id: a9bcb214-5c87-4b26-804a-22b868905022
TQID: 'https://experienceleague.adobe.com/pCmFiYzA61DTXdDZCO14diygPbfuvZkXIbKVgbtXmQQ'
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
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '241'
ht-degree: 0%
---
# 等待{#wait}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何將「等待」活動延遲從幾秒設定為數月，並以您選擇的單位輸入持續時間，而不會封鎖其他工作的執行。

>[!ENDSHADEBOX]

**等待**&#x200B;活動會在延遲數秒到幾個月之間的任何時間後啟動其轉變。 等待任務不會阻礙其他任務的執行；當此任務擱置時，工作流程可以並行執行任務。

您可以使用編輯器輸入標籤和等待時間，如以下範例所示：

![標籤為Wait 90s且持續時間為1m 30s的Wait活動編輯器。](assets/edit_wait.png)

在&#x200B;**[!UICONTROL Duration]**&#x200B;欄位中，值可以您選擇的單位表示： （根據運運算元的地區設定）：

* 如果未指定地區設定： **s**&#x200B;代表秒數，**m**&#x200B;代表分鐘，**h**&#x200B;代表小時，**d**&#x200B;代表天，**y**&#x200B;代表年。 核準時，值會自動轉換為最易讀的單位。

  預設單位是日(**d**)。

* 舉例來說，若地區設定設為&#39;Français&#39;： **s**&#x200B;代表秒數，**mn**&#x200B;代表分鐘，**h**&#x200B;代表小時，**j**&#x200B;代表天，**m**&#x200B;代表月，**a**&#x200B;代表年。 在核準時，值會自動轉換為最易讀的單位，如上述範例中的&#x200B;**90s**&#x200B;已轉換為&#x200B;**1mn 30s**。

  預設單位是日(**d**)。
