---
title: 合作使用Campaign與Adobe Analytics
description: 瞭解如何整合Campaign與Analytics
feature: Analytics Integration, Reporting
role: Admin, User
level: Beginner
exl-id: 11370fb6-e192-4626-944e-b80a7496e50d
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/AdMAot4jNWYNIbQVxEYvvodsffQ-kc405Dk8D5FwHFk'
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
  - id: c309ee4e-82e4-4f7e-b608-ef345678c34e
    internal-label: Dynamic reporting
subfeature_v2:
  - id: cbcf4d90-26be-46e2-b16a-aebc529dc41e
    internal-label: Analytics integration
  - id: b3a4149f-2b3a-44d1-894e-e3ac4c77fb47
    internal-label: Reporting interface
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1873'
ht-degree: 43%
---
# 合作使用Campaign與Adobe Analytics {#ac-aa}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何在Adobe Analytics中建立報告套裝、轉換變數、成功事件和分類集，然後設定您的行銷活動外部帳戶，以便您將電子郵件行銷活動指標和屬性傳送至Adobe Analytics。

>[!ENDSHADEBOX]

您可以設定Adobe Analytics以整合Campaign和Analytics。

此整合可讓Adobe Campaign和Adobe Analytics透過&#x200B;**Web Analytics聯結器**&#x200B;附加元件互動。 此整合會將Adobe Campaign所傳送電子郵件行銷活動的指標和屬性傳送至Adobe Analytics。

