---
title: 開始使用Adobe Campaign Analytics報表
description: 瞭解如何建立多維度資料集
feature: Reporting
role: Developer
level: Beginner
exl-id: f57f3074-981f-4bcf-9274-7908cd00a4a2
TQID: 'https://experienceleague.adobe.com/rWE0PPnY4uRgpGy9a-cucZFSGnRyaI9IwwjJFmvYY9s'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c309ee4e-82e4-4f7e-b608-ef345678c34e
    internal-label: Dynamic reporting
subfeature_v2:
  - id: b3a4149f-2b3a-44d1-894e-e3ac4c77fb47
    internal-label: Reporting interface
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
source-git-commit: 12916e1a607c3026f5938a301fcfb634fcb5c5cb
workflow-type: tm+mt
source-wordcount: '565'
ht-degree: 12%
---
# 開始使用行銷活動分析報告 {#gs-cube}

Adobe Campaign隨附直覺式資料探索工具，可用來建立動態報表。

使用行銷分析功能來分析和測量資料、計算統計資料、簡化和最佳化報告建立和計算。 您可以建立報告並建置目標母體，然後將它們儲存到清單中，以便用於Adobe Campaign中的目標定位或細分任務。

您可以擴充資料庫的探索和分析能力，同時讓最終使用者更容易設定報告和表格：他們只需在建立其報告或表格時，選取現有的（全設定好的）多維度資料集，以處理計算、測量和統計數據。

立方體是用來產生某些內建報告，包括[傳遞報告](delivery-reports.md) （傳遞追蹤、點選、開啟等）。

>[!NOTE]
>
>根據您的資料拓撲（FDA或FFDA），可將立方結構儲存在Snowflake中，這可以提高分析查詢的效能。 單一Cube無法結合本機資料庫和Snowflake的資料。


建立並設定多維度資料集後，便可以用於報告查詢方塊和網頁應用程式； 可以在樞紐分析表內使用及操作多維度資料集。

使用Campaign Marketing Analytics模組可以：

1. 建立立方結構和指標

   * 將資料彙總並儲存在工作表中，以根據使用者需求預先計算指標，
   * 減少用於報告和查詢的各種計算中所涉及的資料量，從而大幅最佳化指標計算時間，
   * 簡化資料存取，讓使用者能根據各種維度操控資料（不論資料是否已預先彙總）。

   如需詳細資訊，請參閱[建立指標](cube-indicators.md)。

1. 建立樞紐分析表並探索資料

   * 探索計算的資料、設定的測量、
   * 選取要顯示的資料及其顯示模式，
   * 個人化所使用的測量與指標，
   * 為非技術背景的使用者提供互動式分析工具。

   如需詳細資訊，請參閱[使用立方體來探索資料](cube-tables.md)。

1. 使用在Cube中計算和聚總的資料，建置查詢。
1. 識別母體並在清單中加以參照。

## 術語 {#terminology}

以下列出使用立方體時的具體辭彙。

* **Cube** - Cube是多維度資訊的表示法：它為使用者提供專為互動式資料分析設計的結構。

* **事實資料表/結構描述** — 事實資料表（或事實結構描述）包含分析所依據的原始資料或基本資料。 這些主要是大型磁碟區表格（可能有連結表格），可能會有較長的計算。 例如，事實表格可以是：broadlog表格、purchase表格等。

* **Dimension** — 維度可讓您將資料分成多個群組：建立之後，維度就會當作分析軸。 在大多數情況下，會針對指定維度定義數個層級。 例如，對於暫時維度，層次將為月、日、小時、分鐘等。這組層級代表維度階層，並可啟用各種層級的資料分析。

* **量化** — 對於某些欄位，您可以定義量化為群組值，使其更容易讀取資訊。 量化會套用至層級。 建議您在可能有許多不同值時定義量化。

* **量值** — 最常見的量值是總和、平均值、最大值、最小值、標準差等。可以計算度量：例如，優惠的接受率是提供優惠的次數與接受次數的比率。
