---
product: campaign
title: 豐富資料
description: 進一步瞭解擴充工作流程活動
feature: Workflows, Enrichment Activity
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 3b3fa15f-b16e-42c8-a2e6-03350aee1903
TQID: 'https://experienceleague.adobe.com/QsJGsTwSeUjWCeXl8rWzlxFHdVl2HN29HA28matqZbs'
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
  - id: a643fca8-db7d-5178-8513-7b8f51dfd239
    internal-label: Enrichment Activity
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1101'
ht-degree: 0%
---
# 豐富資料{#enriching-data}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何鎖定收件者、透過「擴充」活動新增其最高競爭分數，以及依分數將其分割，以便您可以根據其最高分數傳送個人化傳遞。

>[!ENDSHADEBOX]

## 關於豐富資料 {#about-enriching-data}

此使用案例詳細說明目標工作流程中可能使用&#x200B;**[!UICONTROL Enrichment]**&#x200B;活動的方式。 如需使用&#x200B;**[!UICONTROL Enrichment]**&#x200B;活動的詳細資訊，請參閱： [擴充](enrichment.md)。

[包含自訂日期欄位的電子郵件擴充](email-enrichment-with-custom-date-fields.md)中也有有關如何使用自訂日期擴充電子郵件傳遞的使用案例。

行銷資料庫中的聯絡人會透過網頁應用程式收到參加競爭的邀請。 將在&#x200B;**[!UICONTROL Competition results]**&#x200B;表格中復原競爭的結果。 此資料表已連結至連絡人資料表(**[!UICONTROL Recipients]**)。 **[!UICONTROL Competition results]**&#x200B;表格包含下列欄位：

* 競爭名稱(@game)
* 試用編號(@trial)
* 分數(@score)

![收件者表格連結1-n至競爭結果表格，其中包含競爭名稱、試用編號和分數欄位。](assets/uc1_enrich_1.png)

在&#x200B;**[!UICONTROL Recipients]**&#x200B;資料表中找到的連絡人可以連結到&#x200B;**[!UICONTROL Competition results]**&#x200B;資料表中的數行。 這兩個資料表之間的關係為1-n型別。 以下是收件者的結果記錄檔範例：

![收件者的[競爭專案]索引標籤列出三個競爭專案結果行，並包含競爭專案名稱、試用編號和分數。](assets/uc1_enrich_2.png)

此使用案例的目的在於根據參加最新競爭的人的最高得分，將個人化傳遞傳送給他們。 得分最高的收件者會獲得第一名，得分第二高的收件者會獲得安慰獎，而所有其他收件者都會收到訊息，祝他們下次好運。

為了設定此使用案例，我們已建立下列目標定位工作流程：

![目標定位工作流程：兩個查詢會提供交集，然後是擴充與分割，最後是三個傳遞活動。](assets/uc1_enrich_3.png)

若要建立工作流程，請套用下列步驟：

1. 已將兩個&#x200B;**[!UICONTROL Query]**&#x200B;活動和一個&#x200B;**[!UICONTROL Intersection]**&#x200B;活動新增到目標新訂閱者，這些訂閱者最後進入競爭市場。
1. **[!UICONTROL Enrichment]**&#x200B;活動是用來新增儲存在&#x200B;**[!UICONTROL Competition results]**&#x200B;資料表中的資料。 將進行傳遞個人化的&#x200B;**[!UICONTROL Score]**&#x200B;欄位已新增至工作流程的工作表。
1. **[!UICONTROL Split]**&#x200B;型別活動用於根據分數建立收件者子集。
1. 針對每個子集新增&#x200B;**[!UICONTROL Delivery]**&#x200B;活動。

## 步驟1：鎖定目標 {#step-1--targeting}

第一個查詢是用來定位過去六個月內新增到資料庫的收件者。

![查詢活動篩選器建立日期(@created)在MonthsAgo(-6)當天或之後的最近訂閱者。](assets/uc1_enrich_4.png)

第二個查詢用於定位參加上次競爭的收件者。

![競爭結果上有查詢活動篩選存在，例如競爭名稱等於最弱連結。](assets/uc1_enrich_5.png)

接著會新增&#x200B;**[!UICONTROL Intersection]**&#x200B;型別活動，以定位過去六個月內新增至資料庫以及進入上次競爭的收件者。

## 步驟2：擴充 {#step-2--enrichment}

在此範例中，瞭解如何根據儲存在&#x200B;**[!UICONTROL Competition results]**&#x200B;表格中的&#x200B;**[!UICONTROL Score]**&#x200B;欄位來個人化傳遞。 此表格與收件者表格有1-n型別的關係。 **[!UICONTROL Enrichment]**&#x200B;活動用於將連結至篩選維度的資料表中的資料新增至工作流程的工作表。

1. 在擴充活動的編輯畫面中，依序選取&#x200B;**[!UICONTROL Add data]**、**[!UICONTROL Data linked to the filtering dimension]**&#x200B;並按一下&#x200B;**[!UICONTROL Next]**。

   ![其他資料對話方塊，其資料連結至選取的篩選維度選項，且「下一步」反白顯示。](assets/uc1_enrich_6.png)

