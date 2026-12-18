---
product: campaign
title: 讀取清單
description: 進一步了解讀取清單工作流程活動
feature: Workflows, Targeting Activity
role: User, Developer
version: Campaign v8, Campaign Classic v7
exl-id: 91c87f8f-bdd2-4ca1-94c2-ec9e7affc1a0
TQID: 'https://experienceleague.adobe.com/J-3G1xfCNkBVkmO0WqjHtstOGq5LE8ymd2oa8f-VSSE'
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
  - id: ff84ab2f-a7c2-4ced-a3c8-5113f4348d99
    internal-label: Targeting Activity
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '663'
ht-degree: 0%
---
# 讀取清單{#read-list}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何使用讀取清單活動，將清單中的資料複製到工作流程工作表中，篩選該清單並從傳遞目標排除電子郵件地址，以便在整個工作流程中使用資料。

>[!ENDSHADEBOX]

在工作流程中處理的資料可能來自已預先準備資料或將其結構化的清單（在先前的細分或檔案上傳後）。

**[!UICONTROL Read list]**&#x200B;活動可讓您從工作流程工作表格的清單複製資料，例如來自查詢的資料。 然後即可在整個工作流程中存取。

要處理的清單可依據選取的選項和&#x200B;**[!UICONTROL Read list]**&#x200B;活動中定義的引數，明確指定、由指令碼計算或動態本地化。

![在Source篩選下讀取明確選取指定之清單活動、選取的清單以及編輯查詢連結](assets/list_edit_select_option_01.png)

如果未明確指定清單，您必須提供清單作為範本，以找出其結構。

![讀取清單活動，其名稱是由選取的指令碼計算，且清單下拉式清單已開啟](assets/s_advuser_list_template_select.png)

設定清單選擇後，您可以使用&#x200B;**[!UICONTROL Edit query]**&#x200B;選項新增篩選器，以保留母體的一部分，以供下一個工作流程使用。

![價格上含有編輯查詢篩選器的讀取清單活動不是空的，已套用至選取的清單](assets/wf_readlist_1.png)

>[!CAUTION]
>
>若要在讀取清單活動中建立篩選器，相關清單必須是「檔案」型別。

您可以透過首頁的&#x200B;**[!UICONTROL Profiles and Targets > Lists]**&#x200B;連結，直接在Adobe Campaign中建立清單。 您也可以在工作流程中使用&#x200B;**[!UICONTROL List update]**&#x200B;活動來建立它們。

**範例：排除傳送位址清單**

下列範例可讓您使用要排除在電子郵件傳遞目標之外的電子郵件地址清單。

![工作流程包含讀取清單和加入排除的新連絡人檔案查詢，然後傳送和等待3天](assets/s_advuser_list_read_sample_1.png)

**新連絡人**&#x200B;資料夾中包含的設定檔必須透過傳遞動作定位。 要從目標中排除的電子郵件地址會儲存在外部清單中。 在我們的範例中，排除只需要電子郵件地址的資訊。

1. **新連絡人**&#x200B;資料夾選擇查詢必須讓您載入選取的設定檔電子郵件地址，才能與清單中的資訊對齊。

   ![新連絡人查詢活動，其電子郵件欄位已新增至補充資訊下](assets/s_advuser_list_read_sample_0.png)

1. 在此處，清單儲存在&#x200B;**清單**&#x200B;資料夾中，並計算其標籤。

   ![使用List資料夾及黑名單檔案的計算標籤讀取清單活動](assets/s_advuser_list_read_sample_2.png)

1. 為了從主要目標排除外部清單的電子郵件地址，您必須設定排除活動，並指定&#x200B;**新連絡人**&#x200B;資料夾包含要保留的資料。 此集和排除活動之任何其他入站集之間的聯合資料將從目標中刪除。

   ![新連絡人檔案設定為主要集和排除規則表格的排除活動](assets/s_advuser_list_read_sample_3.png)

   排除規則是在編輯工具的中央區段中設定。 按一下&#x200B;**[!UICONTROL Add]**&#x200B;按鈕以定義要套用的排除型別。

   您可以根據活動的傳入轉變數來定義數個排除專案。

1. 在&#x200B;**[!UICONTROL Exclusion set]**&#x200B;欄位中，選取&#x200B;**[!UICONTROL Read list]**&#x200B;活動：此活動中的資料將從主要集中排除。

   在我們的範例中，聯結上有排除專案：清單中包含的資料將透過包含電子郵件地址的欄位，與主要集的資料進行調解。 若要設定加入，請在&#x200B;**[!UICONTROL Change dimension]**&#x200B;欄位中選取&#x200B;**[!UICONTROL Joins]**。

   ![例外狀況定義，其為「讀取」清單做為排除集，且「變更」維度中的「聯結」選項為](assets/s_advuser_list_read_sample_4.png)

1. 然後選取與兩組中（Source和目的地）的電子郵件地址相對應的欄位。 然後會連結欄，而且其電子郵件地址在匯入地址清單中的收件者將從目標中排除。
