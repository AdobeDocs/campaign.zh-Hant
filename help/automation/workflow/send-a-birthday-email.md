---
product: campaign
title: 傳送生日電子郵件
description: 瞭解如何使用工作流程傳送生日電子郵件
feature: Workflows
version: Campaign v8, Campaign Classic v7
exl-id: c3a80871-e045-454c-b1ca-8f484d2e14e1
TQID: 'https://experienceleague.adobe.com/K6fvJssifUJoE7PYvXlHwmGU6oNQztCvCqAKUYNdomE'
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
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1074'
ht-degree: 1%
---
# 傳送生日電子郵件{#sending-a-birthday-email}

>[!BEGINSHADEBOX]

**在此頁面：**&#x200B;瞭解如何識別目前日期為生日的收件者，包括2月29日出生的收件者，並建立循環傳遞，以便在收件者的生日當天傳送電子郵件給他們。

>[!ENDSHADEBOX]

此使用案例說明如何計畫於收件者生日當天傳送定期電子郵件給收件者清單。

為了設定此使用案例，我們已建立下列目標定位工作流程：

![生日工作流程：排程器，查詢，3月1日測試，使用閏年查詢建立分支，聯合，然後傳遞。](assets/birthday-workflow_usecase_1.png)

此（每日執行）工作流程會選取目前日期生日的所有收件者。

若要這麼做，請建立行銷活動並新增[行銷活動工作流程](campaign-workflows.md)。

然後遵循以下詳述的步驟操作。

## 識別其生日為的收件者 {#identifying-recipients-whose-birthday-it-is}

設定&#x200B;**[!UICONTROL Scheduler]**&#x200B;活動以便工作流程每天開始之後，識別出生日期等於目前日期的所有收件者。

若要這麼做，請套用下列步驟：

1. 將&#x200B;**[!UICONTROL Query]**&#x200B;活動拖放到工作流程中，然後按兩下。
1. 按一下&#x200B;**編輯查詢**&#x200B;連結並選取&#x200B;**[!UICONTROL Filtering conditions]**。

   ![已選取收件者，且篩選條件反白顯示的目標和篩選維度視窗。](assets/s_ncs_user_create_exp_exple00.png)

1. 按一下&#x200B;**[!UICONTROL Expression]**&#x200B;欄的第一個儲存格，然後按一下&#x200B;**[!UICONTROL Edit expression]**&#x200B;以開啟運算式編輯器。

   ![篩選條件編輯器，包含空白的運算式儲存格，且顯示[編輯運算式]按鈕。](assets/s_ncs_user_create_exp_exple.png)

1. 按一下&#x200B;**[!UICONTROL Advanced selection]**&#x200B;以選取篩選模式。

   ![要選取的視窗中列出收件者欄位的欄位，並反白顯示[進階選取]按鈕。](assets/s_ncs_user_create_exp_exple_a.png)

1. Select **[!UICONTROL Edit the formula using an expression]**&#x200B;並按一下&#x200B;**[!UICONTROL Next]**&#x200B;以顯示運算式編輯器。
1. 在函式清單中，按兩下&#x200B;**[!UICONTROL Day]**，可透過&#x200B;**[!UICONTROL Date]**&#x200B;節點存取。 此函式傳回的數字，代表以引數形式傳遞之日期對應的日期。

   ![編輯運算式視窗，其中Day()位於編輯區域，而Day函式則位於函式清單中。](assets/s_ncs_user_create_exp_exple01.png)

1. 在可用欄位清單中，按兩下&#x200B;**[!UICONTROL Birth date]**。 然後，編輯器的上半區段會顯示下列公式：

   ```
   Day(@birthDate)
   ```

   按一下 **[!UICONTROL Finish]** 確認。

1. 在查詢編輯器中，在&#x200B;**[!UICONTROL Operator]**&#x200B;欄的第一個儲存格中，選取&#x200B;**[!UICONTROL equal to]**。

   ![以出生日期作為運算式來篩選條件，且運運算元下拉式清單會開啟等於選取的專案。](assets/s_ncs_user_create_exp_exple02.png)

1. 接著，按一下第二欄(**[!UICONTROL Value]**)的第一個儲存格，然後按一下&#x200B;**[!UICONTROL Edit expression]**&#x200B;以開啟運算式編輯器。
1. 在函式清單中，按兩下&#x200B;**[!UICONTROL Day]**，可透過&#x200B;**[!UICONTROL Date]**&#x200B;節點存取。
1. 連按兩下&#x200B;**[!UICONTROL GetDate]**&#x200B;函式以擷取目前的日期。

   ![編輯運算式視窗，其中顯示Day(GetDate())，並在函式清單中反白顯示Day和GetDate函式。](assets/s_ncs_user_create_exp_exple04.png)

   編輯器的上方區段會顯示下列公式：

   ```
   Day(GetDate())
   ```

   按一下 **[!UICONTROL Finish]** 確認。

1. 重複此程式以擷取與目前月份對應的出生月份。 若要這麼做，請按一下&#x200B;**[!UICONTROL Add]**&#x200B;按鈕，然後重複步驟3到10，將&#x200B;**[!UICONTROL Day]**&#x200B;取代為&#x200B;**[!UICONTROL Month]**。

   完整的查詢如下：

   ![完整查詢：出生日期等於目前日期之日，而出生日期之月等於目前日期之月。](assets/s_ncs_user_create_exp_exple03.png)