1. 然後選取&#x200B;**[!UICONTROL Data linked to the filtering dimension]**&#x200B;選項、選取&#x200B;**[!UICONTROL Competition results]**&#x200B;資料表並按一下&#x200B;**[!UICONTROL Next]**。

   ![Select欄位，在連結至篩選維度的資料底下，以選取競爭結果連結來新增畫面。](assets/uc1_enrich_7.png)

1. 輸入ID和標籤，並在&#x200B;**[!UICONTROL Data collected]**&#x200B;欄位中選取&#x200B;**[!UICONTROL Limit the line count]**&#x200B;選項。 在&#x200B;**[!UICONTROL Lines to retrieve]**&#x200B;欄位中，選取&#39;1&#39;作為值。 擴充活動會針對每個收件者，從&#x200B;**[!UICONTROL Competition results]**&#x200B;表格新增單一明細行至工作流程的工作表。 按一下 **[!UICONTROL Next]**。

   ![一般引數熒幕，收集到的資料設定為「限制行數」，而要擷取的行設定為1。](assets/uc1_enrich_8.png)

1. 在此範例中，我們要復原收件者的最高分數，但僅針對最後的競爭。 若要這麼做，請將篩選器新增至「**[!UICONTROL Competition name]**」欄位，以排除與先前比賽相關的所有行。 按一下 **[!UICONTROL Next]**。

   ![篩選條件競爭名稱(@game)等於最弱連結的熒幕。](assets/uc1_enrich_9.png)

1. 移至&#x200B;**[!UICONTROL Sort]**&#x200B;畫面並按一下&#x200B;**[!UICONTROL Add]**&#x200B;按鈕，選取&#x200B;**[!UICONTROL Score]**&#x200B;欄位並核取&#x200B;**[!UICONTROL descending]**&#x200B;欄位中的方塊，以遞減順序排序&#x200B;**[!UICONTROL Score]**&#x200B;欄位的專案。 對於每個收件者，擴充活動會新增符合上一個遊戲最高分數的行。 按一下 **[!UICONTROL Next]**。

   ![排序畫面，其中已新增分數欄位，並勾選降序以保留最高分數。](assets/uc1_enrich_10.png)

1. 在&#x200B;**[!UICONTROL Data to add]**&#x200B;視窗中，連按兩下&#x200B;**[!UICONTROL Score]**&#x200B;欄位。 對於每個收件者，擴充活動將僅新增&#x200B;**[!UICONTROL Score]**&#x200B;欄位。 按一下 **[!UICONTROL Finish]**。

   ![新增在[輸出]欄中只有[分數(@score)]欄位且反白顯示[完成]的熒幕的資料。](assets/uc1_enrich_11.png)

以滑鼠右鍵按一下擴充活動的入站轉變，並選取&#x200B;**[!UICONTROL Display the target]**。 工作表包含下列資料：

![檢視母體視窗已開啟，顯示目標，列出主索引鍵和目標維度，沒有分數。](assets/uc1_enrich_13.png)

連結的結構描述是：

![入站母體的「結構描述」索引標籤僅顯示與主索引鍵和目標維度的交集。](assets/uc1_enrich_15.png)

在擴充活動的出站轉變上續約此作業。 我們可以看到連結至收件者分數的資料已新增。 已復原每個收件者的最高分數。

![在擴充後檢視母體視窗，列出具有每位收件者最高分數的分數欄。](assets/uc1_enrich_12.png)

也擴充了相符的結構描述。

![擴充母體的[結構描述]索引標籤顯示競爭結果，並新增[分數]欄位。](assets/uc1_enrich_14.png)

## 步驟3：分割與傳送 {#step-3--split-and-delivery}

若要根據收件者的分數來排序收件者，擴充後會新增&#x200B;**[!UICONTROL Split]**&#x200B;活動。

![將具有三個外站轉變的活動分割到第一個位置、第二個位置傳送活動，然後再試一次。](assets/uc1_enrich_18.png)

1. 第一個（**獲勝者**）子集已定義為包含分數最高的收件者。 若要這麼做，請定義記錄數量的限制、對分數套用降序排序，並將記錄數量限製為1。

   ![分割子整合功者限製為單一記錄，依分數（其他資料/競爭結果）降序排序。](assets/uc1_enrich_16.png)

1. 第二個（**第二位**）子集包含得分第二高的收件者。 設定與第一個子集的設定相同。

   ![分割子集設定為類似獲勝者的第二個位置：依分數降序排序，限製為1。](assets/uc1_enrich_17.png)

1. 第三個（**損失者**）子集包含所有其他收件者。 前往&#x200B;**[!UICONTROL General]**&#x200B;索引標籤並勾選&#x200B;**[!UICONTROL Generate complement]**&#x200B;方塊，以鎖定未達到兩個最高分的所有收件者。

   ![已核取[產生補充]並標示為[損失者]的[一般]索引標籤。](assets/uc1_enrich_19.png)

1. 為每個子集新增&#x200B;**[!UICONTROL Delivery]**&#x200B;型別活動，並為每個子集使用不同的傳遞範本。

   ![從範本第1個位置傳遞(DM41)建立的傳遞活動第1個位置。](assets/uc1_enrich_20.png)
