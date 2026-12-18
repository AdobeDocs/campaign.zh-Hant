---
product: campaign
title: 跨頻道傳遞工作流程
description: 進一步瞭解跨頻道傳遞工作流程
feature: Workflows, Channels Activity
role: User
version: Campaign v8, Campaign Classic v7
exl-id: fb498233-4df8-4c9e-a082-3e657c6756c9
TQID: 'https://experienceleague.adobe.com/pZMIH1ybEjeTJjrkSWK9Rch79y9MDFqK0Tjzl3g7hnQ'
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
  - id: bce277d1-7efa-48d8-9a1b-b588bb45ba1c
    internal-label: Channels Activity
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '834'
ht-degree: 1%
---
# 跨頻道傳遞工作流程{#cross-channel-delivery-workflow}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何建立對象、建立包含優惠方案的電子郵件，以及依行為來區隔收件者，以便您可以傳送電子郵件給群組，以及傳送簡訊給其他群組。

>[!ENDSHADEBOX]

此使用案例提供的範例涉及跨通道傳送工作流程。 跨通道傳遞的一般概念在[本節](cross-channel-deliveries.md)中呈現。

目標是將對象從資料庫的收件者細分為不同的群組，以便向群組傳送電子郵件並向其他群組傳送簡訊。

此使用案例的主要實作步驟如下：

1. 建立&#x200B;**[!UICONTROL Query]**&#x200B;活動以鎖定您的對象。
1. 正在建立包含優惠方案連結的&#x200B;**[!UICONTROL Email delivery]**&#x200B;活動。
1. 使用&#x200B;**[!UICONTROL Split]**&#x200B;活動來：

   * 傳送另一封電子郵件給未開啟第一封電子郵件的收件者。
   * 傳送SMS給已開啟電子郵件但未按一下選件連結的收件者。
   * 將開啟電子郵件並按一下連結的收件者新增至資料庫。

![從Gold會員查詢及電子郵件到提醒電子郵件、簡訊及清單更新的工作流程（透過[等待及分割]）](assets/wkf_cross-channel_7.png)

## 步驟1：建立對象 {#step-1--build-the-audience}

若要定義您的目標，請建立查詢以識別收件者。

1. 建立行銷活動。 深入瞭解[建立行銷活動](../campaigns/marketing-campaign-create.md)。
1. 在行銷活動的&#x200B;**[!UICONTROL Targeting and workflows]**&#x200B;索引標籤中，新增&#x200B;**查詢**&#x200B;活動至您的工作流程。 有關使用此活動的詳細資訊，請參閱[本區段](query.md)。
1. 定義將接收您傳遞的收件者。 例如，選取「金級」成員作為目標維度。
1. 新增篩選條件至您的查詢。 在此範例中，選取擁有電子郵件地址和行動電話號碼的收件者。

   ![條件電子郵件不空白且行動不空白的金級成員清單篩選視窗](assets/wkf_cross-channel_3.png)

1. 儲存您的變更。

## 步驟2：建立包含優惠方案的電子郵件 {#step-2--create-an-email-including-an-offer}

1. 建立電子郵件傳遞。
1. 設計訊息並將包含優惠方案的連結插入內容中。

   ![包含優惠方案選擇選項、優惠方案空間欄位和排除不符合資格的收件者的優惠方案管理視窗](assets/wkf_cross-channel_1.png)

   如需將優惠方案整合至訊息內文的詳細資訊，請參閱[使用Adobe Campaign傳送電子郵件](../../v8/send/email.md)。

1. 儲存您的變更。
1. 用滑鼠右鍵按一下&#x200B;**[!UICONTROL Email delivery]**&#x200B;活動以開啟。
1. Select **[!UICONTROL Generate an outbound transition]**&#x200B;選項以復原母體及追蹤記錄。

   ![已選取產生出站轉變的電子郵件傳遞活動](assets/wkf_cross-channel_2.png)

   這可讓您使用此資訊，根據收件者在收到第一封電子郵件時的行為來傳送另一個傳遞。

1. 新增&#x200B;**[!UICONTROL Wait]**&#x200B;活動，讓收件者有幾天的時間開啟電子郵件。

   ![持續時間欄位設為3d](assets/wkf_cross-channel_4.png)的等待活動

## 步驟3：將產生的對象分段 {#step-3--segment-the-resulting-audience}