將&#x200B;**[!UICONTROL Query]**&#x200B;活動的結果連結至&#x200B;**[!UICONTROL Email delivery]**&#x200B;活動，以傳送電子郵件至您所有收件者生日清單。

## 包含2月29日出生的收件者（選擇性） {#including-recipients-born-on-february-29th--optional-}

如果您想要包含所有在2月29日出生的收件者，此使用案例會說明如何計畫傳送循環電子郵件給生日收件者清單（無論是否為閏年）。

此使用案例的主要實施步驟為：

* 選取收件者
* 選取是否為閏年
* 選取2月29日出生的任何收件者

為了設定此使用案例，我們已建立下列目標定位工作流程：



如果目前年度&#x200B;**不是閏年**，而工作流程在3月1日執行，我們需要選取昨天（2月29日）生日的所有收件者，並將他們新增至收件者清單。 在任何其他情況下，都不需要執行其他動作。

### 步驟1：Select收件者 {#step-1--selecting-the-recipients}

設定&#x200B;**[!UICONTROL Scheduler]**&#x200B;活動以便工作流程每天開始之後，識別其週年是當天的所有收件者。

>[!NOTE]
>
>如果目前年份是閏年，則所有在2月29日出生的收件者都會自動納入。

![名為「月+日」的查詢活動篩選器等於目前日期，比對出生「月」與「日」的日期。](assets/birthday-workflow_usecase_2.png)

選取生日符合目前日期的收件者，會顯示在[識別生日為](#identifying-recipients-whose-birthday-it-is)的收件者區段。

### 步驟2：Select是否為閏年 {#step-2--select-whether-or-not-it-is-a-leap-year}

**[!UICONTROL Test]**&#x200B;活動可讓您檢查是否為閏年，以及目前的日期是否為3月1日。

如果測試通過驗證（該年不是閏年 — 沒有2月29日 — 而目前日期確實是3月1日），則會啟用&#x200B;**[!UICONTROL True]**&#x200B;轉換，並將在2月29日出生的收件者新增至3月1日傳遞。 否則，會啟用&#x200B;**[!UICONTROL False]**&#x200B;轉變，而且只有生於目前日期的收件者才會收到傳遞。

將下列程式碼複製並貼到&#x200B;**[!UICONTROL Advanced]**&#x200B;索引標籤的&#x200B;**[!UICONTROL Initialization script]**&#x200B;區段中。

```
function isLeapYear(iYear)
{
    if(iYear/4 == Math.floor(iYear/4))
    {
        if(iYear/100 != Math.floor(iYear/100))
        {
            // Divisible by 4 only -> Leap Year
            return 1;
        }
        else
        {
            if(iYear/400 == Math.floor(iYear/400))
            {
                // Divisible by 4, 100 and 400 -> Leap year
                return 1;
            }
        }
    }
    // all others: no leap year
    return 0;
}

// Return today's date and time
var currentTime = new Date()
// returns the month (from 0 to 11)
var month = currentTime.getMonth() + 1
// returns the day of the month (from 1 to 31)
var day = currentTime.getDate()
// returns the year (four digits)
var year = currentTime.getFullYear()

// is current year a leap year?
vars.currentIsALeapYear = isLeapYear(year);

// is current date the first of march?
if(month == 3 && day == 1) {
  // today is 1st of march
vars.firstOfMarch = 1;
}
```

![使用定義isLeapYear函式的初始化指令碼之測試活動的進階標籤。](assets/birthday-workflow_usecase_3.png)

在&#x200B;**[!UICONTROL Conditional forks]**&#x200B;區段中新增下列條件：

```
vars.currentIsALeapYear == 0 && vars.firstOfMarch == 1
```

![測試索引標籤3月1日且不是閏年，條件為True vars.currentIsALeapYear == 0 &amp;&amp; vars.firstOfMarch == 1.](assets/birthday-workflow_usecase_4.png)

### 步驟3：Select 2月29日出生的任何收件者 {#step-3--select-any-recipients-born-on-february-29th}

建立&#x200B;**[!UICONTROL Fork]**&#x200B;活動，並將其中一個出站轉變連結至&#x200B;**[!UICONTROL Query]**&#x200B;活動。

在此查詢中，選取出生日期為2月29日的所有收件者。

![查詢選取在2月29日出生的收件者：出生日期等於2月而出生日期等於29日。](assets/birthday-workflow_usecase_5.png)

將結果與&#x200B;**[!UICONTROL Union]**&#x200B;活動結合。

將兩個&#x200B;**[!UICONTROL Test]**&#x200B;活動分支的結果連結至&#x200B;**[!UICONTROL Email delivery]**&#x200B;活動，以傳送電子郵件至您所有生日收件者的清單，甚至傳送至在非閏年2月29日出生的收件者。

## 建立循環傳遞 {#creating-a-recurring-delivery-in-a-targeting-workflow}

根據您要傳送的生日電子郵件範本，新增&#x200B;**週期性傳遞**&#x200B;活動。

>[!CAUTION]
>
>若要執行工作流程，必須啟動與行銷活動套件相關的技術工作流程。 如需詳細資訊，請參閱[技術工作流程清單](technical-workflows.md)區段。
>
>如果已為行銷活動啟用核准步驟，則只有在確認這些步驟後，才會傳送傳送。 如需詳細資訊，請參閱區段。

![生日工作流程：排程器，查詢，3月1日測試，使用閏年查詢建立分支，聯合，然後傳遞。](assets/birthday-workflow_usecase_1.png)
