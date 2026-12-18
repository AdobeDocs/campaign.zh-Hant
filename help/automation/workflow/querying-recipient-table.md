---
product: campaign
title: 查詢收件者表格
description: 瞭解如何查詢收件者表格
feature: Query Editor
role: User, Developer
version: Campaign v8, Campaign Classic v7
exl-id: 7f859ce9-7ab8-46e1-8bd6-43aaffe30da2
TQID: 'https://experienceleague.adobe.com/puAVnnwm21KiCWWCR5ZaexXnqysPINAkWAlcnR-gr1g'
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
source-wordcount: '564'
ht-degree: 2%
---
# 查詢收件者表格 {#querying-recipient-table}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何選擇輸出欄、排序結果、合併篩選條件，以及在一般查詢編輯器中預覽查詢結果，以便您可以復原符合數個條件的收件者。

>[!ENDSHADEBOX]

在此範例中，我們要復原其電子郵件網域為「orange.co.uk」且不在倫敦居住的收件者的名稱和電子郵件。

* 我們應該選取哪個表格？

  收件者資料表(nms:recipient)

* 要選取作為輸出欄的欄位

  電子郵件、姓名、城市和帳號

* 收件者的篩選條件為何？

  城市和電子郵件網域

* 是否已設定排序？

  是，根據&#x200B;**[!UICONTROL Account number]**&#x200B;和&#x200B;**[!UICONTROL Last name]**

若要建立此範例，請套用下列步驟：

1. 按一下&#x200B;**[!UICONTROL Tools > Generic query editor...]**&#x200B;並選擇&#x200B;**收件者** (**nms:recipient**)資料表。 然後按一下 **[!UICONTROL Next]**。
1. 選擇： **[!UICONTROL Last name]**、**[!UICONTROL First name]**、**[!UICONTROL Email]**、**[!UICONTROL City]**&#x200B;和&#x200B;**[!UICONTROL Account number]**。 這些欄位已新增至&#x200B;**[!UICONTROL Output columns]**。 然後按一下 **[!UICONTROL Next]**。

   ![使用輸出資料行中的[電子郵件]、[姓氏]、[名字]、[城市]和[帳戶]欄位，擷取步驟的資料](assets/query_editor_03.png)

1. 排序欄，以使用正確的順序顯示。 在此處，我們要以遞減順序排序帳號，並以字母順序排序名稱。 然後按一下 **[!UICONTROL Next]**。

   ![以遞減順序排序帳號#的排序步驟，以遞增順序排序姓氏](assets/query_editor_04.png)

1. 在&#x200B;**[!UICONTROL Data filtering]**&#x200B;視窗中，調整您的搜尋：選擇&#x200B;**[!UICONTROL Filtering conditions]**&#x200B;並按一下&#x200B;**[!UICONTROL Next]**。
1. **[!UICONTROL Target element]**&#x200B;視窗可讓您輸入篩選設定。

   定義下列篩選條件：電子郵件網域等於「orange.co.uk」的收件者。 若要這麼做，請在&#x200B;**[!UICONTROL Expression]**&#x200B;欄中選擇&#x200B;**電子郵件網域(@email)**，在&#x200B;**[!UICONTROL Operator]**&#x200B;欄中選擇&#x200B;**等於**，並在&#x200B;**[!UICONTROL Value]**&#x200B;欄中輸入&quot;orange.co.uk&quot;。

   ![篩選電子郵件網域(@domain)等於orange.co.uk且查詢摘要為](assets/query_editor_05.png)的目標元素步驟

1. 如有需要，請按一下&#x200B;**[!UICONTROL Distribution of values]**&#x200B;按鈕，以根據潛在客戶的電子郵件網域檢視分送。 資料庫中每個電子郵件網域都有百分比可用。 「orange.co.uk」以外的網域會一直顯示，直到套用篩選器為止。

   查詢摘要會顯示在視窗底部： **電子郵件網域等於&#39;orange.co.uk&#39;**。

1. 按一下&#x200B;**[!UICONTROL Preview]**&#x200B;以瞭解查詢結果：只顯示「orange.co.uk」電子郵件網域。

   ![目標元素預覽索引標籤僅列出具有orange.co.uk電子郵件地址的收件者](assets/query_editor_nveau_17.png)

1. 我們現在將變更查詢，以尋找不在倫敦的聯絡人。

   **[!UICONTROL Expression]**&#x200B;欄中的Select **[!UICONTROL City (location/@city)]**，**[!UICONTROL different from]**&#x200B;作為運運算元，並在&#x200B;**[!UICONTROL Value]**&#x200B;欄中輸入&#x200B;**[!UICONTROL London]**。

   ![條件為City (location/@city)不等於London的目標元素步驟已新增至篩選器](assets/query_editor_08.png)

1. 這會將您帶往&#x200B;**[!UICONTROL Data formatting]**&#x200B;視窗。 檢查欄順序。 將「城市」欄向上移動到「帳號」欄下方。

   取消勾選「名字」欄，將其從清單中移除。

   ![資料格式化步驟，欄順序和名字欄未勾選](assets/query_editor_nveau_15.png)

1. 在&#x200B;**[!UICONTROL Data preview]**&#x200B;視窗中，按一下&#x200B;**[!UICONTROL Start the preview of the data]**。 此函式計算查詢的結果。

   **[!UICONTROL Column results]**&#x200B;索引標籤以欄顯示查詢結果。

   該結果會顯示所有含有「orange.co.uk」電子郵件網域的收件者，他們並非住在倫敦。 「名字」欄未顯示，因為在上一個階段中它未被核取。 帳號會依遞減順序排序。

   ![資料預覽，其中的[欄結果]索引標籤顯示查詢結果的帳號、城市、電子郵件和姓氏](assets/query_editor_nveau_12.png)

   **[!UICONTROL XML result]**&#x200B;索引標籤以XML格式顯示結果。

   ![使用XML結果索引標籤將查詢結果顯示為收件者XML元素的資料預覽](assets/query_editor_nveau_13.png)

   **[!UICONTROL Generated SQL queries]**&#x200B;索引標籤以SQL格式顯示查詢結果。

   ![資料預覽，其中產生的SQL查詢索引標籤顯示查詢的SELECT陳述式](assets/query_editor_nveau_14.png)