>[!NOTE]
>
>作為Managed Cloud Services使用者，[請連絡Adobe](../start/campaign-faq-comprehensive.md#support)以連結Campaign與[!DNL Adobe CX Enterprise]服務和解決方案。 必須透過專用套件將Web Analytics聯結器附加元件安裝在您的環境中。

Adobe Campaign 使用 Adobe Analytics 連接器可測量網際網路客群 (Web Analytics)。 網站分析工具可讓Adobe Campaign將指標和行銷活動屬性轉送至Analytics。

每個工具的動作周長如下：

* **Adobe Analytics**&#x200B;標籤使用Adobe Campaign啟動的電子郵件行銷活動

* **Adobe Campaign**&#x200B;將指標和行銷活動屬性傳送至聯結器，聯結器再將它們轉送至網頁分析工具


>[!CAUTION]
>
>Adobe Analytics 連接器與異動訊息 (訊息中心) 不相容。

若要設定Campaign-Analytics連線，您必須執行下列操作：

1. [在 Adobe Analytics 中建立報告套裝](#report-suite-analytics)
1. [設定轉換變數和成功事件](#configure-conversion-success)
1. [建立「分類設定」](#create-classification-set)
1. [在Adobe Campaign中設定外部帳戶](#external-account-ac)

## 建立您的Analytics報表套裝 {#report-suite-analytics}

若要在[!DNL Adobe Analytics]中建立您的&#x200B;**[!UICONTROL Report suite]**，請遵循下列步驟：

1. 從 [!DNL Adobe Analytics] 中，選擇&#x200B;**[!UICONTROL Admin tab]**，然後按一下&#x200B;**[!UICONTROL All admin]**。

   ![Adobe Analytics管理員功能表所有管理員皆強調顯示](assets/analytics_connnector_1.png)

1. 按一下 **[!UICONTROL Report suites]**。

   在Adobe Analytics中反白顯示報表套裝連結的![管理頁面](assets/analytics_connnector_2.png)

1. 從&#x200B;**[!UICONTROL Report suite manager]**&#x200B;頁面，按一下&#x200B;**[!UICONTROL Create new]**，然後按一下&#x200B;**[!UICONTROL Report suite]**。

   如需建立&#x200B;**[!UICONTROL Report suite]**&#x200B;的詳細程式，請參閱[Adobe Analytics檔案](https://experienceleague.adobe.com/zh-hant/docs/analytics/admin/admin-tools/manage-report-suites/c-new-report-suite/t-create-a-report-suite#prerequisites){target="_blank"}。

   ![開啟了「建立新報表套裝管理器」功能表並附有「報表套裝」選項](assets/analytics_connnector_3.png)

1. 選取範本。

1. 使用下列資訊設定您的新報告套裝：

   * **[!UICONTROL Report Suite ID]**
   * **[!UICONTROL Site Title]**
   * **[!UICONTROL Time Zone]**
   * **[!UICONTROL Go Live Date]**
   * **[!UICONTROL Estimated Page Views Per Day]**

   ![使用ID、網站標題、時區、上線日期和頁面檢視設定您的新報表套裝表單](assets/analytics_connnector_4.png)

1. 設定後，按一下&#x200B;**[!UICONTROL Create report suite]**。

## 設定轉換變數和成功事件 {#configure-conversion-success}

建立&#x200B;**[!UICONTROL Report suite]**&#x200B;後，您需要依照以下方式設定&#x200B;**[!UICONTROL Conversion variables]**&#x200B;和&#x200B;**[!UICONTROL Success events]**:

1. 選取您先前設定的&#x200B;**[!UICONTROL Report suite]**。

1. 從&#x200B;**[!UICONTROL Edit settings]**&#x200B;按鈕中選取&#x200B;**[!UICONTROL Conversion]** >  **[!UICONTROL Conversion variables]**。

   ![編輯設定功能表，其中的「轉換>轉換變數」反白顯示](assets/analytics_connnector_5.png)

1. 按一下&#x200B;**[!UICONTROL Add new]**&#x200B;以建立測量電子郵件行銷活動影響所需的識別碼，即內部行銷活動名稱 (cid) 和 iNmsBroadlog (bid) 表格 ID。

   若要瞭解如何編輯&#x200B;**[!UICONTROL Conversion variables]**，請參閱此[Adobe Analytics檔案](https://experienceleague.adobe.com/docs/analytics/admin/admin-tools/conversion-variables/t-conversion-variables-admin.html?lang=zh-Hant#admin-tools){target="_blank"}。

   ![包含名為Campaign ID的eVar 5和名為Broadlog ID的eVar 6的轉換變數清單](assets/analytics_connnector_6.png)

1. 完成時，按一下&#x200B;**[!UICONTROL Save]**。

1. 然後，要建立&#x200B;**[!UICONTROL Success events]**，請從&#x200B;**[!UICONTROL Edit settings]**&#x200B;按鈕中選擇&#x200B;**[!UICONTROL Conversion]** > **[!UICONTROL Success events]**。

   ![編輯設定功能表，其中反白顯示轉換>成功事件](assets/analytics_connnector_7.png)

1. 按一下&#x200B;**[!UICONTROL Add new]**&#x200B;以設定以下&#x200B;**[!UICONTROL Success events]**：

   * **[!UICONTROL Clicked]**
   * **[!UICONTROL Opened]**
   * **[!UICONTROL Person clicks]**
   * **[!UICONTROL Processed]**
   * **[!UICONTROL Scheduled]**
   * **[!UICONTROL Sent]**
   * **[!UICONTROL Total bounces]**
   * **[!UICONTROL Unique Clicks]**
   * **[!UICONTROL Unique Opens]**
   * **[!UICONTROL Unsubscribed]**

   若要瞭解如何設定&#x200B;**[!UICONTROL Success events]**，請參閱此[Adobe Analytics檔案](https://experienceleague.adobe.com/docs/analytics/admin/admin-tools/manage-report-suites/edit-report-suite/conversion-variables/success-event.html?lang=zh-Hant)

   ![自訂成功事件清單，已啟用事件7至16：已點按、已開啟、已傳送、已取消訂閱](assets/analytics_connnector_8.png)

1. 完成時，按一下&#x200B;**[!UICONTROL Save]**。

## 建立「分類設定」 {#create-classification-set}

由於移轉至Adobe Analytics 2.0 API，在Campaign中設定外部帳戶之前，您還需要在Adobe Analytics中建立&#x200B;**[!UICONTROL Classification set]**。 此分類設定會將您剛建立的轉換變數（內部行銷活動名稱）連結至報表套裝，這樣Campaign就可以在您設定外部帳戶時，於下一個步驟自動探索及使用它。

若要建立您的「分類設定」：

1. 從[!DNL Adobe Analytics]頂端功能表列選取&#x200B;**[!UICONTROL Components]** > **[!UICONTROL Classification sets]**，然後按一下&#x200B;**[!UICONTROL New]**。

   ![反白顯示「分類設定」的Adobe Analytics元件功能表](assets/analytics_connnector_16.png)

1. 在&#x200B;**[!UICONTROL Add New Classification Set]**&#x200B;對話方塊：

   ![新增「分類設定」對話方塊，其中包含名稱、主要型別、通知和報表套裝訂閱](assets/analytics_connnector_17.png)

   * 輸入分類集的&#x200B;**[!UICONTROL Name]**。
   * 將&#x200B;**[!UICONTROL Type]**&#x200B;設為&#x200B;**[!UICONTROL Primary]**。
   * 在&#x200B;**[!UICONTROL Job notifications]**&#x200B;中，選擇分類設定作業成功或失敗時應通知的人，並提供對應的電子郵件地址。
   * 在&#x200B;**[!UICONTROL Subscriptions]**&#x200B;中，選取您的報表套裝，以及您在上一步中為內部行銷活動名稱建立的轉換變數。

1. 按一下 **[!UICONTROL Save]**。

如需分類集的詳細資訊，請參閱[Adobe Analytics檔案](https://experienceleague.adobe.com/zh-hant/docs/analytics/components/classifications/sets/create-set){target="_blank"}。

設定報表套裝、轉換變數、成功事件和分類設定後，您需要在Adobe Campaign中設定&#x200B;**[!UICONTROL External accounts]**。

## 設定您的Campaign外部帳戶 {#external-account-ac}

您現在需要在 Adobe Campaign 中設定 **[!UICONTROL Web Analytics]** 外部帳戶，以啟用兩個解決方案之間的同步。

請注意，如果在設定外部帳戶時未顯示 **[!UICONTROL Report suite]**、**[!UICONTROL Conversion variables]** 或 **[!UICONTROL Success events]**&#x200B;之一，這表示您在與使用者相關聯的 **[!UICONTROL Product profile]** 中缺少此新建立元件的權限。

如需詳細資訊，請參閱 [Adobe Analytics 的產品設定檔](https://experienceleague.adobe.com/docs/analytics/admin/admin-console/permissions/product-profile.html?lang=zh-Hant#product-profile-admins){target="_blank"}頁面。

1. 瀏覽至Adobe Campaign總管樹狀目錄的&#x200B;**[!UICONTROL Administration]** > **[!UICONTROL Platform]** > **[!UICONTROL External accounts]**&#x200B;資料夾，然後按一下&#x200B;**[!UICONTROL New]**。

   在Campaign Explorer中顯示![外部帳戶清單，並顯示[新增]按鈕](assets/analytics_connnector_9.png)

1. 使用下拉式清單，從 **[!UICONTROL Integration]** 下拉式清單中選取 **[!UICONTROL Web Analytics]** 類型和 **[!UICONTROL Adobe Analytics]**。

   ![具有Web Analytics型別和Adobe Analytics整合的新外部帳戶，設定連結](assets/analytics_connnector_10.png)

1. 按一下 **[!UICONTROL Integration]** 下拉式清單旁的 **[!UICONTROL Configure]** 。

1. 從 **[!UICONTROL Configure Analytics integration]** 視窗，將外部帳戶與先前建立的報告套裝對應，並提供下列資訊：

   * **[!UICONTROL E-Mail]**
   * **[!UICONTROL IMS Org]**
   * **[!UICONTROL Analytics Company]**
   * **[!UICONTROL Report Suite]**


1. 從 **[!UICONTROL eVars]** 類別中，對應在 [!DNL Adobe Analytics] 中設定的兩個 **[!UICONTROL Conversion variables]**。

   >[!NOTE]
   >
   >促銷活動ID和Broadlog ID欄位是透過登入頁面上的JavaScript或處理規則來收集。 [進一步瞭解處理規則](https://experienceleague.adobe.com/zh-hant/docs/analytics/admin/admin-tools/manage-report-suites/edit-report-suite/report-suite-general/c-processing-rules/processing-rules)

   ![設定與Adobe Analytics標籤對應報表套裝、eVar和成功事件的整合](assets/analytics_connnector_11.png)

1. 從 **[!UICONTROL Events]** 類別中，對應 [!DNL Adobe Analytics] 中設定的 10 個&#x200B;**[!UICONTROL Success events]**。

1. 完成時，按一下 **[!UICONTROL Submit]**。 Adobe Campaign 會在對應的 Analytics **[!UICONTROL Report Suite]**&#x200B;中建立 **[!UICONTROL Data source]**、**[!UICONTROL Calculated metrics]**、**[!UICONTROL Remarketing segments]** 和 **[!UICONTROL Classifications]**。

   在 [!DNL Adobe Analytics] 和 Adobe Campaign 之間同步完成後，您可以關閉視窗。

1. 您可以從 **[!UICONTROL Configure Analytics integration]** 視窗的 **[!UICONTROL Data Settings]** 標籤檢視設定。

   使用 **[!UICONTROL Sync]** 按鈕， [!DNL Adobe Campaign] 將同步在 [!DNL Adobe Analytics] 中完成的名稱變更。 如果在 [!DNL Adobe Analytics] 中刪除元件，則將在 [!DNL Adobe Campaign] 中刪除該元件，或顯示為 **未找到**&#x200B;訊息。

   ![資料設定索引標籤列出整合eVar、事件和分類，並附有同步按鈕](assets/analytics_connnector_12.png)

   >[!NOTE]
   >
   > 您無法在此版本的Campaign v8中新增或移除區段。

1. 在 **[!UICONTROL External account]** 中，按一下 **[!UICONTROL Enrich the formula...]** 連結以變更 URL 計算公式，以指定網站分析工具整合資訊 (行銷活動 ID) 和必須追蹤其活動的網站網域。

   ![外部帳戶，其擴充強調的公式連結](assets/analytics_connnector_13.png)

1. 指定網站的網域名稱。

   ![使用網域欄位](assets/analytics_connnector_14.png)擴充追蹤URL對話方塊的計算公式

1. 按一下 **[!UICONTROL Next]** 並確保已儲存域名。

   ![含有多載公式選項和追蹤指令碼的計算公式編輯器](assets/analytics_connnector_15.png)

1. 如有必要，您可以多載計算公式。 要執行此操作，請核取方塊並直接在視窗中編輯公式。

   >[!IMPORTANT]
   >
   >此設定模式為專家使用者保留：此公式中的任何錯誤都可能導致電子郵件傳送停止。

1. **[!UICONTROL Advanced]**&#x200B;標籤可讓您設定或修改更多技術設定。

   * **[!UICONTROL Lifespan]**：可讓您指定延遲（以天為單位），之後技術工作流程便可在Adobe Campaign中復原Web事件。 預設值：180天。
   * **[!UICONTROL Persistence]**：可讓您指定所有網頁事件（例如購買）可歸因於再次行銷活動的期間。 預設值：7天。

>[!NOTE]
>
>如果您使用數個客群測量工具，可在建立外部帳戶時，於&#x200B;**[!UICONTROL Partners]**&#x200B;下拉式清單中選取&#x200B;**[!UICONTROL Other]**。 您只能在傳送屬性中參考一個外部帳戶：因此，您需要借由新增 Adobe 預期的參數以及所有其他測量工具，調整追蹤 URL 的公式。

## 網站分析流程的技術工作流程 {#technical-workflows-of-web-analytics-processes}

Adobe Campaign與Adobe Analytics之間的資料交換由技術工作流程處理，可作為背景工作執行。

此工作流程可從Campaign Explorer樹狀結構中的&#x200B;**[!UICONTROL Administration]** > **[!UICONTROL Production]** > **[!UICONTROL Technical workflows]** > **[!UICONTROL Web analytics process]**&#x200B;資料夾下使用。

![Web Analytics處理技術工作流程，包含訊號、差異計算及指標傳送步驟](assets/webanalytics_workflows.png)

**[!UICONTROL Sending of indicators and campaign attributes]**&#x200B;工作流程可讓您使用Adobe Analytics Connector透過Adobe Campaign將電子郵件行銷活動指標傳送至[!DNL CX Enterprise]。 此工作流程每天凌晨 4:00 會觸發，且可能需要 24 小時才會將資料傳送至 Analytics。

請注意，不應重新啟動此工作流程，否則會重新傳送所有可能扭曲 Analytics 結果的先前資料。

相關指標包括：

* **[!UICONTROL Messages to deliver]** (@toDeliver)
* **[!UICONTROL Processed]** (@processed)
* **[!UICONTROL Success]** (@success)
* **[!UICONTROL Total count of opens]** (@totalRecipientOpen)
* **[!UICONTROL Recipients who have opened]** (@recipientOpen)
* **[!UICONTROL Total number of recipients who clicked]** (@totalRecipientClick)
* **[!UICONTROL People who clicked]** (@personClick)
* **[!UICONTROL Number of distinct clicks]** (@recipientClick)
* **[!UICONTROL Opt-Out]** (@optOut)
* **[!UICONTROL Errors]** (@error)

>[!NOTE]
>
>傳送的資料是根據上次快照的差值，可能導致量度資料中的負值。

傳送的屬性如下：

* **[!UICONTROL Internal name]** (@internalName)
* **[!UICONTROL Label]** (@label)
* **[!UICONTROL Label]** (operation/@label): 僅在安裝了 **&#x200B;**&#x200B;Campaign 套件時
* **[!UICONTROL Nature]** (operation/@nature): 僅在安裝了 **&#x200B;**&#x200B;Campaign 套件時
* **[!UICONTROL Tag 1]** (webAnalytics/@tag1)
* **[!UICONTROL Tag 2]** (webAnalytics/@tag2)
* **[!UICONTROL Tag 3]** (webAnalytics/@tag3)
* **[!UICONTROL Contact date]** (scheduling/@contactDate)

## 追蹤傳遞 {#tracking-deliveries-in-adobe-campaign}

為了讓[!DNL CX Enterprise]能夠在Adobe Campaign傳送後追蹤網站上的活動，您必須在傳送屬性中參考相符的聯結器。 若要這麼做，請套用下列步驟：

1. 開啟要追蹤之行銷活動的傳送。

   ![在行銷活動工作流程中，使用傳送屬性按鈕箭頭的電子郵件傳送](assets/webanalytics_delivery_properties_003.png)

1. 開啟傳送屬性。
1. 前往&#x200B;**[!UICONTROL Web Analytics]**&#x200B;標籤，並選取先前建立的外部帳戶。 請參閱[在Adobe Campaign中設定外部帳戶](#external-account-ac)。

   ![傳遞屬性Web Analytics索引標籤，其中的Web Analytics帳戶清單顯示Adobe Analytics整合](assets/webanalytics_delivery_properties_002.png)

1. 您現在可以傳送傳遞內容，並在 Adobe Analytics 中存取報告。


## 建立再次行銷活動 {#create-a-re-marketing-campaign}

若要準備再次行銷活動，只需建立要用於再次行銷類型行銷活動的傳送範本。 然後設定再次行銷活動，並將其連結至區段。 每個區段必須有不同的再次行銷活動。

當 Adobe Campaign 完成分析初始行銷活動鎖定目標之人員的行為的區段後，就會自動開始再次行銷活動。 如果放棄購買或檢視產品而未進行購買，則會傳送傳遞內容給相關收件者，以供其網站瀏覽完成購買。

Adobe Campaign提供個人化傳遞範本，供您使用或據以準備行銷活動。

1. 從&#x200B;**[!UICONTROL Explorer]**，前往 Adobe Campaign 樹的&#x200B;**[!UICONTROL Resources]** > **[!UICONTROL Templates]** > **[!UICONTROL Delivery templates]**&#x200B;資料夾。
1. 複製 Adobe Campaign 提供的&#x200B;**[!UICONTROL Email delivery (re-marketing)]**&#x200B;範本或再次行銷範本範例。
1. 個人化範本以符合您的需求並加以儲存。
1. 建立新行銷活動，並從下拉式清單中選取&#x200B;**[!UICONTROL Re-marketing campaign]**&#x200B;範本。
1. 按一下&#x200B;**[!UICONTROL Configure...]**&#x200B;連結，以指定連結至行銷活動的區段和傳送範本。
1. Select Analytics e[外部帳戶](#external-account-ac)及相關區段。
1. 選取要用於此再次行銷活動的傳送範本，然後按一下&#x200B;**[!UICONTROL Finish]**&#x200B;以關閉視窗。
1. 按一下&#x200B;**[!UICONTROL OK]**&#x200B;以關閉行銷活動視窗。

**[!UICONTROL Re-marketing efficiency]**&#x200B;報告可透過全域報告頁面存取。 它可讓您檢視與 Adobe Campaign 再次行銷活動後購物車放棄次數相關的轉換聯絡人數 (亦即已購買商品)。 轉換率是每週、每月或自Adobe Campaign與Adobe Analytics開始同步後計算。

**相關主題**

* [Campaign - Experience Cloud觸發器整合](ac-triggers.md)
