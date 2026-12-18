---
product: campaign
title: 使用多對多關係進行查詢
description: 瞭解如何使用多對多關係執行查詢
feature: Query Editor
role: User, Developer
version: Campaign v8, Campaign Classic v7
exl-id: c320054d-7f67-4b12-aaa7-785945bf0c18
TQID: 'https://experienceleague.adobe.com/BnWR5Pz41h-CeMuyGKXKBmhRHGcuSShWerJpOWAN7W0'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: f5293531-9312-4099-bfa3-9e67df6a8750
    internal-label: Query Editor
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '583'
ht-degree: 0%
---
# 使用多對多關係進行查詢 {#querying-using-a-many-to-many-relationship}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何以doe not exist作為運運算元篩選集合元素、將名稱切換為大寫並新增計算欄位，以便擷取已定義期間沒有追蹤記錄的設定檔。

>[!ENDSHADEBOX]

在此範例中，我們要復原過去7天期間未聯絡的收件者。 此查詢與所有傳送有關。

此範例也說明如何設定與選取收集要素（或橘色節點）相關的篩選。 集合元素可在&#x200B;**[!UICONTROL Field to select]**&#x200B;視窗中使用。

* 需要選取哪個表格？

  收件者資料表(**nms:recipient**)

* 要為輸出欄選取的欄位

  主索引鍵、姓氏、名字和電子郵件

* 根據篩選的資訊標準

  根據今天之前7天回訪的收件者傳遞記錄

應用以下步驟：

1. 開啟一般查詢編輯器並選取收件者資料表&#x200B;**[!UICONTROL (nms:recipient)]**。
1. 在&#x200B;**[!UICONTROL Data to extract]**&#x200B;視窗中，選取&#x200B;**[!UICONTROL Primary key]**、**[!UICONTROL First name]**、**[!UICONTROL Last name]**&#x200B;和&#x200B;**[!UICONTROL Email]**。

   ![要擷取視窗的資料，其中主索引鍵、名字、姓氏和電子郵件列示為輸出資料行](assets/query_editor_nveau_33.png)

1. 在排序視窗中，依字母順序排序名稱。

   ![排序視窗，且[姓氏]資料行的[排序]選項設定為[是]](assets/query_editor_nveau_34.png)

1. 在&#x200B;**[!UICONTROL Data filtering]**&#x200B;視窗中，選取&#x200B;**[!UICONTROL Filtering conditions]**。
1. 在&#x200B;**[!UICONTROL Target element]**&#x200B;視窗中，擷取過去7天沒有追蹤記錄之設定檔的篩選條件包含兩個步驟。 您需要選取的元素為多對多連結。

   * 首先，請為前&#x200B;**[!UICONTROL Value]**&#x200B;欄選取&#x200B;**[!UICONTROL Recipient delivery logs (broadlog)]**&#x200B;集合專案（橘色節點）。

     ![要選取包含已選取收件者傳遞記錄(broadLog)集合專案的視窗的欄位](assets/query_editor_nveau_67.png)

     選擇&#x200B;**[!UICONTROL do not exist as]**&#x200B;運運算元。 不需要在此行中選取第二個值。

   * 第二個篩選條件的內容取決於第一個篩選條件。 在這裡，**[!UICONTROL Event date]**&#x200B;欄位直接在&#x200B;**[!UICONTROL Recipient delivery logs]**&#x200B;資料表中提供，因為有此資料表的連結。

     ![欄位以選取列出收件者傳遞記錄欄位的視窗，事件日期(@eventDate)已反白顯示](assets/query_editor_nveau_36.png)

     Select **[!UICONTROL Event date]**&#x200B;與&#x200B;**[!UICONTROL greater than or equal to]**&#x200B;運運算元。 Select **[!UICONTROL DaysAgo (7)]**&#x200B;值。 若要這麼做，請按一下&#x200B;**[!UICONTROL Value]**&#x200B;欄位中的&#x200B;**[!UICONTROL Edit expression]**。 在&#x200B;**[!UICONTROL Formula type]**&#x200B;視窗中，選取&#x200B;**[!UICONTROL Process on dates]**&#x200B;和&#x200B;**[!UICONTROL Current date minus n days]**，並指定&quot;7&quot;作為值。

     ![公式型別視窗的[處理日期]與[目前日期]減去n天設為7](assets/query_editor_nveau_37.png)

     已設定篩選條件。

     使用篩選器的![目標元素視窗：傳遞記錄不存在，例如事件日期在](assets/query_editor_nveau_38.png)之前7天或之後

1. 在&#x200B;**[!UICONTROL Data formatting]**&#x200B;視窗中，將姓氏切換為大寫。 按一下&#x200B;**[!UICONTROL Transformation]**&#x200B;欄中的&#x200B;**[!UICONTROL Last name]**&#x200B;行，然後在下拉式功能表中選取&#x200B;**[!UICONTROL Switch to upper case]**。

   ![資料格式視窗中包含[姓氏的轉換]清單，[切換至大寫]選項強調顯示](assets/query_editor_nveau_39.png)

1. 使用&#x200B;**[!UICONTROL Add a calculated field]**&#x200B;函式將資料行插入資料預覽視窗中。

   在此範例中，新增計算欄位，並將收件者的名字和姓氏加入單一欄中。 按一下&#x200B;**[!UICONTROL Add a calculated field]**&#x200B;函式。 在&#x200B;**[!UICONTROL Export calculated field definition]**&#x200B;視窗中，輸入標籤和內部名稱，然後選擇&#x200B;**[!UICONTROL JavaScript Expression]**&#x200B;型別。 然後輸入下列運算式：

   ```
   var rep = source._firstName+" - "+source._lastName
   return rep
   ```

   [名字 — 姓氏]欄的![JavaScript運算式編輯器，使用串連兩個欄位的指令碼](assets/query_editor_nveau_40.png)

   按一下 **[!UICONTROL OK]**。 已設定&#x200B;**[!UICONTROL Data formatting]**&#x200B;視窗。

   如需新增計算欄位的詳細資訊，請參閱本區段。

1. 結果會顯示在&#x200B;**[!UICONTROL Data preview]**&#x200B;視窗中。 過去7天未聯絡的收件者會依字母順序顯示。 名稱會以大寫顯示，而且已建立具有名字和姓氏的欄。

   ![資料預覽視窗列出具有新增的名字 — 姓氏資料行的收件者](assets/query_editor_nveau_41.png)
