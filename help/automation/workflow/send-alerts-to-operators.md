---
product: campaign
title: 傳送個人化警示給營運商
description: 瞭解如何傳送個人化警示給營運商
feature: Workflows
version: Campaign v8, Campaign Classic v7
exl-id: 41a009f6-d1e9-40c9-8494-3bbb4bd3d134
TQID: 'https://experienceleague.adobe.com/dNaZR5YIugp9CIju-jKPHqztQu75IurMvxJtbTILOTY'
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
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '508'
ht-degree: 1%
---
# 傳送個人化警示給營運商{#sending-personalized-alerts-to-operators}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何將查詢母體儲存至執行個體變數、測試母體計數以及設定警示活動，以便在傳送給運運算元的警示中包含目標母體的欄位。

>[!ENDSHADEBOX]

在此範例中，我們想傳送警報給運運算元，該警報會包含開啟電子報但未點按其中所含連結的設定檔名稱。

設定檔的名字和姓氏欄位已連結至&#x200B;**[!UICONTROL Recipients]**&#x200B;目標維度，而&#x200B;**[!UICONTROL Alert]**&#x200B;活動已連結至&#x200B;**[!UICONTROL Operator]**&#x200B;目標維度。 因此，兩個目標維度之間沒有可用的欄位來執行調解，並擷取名字和姓氏欄位，以及將它們顯示在警報活動中。

建立工作流程的過程如下：

1. 使用&#x200B;**[!UICONTROL Query]**&#x200B;活動來鎖定資料。
1. 將&#x200B;**[!UICONTROL JavaScript code]**&#x200B;活動新增至工作流程，以將查詢的母體儲存至執行個體變數。
1. 使用&#x200B;**[!UICONTROL Test]**&#x200B;活動檢查母體計數。
1. 根據&#x200B;**[!UICONTROL Test]**&#x200B;活動結果，使用&#x200B;**[!UICONTROL Alert]**&#x200B;活動傳送警示給運運算元。

![具有查詢、JavaScript程式碼和測試活動的工作流程；True分支會導向到Alert活動，False到End 2。](assets/uc_operator_1.png)

## 將母體儲存至執行個體變數 {#saving-the-population-to-the-instance-variable}

將下列程式碼新增至&#x200B;**[!UICONTROL JavaScript code]**&#x200B;活動。

```
var query = xtk.queryDef.create(  
    <queryDef schema="temp:query" operation="select">  
      <select>  
       <node expr="[target/recipient.@firstName]"/>  
       <node expr="[target/recipient.@lastName]"/>  
      </select>  
     </queryDef>  
  );  
  var items = query.ExecuteQuery();
```

請確定Javascript程式碼對應於您的工作流程資訊：

* **[!UICONTROL queryDef schema]**&#x200B;標籤應該對應到查詢活動中使用的目標維度名稱。
* **[!UICONTROL node expr]**&#x200B;標籤應該對應至您要擷取的欄位名稱。

![包含queryDef結構描述temp:query以及醒目提示目標firstName和lastName節點的JavaScript程式碼指令碼。](assets/uc_operator_3.png)

若要擷取這些資訊，請遵循下列步驟：

1. 以滑鼠右鍵按一下&#x200B;**[!UICONTROL Query]**&#x200B;活動的出站轉變，然後選取&#x200B;**[!UICONTROL Display the target]**。

   ![在查詢活動的出站轉變上按一下滑鼠右鍵功能表，並選取顯示目標。](assets/uc_operator_4.png)

1. 在清單上按一下滑鼠右鍵，然後選取&#x200B;**[!UICONTROL Configure list]**。

   ![目標清單的記錄，且右鍵功能表已開啟且已選取[設定]清單。](assets/uc_operator_5.png)

1. 查詢目標維度和欄位名稱會顯示在清單中。

   ![設定清單資料行索引標籤，顯示反白顯示的查詢temp:query根專案及其目標維度欄位。](assets/uc_operator_6.png)

## 測試母體計數 {#testing-the-population-count}

將下列程式碼新增至&#x200B;**[!UICONTROL Test]**&#x200B;活動，以檢查目標母體是否包含至少1個設定檔。

```
var.recCount>0
```

![使用條件vars.recCount>0和預設False分支，以True條件分叉測試活動。](assets/uc_operator_7.png)

## 設定警報 {#setting-up-the-alert}

現在，母體已新增到具有所需欄位的執行個體變數中，您可以將這些資訊新增到&#x200B;**[!UICONTROL Alert]**&#x200B;活動中。

若要這麼做，請在&#x200B;**[!UICONTROL Source]**&#x200B;索引標籤中新增下列程式碼：

```
<ul>
<%
var items = new XML(instance.vars.items)
for each (var item in items){
%>
<li><%= item.target.@firstName %> <%= item.target.@lastName %></li>
<%
} %></ul>
```

>[!NOTE]
>
>**[!UICONTROL <%= item.target.recipient.@fieldName %>]**&#x200B;命令可讓您新增已透過&#x200B;**[!UICONTROL JavaScript code]**&#x200B;活動儲存至執行個體變數的其中一個欄位。\
>只要欄位已插入JavaScript程式碼中，您就可以新增所需數量的欄位。

![已將警示活動指派給運運算元，訊息會循環播放已儲存的專案，以列出名字和姓氏。](assets/uc_operator_8.png)