在識別目標並建立第一個傳遞後，您需要使用篩選條件將目標細分為不同的母體。

1. 將&#x200B;**分割**&#x200B;活動新增至工作流程並加以開啟。 有關使用此活動的詳細資訊，請參閱[本區段](split.md)。
1. 從查詢上游計算的母體建立三個區段。

   ![使用三個子集分割活動子集索引標籤：未開啟電子郵件、已開啟但未按一下連結、已按一下](assets/wkf_cross-channel_6.png)

1. 針對第一個子集，選取&#x200B;**[!UICONTROL Add a filtering condition on the inbound population]**&#x200B;選項並按一下&#x200B;**[!UICONTROL Edit]**。

   ![分割子集未在傳入母體及編輯連結上新增篩選條件時開啟電子郵件](assets/wkf_cross-channel_8.png)

1. Select **[!UICONTROL Recipients of a delivery]**&#x200B;做為限制篩選器，然後按一下&#x200B;**[!UICONTROL Next]**。

   ![目標定位與篩選維度視窗，其中包含限制篩選清單中選取之傳遞的收件者](assets/wkf_cross-channel_9.png)

1. 在篩選設定中，從&#x200B;**[!UICONTROL Behavior]**&#x200B;下拉式清單中選取&#x200B;**[!UICONTROL Recipients who have not opened or clicked (email)]**，然後從傳遞清單中選取包含您要傳送之優惠方案的電子郵件。 按一下 **[!UICONTROL Finish]**。

   ![目標元素視窗的行為設定為未開啟或點按的收件者（電子郵件）和已選取的傳遞](assets/wkf_cross-channel_10.png)

1. 以類似方式繼續第二個子集，並從&#x200B;**[!UICONTROL Behavior]**&#x200B;下拉式清單中選取&#x200B;**[!UICONTROL Recipients who have not clicked (email)]**。

   ![未點按（電子郵件）的收件者已開啟行為清單](assets/wkf_cross-channel_11.png)

1. 對於第三個子集，在選取&#x200B;**[!UICONTROL Add a filtering condition on the inbound population]**&#x200B;並按一下&#x200B;**[!UICONTROL Edit]**&#x200B;後，選取&#x200B;**[!UICONTROL Use a specific filtering dimension]**&#x200B;選項。
1. 從&#x200B;**[!UICONTROL Filtering dimension]**&#x200B;下拉式清單中的Select **[!UICONTROL Recipient tracking log]**，反白標示&#x200B;**[!UICONTROL List of restriction filters]**&#x200B;中的&#x200B;**[!UICONTROL Filtering conditions]**，然後按一下&#x200B;**[!UICONTROL Next]**。

   ![使用選取且篩選維度設定為收件者追蹤記錄檔的特定篩選維度](assets/wkf_cross-channel_12.png)

1. Select的篩選條件如下：

   ![篩選條件：型別等於電子郵件點選、傳遞標籤等於電子郵件（含冬季優惠），以及優惠冬季優惠](assets/wkf_cross-channel_13.png)

1. 按一下&#x200B;**[!UICONTROL Finish]**&#x200B;以儲存變更。

## 步驟4：完成工作流程 {#step-4--finalize-the-workflow}

1. 在從&#x200B;**[!UICONTROL Split]**&#x200B;活動產生的三個子集之後，將相關活動新增到您的工作流程中：

   * 新增&#x200B;**[!UICONTROL Email delivery]**&#x200B;活動以傳送提醒電子郵件至第一個子集。
   * 新增&#x200B;**[!UICONTROL Mobile delivery]**&#x200B;活動以傳送SMS訊息至第二個子集。
   * 新增&#x200B;**[!UICONTROL List update]**&#x200B;活動以將對應的收件者新增至資料庫。

1. 在工作流程中按兩下傳送活動以進行編輯。
1. 連按兩下&#x200B;**[!UICONTROL List update]**&#x200B;活動並選取&#x200B;**[!UICONTROL Generate an outbound transition]**&#x200B;選項。
1. 按一下動作列中的&#x200B;**開始**&#x200B;按鈕以執行工作流程。

**查詢**&#x200B;活動所定位的母體將會分段，以根據收件者的行為接收電子郵件或SMS傳遞。 剩餘母體將使用&#x200B;**[!UICONTROL List update]**&#x200B;活動新增至資料庫。
