---
product: campaign
title: 資料擷取 (檔案)
description: 進一步瞭解資料擷取（檔案）工作流程活動
feature: Workflows, Data Management Activity
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 8510e879-2862-491f-bc52-ca8f56105932
TQID: 'https://experienceleague.adobe.com/ZTuore2mgh5eLsp9YNJJ2Gzh2Np3KAPz57E-LEMGZU4'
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
  - id: 97f7b899-98c8-5133-9446-bfaf99a51b9f
    internal-label: Data Management Activity
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '450'
ht-degree: 1%
---
# 資料擷取 (檔案){#extraction-file}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何命名輸出檔案、選取資料並新增包含彙總函式的欄，以及新增壓縮或加密檔案的後置程式，以便您能夠從外部檔案的工作流程表格擷取資料。

>[!ENDSHADEBOX]

您可以使用&#x200B;**[!UICONTROL Data extraction (file)]**&#x200B;活動，從外部檔案中的工作流程表格擷取資料。

>[!CAUTION]
>
>此活動必須一律具有包含要擷取之資料的入站轉變。

若要設定資料擷取，請套用下列步驟：

1. 指定輸出檔案的名稱：此名稱可包含變數，可透過欄位右側的個人化按鈕插入。
1. 按一下&#x200B;**[!UICONTROL Edit the file format...]**&#x200B;以選取要擷取的資料。

   ![從[編輯檔案格式]連結開啟擷取檔案格式視窗的資料擷取（檔案）活動。](assets/s_advuser_extract_file_param.png)

   **[!UICONTROL Handle groupings (GROUP BY + HAVING)]**&#x200B;選項新增了額外的步驟來篩選彙總的最終結果，例如，針對指定的採購單型別、已訂購10次以上的客戶等。

1. 如有必要，您可以將新欄新增至輸出檔案，例如計算或處理結果。 若要這麼做，請按一下&#x200B;**[!UICONTROL Add]**&#x200B;圖示。

   ![擷取檔案格式視窗，在[輸出]資料行清單右側反白顯示[新增]圖示。](assets/s_advuser_extract_file_add_col.png)

   在其他行中，按一下&#x200B;**[!UICONTROL Edit expression]**&#x200B;圖示以定義新欄的內容。

   ![在[建立日期]資料行上有[編輯運算式]圖示的輸出資料行清單。](assets/s_advuser_extract_file_add_exp.png)

   然後，您將會存取選取視窗。 按一下&#x200B;**[!UICONTROL Advanced selection]**&#x200B;選擇要套用至資料的程式。

   ![要選取的視窗清單收件者欄位欄位，其進階選取按鈕已反白顯示。](assets/s_advuser_extract_file_advanced_selection.png)

   從清單中選擇所需的公式。

   ![已選取彙總函式上有[處理序]且已選取[最大值]選項的公式型別視窗。](assets/s_advuser_extract_file_agregate_values.png)

您可以定義在資料擷取期間執行的後程式，以便您壓縮或加密檔案。 若要這麼做，必須在活動的&#x200B;**[!UICONTROL Script]**&#x200B;索引標籤中新增所需的命令。

![使用Script索引標籤反白的資料擷取（檔案）活動，以新增後處理命令。](assets/postprocessing_dataextraction.png)

## 彙總函式清單 {#list-of-aggregate-functions}

以下是可用的彙總函式清單：

* **[!UICONTROL Count]**&#x200B;以計算要彙總之欄位的所有非null值，包括（彙總欄位）的重複值。

  **[!UICONTROL Distinct]**&#x200B;以計算要彙總之欄位中不同和非null值的總數（計算之前會排除重複值），

* **[!UICONTROL Sum]**&#x200B;計算數值欄位值的總和，
* **[!UICONTROL Minimum value]**&#x200B;計算欄位的最小值（數字或其他），
* **[!UICONTROL Maximum value]**&#x200B;以計算欄位的最大值（數值或其他），
* **[!UICONTROL Average]**&#x200B;以計算數值欄位值的平均值。
