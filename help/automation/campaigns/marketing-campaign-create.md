---
product: campaign
title: 建立行銷活動
description: 瞭解如何建立和執行行銷活動
feature: Campaigns, Cross Channel Orchestration, Programs
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 90dd2dad-1380-490e-b958-4a28a7d930ed
TQID: 'https://experienceleague.adobe.com/MWKNwVM6bS0V5jpaXEXZMuhgEHOWwBelpRBKyAnkY1I'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: 237333ba-90fa-554c-bc8d-2047e6173477
    internal-label: Cross Channel Orchestration
  - id: 6641bfdc-d19c-56e4-9045-0f6d06e8a43b
    internal-label: Programs
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1558'
ht-degree: 3%
---
# 建立方案和行銷活動{#create-programs-and-campaigns}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何建立計畫和方案階層、建立行銷活動，以及使用行銷活動儀表板，以便您可以管理和協調行銷動作。

>[!ENDSHADEBOX]

行銷活動協調元件可在&#x200B;**[!UICONTROL Campaigns]**&#x200B;標籤中找到：您可在此處檢視行銷方案與行銷活動及其相關元素的概觀。

行銷方案由行銷活動組成，行銷活動由傳遞、資源等組成。有關傳遞、預算、稽核者和連結檔案的所有資訊都會分組在行銷活動中。

![包含「行銷活動」清單、「建立」按鈕和「行銷活動行事曆」功能表的行銷活動首頁](assets/campaigns-create-from-home.png)

