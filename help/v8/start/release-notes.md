---
title: Campaign v8 發行說明
description: 最新的 Campaign v8 版本
feature: Release Notes
exl-id: 7cf8111d-9f3a-46a4-813a-d4e43a1d1471
TQID: 'https://experienceleague.adobe.com/Zdo52RLQFbxlRNgE54yLDn3yAMmmOqxKyRhnCJa0Xwg'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: e5e477db-ebc7-4368-ab0f-4d8fc2aed405
    internal-label: Release notes
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
source-git-commit: 0e565f6ff87e1b345e6a171422fb18a47814c31d
workflow-type: tm+mt
source-wordcount: '220'
ht-degree: 23%
---
# 最新版本 {#latest-release}

本頁面列出 Campaign v8 (主控台) **最新版本**&#x200B;中的新功能、改善和修正。 在[此頁面](upgrades.md)進一步了解 Campaign 行銷活動發布、版本和更新。 本文件的先前版本區段將列出其他版本。

## 第8.10.1發行版本 {#release-8-10-1}

>[!NOTE]
>
>版本8.10.1為有限可用性(LA)版本。

_2026年11月26日_

### 功能 {#features-8-10-1}

<!--
* **Secure storage of encryption keys**: The XtkKey and XtkSecretKey encryption keys are now moved out of the Campaign database to a dedicated secure key store, separating encryption keys from the data they protect. Compatibility with existing encrypted data is preserved. This feature is disabled by default. Contact Adobe to enable it. (NEO-98166)
* **Encryption of stored personal data (PII)**: This release adds encryption for supported delivery-related PII, including preparation data, quarantines and real-time event data, across FFDA Marketing, Mid-sourcing and Message Center instances. It uses securely managed encryption keys and works with the encryption you already use for the tables you own. This opt-in feature is disabled by default. Contact Adobe to enable it. It is currently not supported on non-FFDA instances or instances with Dynamic Reporting enabled. (NEO-97802)
-->
* **連結結構描述讀取篩選**：結構描述層級讀取限制現在也套用至透過連結結構描述存取的資料，包括工作流程查詢和擴充。 以前，這些篩選器僅在受保護的結構是主要查詢維度時套用。 此功能預設為停用。 若要在執行個體上啟用它，請建立值為1的&#x200B;**FeatureFlag_XtkQuery_ApplySysFilterOnLinks**&#x200B;選項。 (NEO-86385)

### 功能改進 {#improvements-8-10-1}

* Amazon S3上傳的記憶體使用量已降低。 多部分上傳資料現在直接從磁碟串流，而非緩衝在記憶體中，以防止記憶體使用量隨著匯出檔案的大小而增加。 (NEO-96666)
* 行銷活動執行已改善。 已開始、重試、暫停或取消的連續傳遞不再計為正在執行的工作，以避免行銷活動執行中的不必要延遲。 (NEO-98699)

### 修正 {#fixes-8-10-1}

* 修正含有小數HTML字元參照之連結的「熱點點按」報表中遺漏覆蓋圖的問題。 實際的點選追蹤和計數不受影響。 (NEO-95898)