有關方案和行銷活動的影片![播放圖示](assets/do-not-localize/how-to-video.png) [在影片中探索方案和行銷活動](#video)

## 使用方案和計畫{#work-with-plan-and-program}

### 建立計畫和方案階層 {#create-plan-and-program}

每個行銷活動都屬於某項方案，而該方案隸屬於某項計劃。 所有計畫、方案和行銷活動都可以透過&#x200B;**行銷活動**&#x200B;索引標籤中的&#x200B;**[!UICONTROL Campaign calendar]**&#x200B;功能表取得。

開始建立行銷活動和傳遞之前，請為行銷計畫和方案設定資料夾階層。

1. 按一下首頁上的&#x200B;**總管**&#x200B;圖示。
1. 在您要建立計畫的資料夾上按一下滑鼠右鍵。
1. Select **新增資料夾>行銷活動管理>計畫**。

   ![在總管中新增資料夾功能表，並選取「行銷活動管理>計畫」](assets/create-new-plan-folder.png)

1. 重新命名計畫。
1. 在新建立的計畫上按一下滑鼠右鍵，然後選取&#x200B;**屬性……**。
1. 在&#x200B;**一般**&#x200B;索引標籤中，修改&#x200B;**內部名稱**&#x200B;以避免在套件匯出期間重複。

   ![資料夾內容對話方塊，[一般]索引標籤，包含[標籤]和[內部名稱]欄位，以及[儲存]按鈕](assets/plan-properties.png)

1. 按一下「**儲存**」。
1. 在新建立的計畫上按一下滑鼠右鍵，然後選取&#x200B;**建立新的「方案」資料夾**。

   ![在計畫資料夾上按一下右鍵功能表，並選取建立新的&#39;Program&#39;資料夾](assets/program-folder.png)

1. 重複上述步驟，重新命名新的程式資料夾及其內部名稱。


### 設定程式 {#edit-a-program}

編輯程式時，請使用下述標籤來瀏覽及設定程式。

* **排程**&#x200B;索引標籤會依據您在行事曆標題中按的索引標籤，顯示某個月、周或日的方案行事曆。 您可以從此頁面建立行銷活動、方案或任務。 [了解更多](#campaign-calendar)

* **編輯**&#x200B;索引標籤可讓您個人化方案：名稱、開始和結束日期、預算、連結檔案等。

  ![含有標籤、內部名稱、排程日期、相關預算與目標的[方案編輯]索引標籤](assets/new-program-edit-tab.png)

## 使用行銷活動{#work-with-campaigns}

### 建立行銷活動 {#create-a-campaign}

您可以透過行銷活動清單建立行銷活動。 若要顯示此檢視，請選取&#x200B;**[!UICONTROL Campaigns]**&#x200B;儀表板中的&#x200B;**[!UICONTROL Campaigns]**&#x200B;功能表，然後按一下&#x200B;**[!UICONTROL Create]**。

**[!UICONTROL Program]**&#x200B;欄位可讓您選取要附加行銷活動的方案。 此資訊是強制性的。

![新的行銷活動對話方塊，包含[範本]、[標籤]和[方案]欄位，以及[確定]按鈕](assets/new-campaign-settings.png)

行銷活動也可以透過行銷活動或方案行事曆來建立。 [了解更多](#campaign-calendar)

在行銷活動建立視窗中，選取行銷活動範本並新增行銷活動的名稱和說明。 您也可以指定行銷活動的開始和結束日期。

按一下&#x200B;**[!UICONTROL OK]**&#x200B;以建立行銷活動。 它會新增至方案排程和行銷活動清單。

然後，您可以編輯剛建立的行銷活動並定義其引數。 若要開啟並設定此行銷活動，您可以：

1. 瀏覽行銷活動行事曆並選取您要顯示的行銷活動，然後按一下&#x200B;**[!UICONTROL Open]**&#x200B;連結。
1. 瀏覽方案的&#x200B;**[!UICONTROL Schedule]**&#x200B;標籤，選取行銷活動並開啟。
1. 瀏覽行銷活動清單，然後按一下要編輯的行銷活動名稱。

所有這些動作都會將您帶往行銷活動控制面板。

![行銷活動儀表板，在傳遞提供核准內容及核准目標定位上有核准功能表](assets/campaigns-dashboard-approve.png)

存取下列章節，瞭解如何設定行銷活動：

* [新增傳遞](marketing-campaign-deliveries.md)
* [管理資產和檔案](marketing-campaign-assets.md)
* [建立目標對象](marketing-campaign-target.md)
* [設定核准流程](marketing-campaign-approval.md)
* [管理庫存和預算](providers-stocks-and-budgets.md)


### 編輯行銷活動設定 {#campaign-settings}

行銷活動是透過行銷活動範本建立。 您可以設定已選取某些選項且已儲存其他設定的可重複使用範本。

對於每個行銷活動，都提供下列功能：

* 參考檔案和資源：您可以將檔案與行銷活動建立關聯（簡介、報告、影像等）。 支援所有檔案格式。 [了解更多資訊](marketing-campaign-deliveries.md)。
* 定義成本：對於每個行銷活動，Adobe Campaign可讓您定義建立行銷活動時所使用的成本輸入與成本計算結構。 例如：列印費用、使用外部代理、房間租賃等。[瞭解更多](providers-stocks-and-budgets.md#define-cost-categories)。
* 定義目標：您可以定義行銷活動的可量化目標，例如訂閱者人數、業務量等。此資訊稍後會用於行銷活動報表。
* 管理種子地址和控制組。 [了解更多資訊](marketing-campaign-deliveries.md)。
* 管理核准：您可以選取要核准的處理方式，並視需要選取複查操作員或操作員群組。 [了解更多資訊](marketing-campaign-approval.md#review-and-approve-deliveries)。

>[!NOTE]
>
>若要存取及更新行銷活動設定，請瀏覽至&#x200B;**[!UICONTROL Edit]**&#x200B;索引標籤中的&#x200B;**[!UICONTROL Advanced campaign parameters...]**&#x200B;連結。

### 監視行銷活動 {#monitor-a-campaign}

針對每個行銷活動，工作、資源和傳遞都會集中在控制面板中。 此介面可讓您管理和協調行銷動作。

透過Adobe Campaign，您可以設定合作流程，以建立和核准行銷活動的各個步驟：核准預算、目標、內容等。此協調流程在[設定及管理核准程式](marketing-campaign-approval.md)中有詳細說明。

![具有[核准]功能表、內容及目標定位狀態的行銷活動控制面板的傳遞面板](assets/campaigns-dashboard-approval-tab.png)

>[!NOTE]
>
>行銷活動中可用的元件取決於其範本。 行銷活動範本設定顯示在[建立和設定行銷活動範本](marketing-campaign-templates.md#campaign-templates)中。

取得行銷活動後，請使用&#x200B;**[!UICONTROL Reports]**&#x200B;連結來存取行銷活動報告。

![行銷活動儀表板報告索引標籤列出行銷活動報告，例如行銷活動費用和傳遞摘要](assets/campaigns-reports-dashboard.png)

## 行銷活動行事曆 {#campaign-calendar}

行銷活動行事曆顯示所有方案、計畫、行銷活動和傳遞。

若要編輯計畫、方案、行銷活動或傳遞，請在行事曆中瀏覽至其名稱，然後使用&#x200B;**[!UICONTROL Open]**&#x200B;連結。 然後它會顯示在新的標籤中，如下所示：

![具有快顯視窗的行銷活動行事曆顯示開啟連結、排程和狀態](assets/campaign-calendar.png)

您可以篩選行銷活動行事曆中顯示的資訊。 若要這麼做，請按一下&#x200B;**[!UICONTROL Filter]**&#x200B;連結並選取篩選條件。

![行銷活動行事曆篩選連結展開行銷活動、傳遞、任務和方案的篩選選項](assets/campaign_planning_filter.png)

>[!NOTE]
>
>依日期篩選時，會顯示開始日期晚於指定日期及/或結束日期早於指定日期的所有行銷活動。 日期是使用每個欄位右側的行事曆來選取。

您也可以使用&#x200B;**[!UICONTROL Search]**&#x200B;欄位來篩選顯示的專案。

連結至每個專案的圖示可讓您檢視其狀態：已完成、進行中、正在編輯等。

若要篩選要顯示的行銷活動，請按一下&#x200B;**[!UICONTROL Filter]**&#x200B;連結，並選取要顯示的行銷活動狀態。

![具有「工作」下拉式清單狀態（例如「正在編輯」、「已開始」和「已完成」）的行銷活動行事曆篩選器](assets/calendar-filter-options.png)

瀏覽行事曆時，您也可以建立方案或行銷活動。

![方案排程索引標籤，其中的[新增]功能表提供新增方案和新增行銷活動](assets/campaign-create-from-calendar.png)

當您透過方案的&#x200B;**[!UICONTROL Schedule]**&#x200B;索引標籤建立行銷活動時，該行銷活動會自動連結到相關方案。 在這種情況下，**[!UICONTROL Program]**&#x200B;欄位是隱藏的。


## 使用網頁介面 {#use-the-web-interface-}

您可以透過網際網路瀏覽器存取Adobe Campaign使用者端主控台畫面，以檢視所有行銷活動和傳送，以及資料庫中設定檔的報告和資訊。 此存取權不會啟用記錄建立。 根據操作員的許可權，您可以檢視和/或操作資料庫中的資料。 例如，您可以核准行銷活動內容和目標定位、重新啟動或停止傳送等。

1. 如常透過https://`<your instance>:<port>/view/home`登入。
1. 使用功能表存取概述。

   ![網頁介面中的行銷活動清單，包含行銷活動狀態和[動作]功能表](assets/web-access-campaigns.png)

除了導覽和檢視行銷活動之外，您還可以執行下列型別的工作：

* 監視執行個體上的活動
* 參與驗證程式，例如，核准或拒絕傳遞內容
* 執行其他快速動作，例如暫停工作流程
* 存取所有報告功能
* 參與論壇討論

此表格總結列出您可從瀏覽器對行銷活動採取的動作：

| 頁面  | 動作 |
| --- | --- |
| 行銷活動、傳遞、優惠方案等清單。 | 刪除清單專案 |
| Campaign | 取消行銷活動 |
| 傳遞 | 核准傳遞內容及目標<br/>提交傳遞內容<br/>確認傳遞<br/>暫停並停止傳遞 |
| 網頁應用程式 | 建立Web應用程式<br/>編輯應用程式內容和屬性<br/>將應用程式內容儲存為範本<br/>發佈應用程式 |
| 產品建議 | 核准優惠方案內容和資格<br/>停用線上優惠方案 |
| 任務 | 完成工作<br/>取消工作 |
| 行銷資源 | 核准資源<br/>鎖定並解除鎖定資源 |
| 行銷活動套件 | 送出封裝以供核准<br/>核准或拒絕封裝<br/>取消封裝 |
| 行銷活動訂單 | 建立訂單<br/>接受或拒絕訂單 |
| 庫存 | 刪除庫存行 |
| 優惠方案模擬 | 開始和停止模擬 |
| 目標定位工作流程 | 開始、暫停和停止工作流程 |
| 報告 | 將目前的資料儲存在報告歷史記錄中 |
| 論壇 | 新增討論<br/>回覆討論中的訊息<br/>關注討論並取消訂閱 |

### 管理核准

目標或傳遞內容的核准可透過Web存取執行。

在網頁介面中傳遞對話方塊上的![動作，包含[接受]和[拒絕]選項以及[註解]欄位](assets/web-access-approval.png)

您也可以使用通知訊息中包含的連結。 如需詳細資訊，請參閱[檢閱並核准傳遞](marketing-campaign-approval.md#review-and-approve-deliveries)。


## 教學課程影片 {#video}

本影片說明如何建立行銷計畫、方案和行銷活動。

>[!VIDEO](https://video.tv.adobe.com/v/3426483?captions=chi_hant&quality=12)
