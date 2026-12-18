---
product: campaign
title: 建立「推薦朋友」意見調查
description: 瞭解建立「推薦朋友」表單的步驟
feature: Surveys
version: Campaign v8, Campaign Classic v7
exl-id: bd94c41a-813a-4ddb-a2bd-c3deab022482
TQID: 'https://experienceleague.adobe.com/n0qp8Q0p18fMbRYxAOu5Qj-0TCf8YgL5vF71F-ZGjbM'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
  - id: 71b1c383-45b9-57e0-b8cd-ea2e98a01a26
    internal-label: Surveys
subfeature_v2:
  - id: ed29abcd-b6a8-4d4b-ab8b-b7e746973281
    internal-label: Web Forms
  - id: e739ee2b-6228-412e-878f-45de0791417d
    internal-label: Use cases
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '862'
ht-degree: 0%
---
# 使用實例：建立轉介表單{#use-case-creating-a-refer-a-friend-form}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何建立包含反向連結區塊的網頁表單、在指令碼中將反向連結連結連結到被推薦者，以及將訊息傳遞給被推薦者，以便您可以讓收件者透過電子郵件地址來參考朋友。

>[!ENDSHADEBOX]

>[!AVAILABILITY]
>
>調查不適用於[Campaign FFDA部署](../../architecture/enterprise-deployment.md)。



在此範例中，我們要與資料庫中的收件者競爭。 網路表單會有一個區段用於輸入答案，另一個區段用於輸入朋友的電子郵件地址以推薦朋友。

![包含識別區域的競爭表單、包含隨機問題的測驗區域，以及邀請朋友的邀請區域](assets/s_ncs_admin_survey_viral_sample_0.png)

識別與競爭區塊是使用前述程式建立的。

若要設定和建立轉介區塊，請套用下列步驟：

1. 建立競爭網路表單，其中包含問題以及用於輸入朋友聯絡資訊的欄位，如下所示：

   ![包含識別碼、遊戲和轉介區段的競爭表單結構（包含好友聯絡欄位）](assets/s_ncs_admin_survey_viral_sample_2.png)

   **您的訊息**&#x200B;欄位可讓您為裁判輸入訊息。 反向連結還必須輸入其&#x200B;**姓氏**、**名字**&#x200B;和&#x200B;**電子郵件**。

   在欄位中輸入的資訊會儲存在稱為訪客表格的特定表格中。

   >[!NOTE]
   >
   >只要收件者未表示同意，您就無法將兩者與收件者儲存在資料庫中。 它們會暫時儲存在專為病毒式行銷活動設計的&#x200B;**訪客**&#x200B;資料表(**nms:visitor**)中。 由於&#x200B;**清除**&#x200B;作業，此表格會定期清除。
   >
   >在此範例中，我們想要鎖定收件者，以建議他們參與反向連結建議的競爭。 不過，在這封郵件中，我們也要向他們提供我們其中一個資訊服務的訂閱。 如果他們訂閱，可以儲存在資料庫中。

   ![表單結構已選取[推薦朋友]區段中的姓氏欄位](assets/s_ncs_admin_survey_viral_sample_5.png)

   與參考者相關的欄位內容將用於設定檔建立指令碼和傳送給他們的訊息中。

1. 首先，建立指令碼以將反向連結連結至被推薦者。

   它包含下列指示：

   ![表單圖表，其中已開啟被推薦者資訊指令碼方塊，設定訪客ID、轉寄URL和反向連結欄位](assets/s_ncs_admin_survey_viral_sample_4.png)

   ```javascript
   ctx.recipient.visitor.@id = xtk.session.GetNewIds(1)
   ctx.recipient.visitor.@forwardUrl = "APP5"
   ctx.recipient.visitor.@referrerEmail = ctx.recipient.@email
   ctx.recipient.visitor.@referrerFirstName = ctx.recipient.@firstName
   ctx.recipient.visitor.@referrerLastName = ctx.recipient.@lastName
   ```

   在頁面識別區塊中輸入的姓氏、名字和電子郵件地址會識別為反向連結的姓氏、名字和電子郵件地址。 這些欄位將重新插入傳送給裁判的訊息內文。

   APP5值符合Web表單的內部名稱：此資訊可讓您找出被推薦者的來源，也就是將訪客連結至根據其建立的Web表單。

1. 儲存方塊可讓您收集資訊並將其儲存在資料庫中。

   ![儲存方塊對話方塊，其中包含調解選項中選取的Visitor元素，以儲存被推薦者](assets/s_ncs_admin_survey_viral_sample_4b.png)

1. 然後建立傳遞範本，連結至在步驟1中建立的資訊服務。 它將會在資訊服務的&#x200B;**[!UICONTROL Choose scenario]**&#x200B;欄位中選取。

   用來建立轉介優惠訊息的傳遞範本包含下列資訊：

   ![邀請朋友傳遞範本，其中包含使用個人化欄位的主旨和HTML內容](assets/s_ncs_admin_survey_viral_sample_7.png)

   此範本具有以下特性：

   * 將訪客表格Select為目標對應。

     已選取訪客(nms:visitor)作為傳遞的目標對應時，使用![Select目標對話方塊](assets/s_ncs_admin_survey_viral_sample_7b.png)

   * 被推薦者的聯絡資訊以及反向連結上的資訊會從訪客表格中取得。 使用個人化按鈕插入。

     傳遞內容中的![Personalization功能表，訪客子功能表列出姓氏、名字、電子郵件和反向連結欄位](assets/s_ncs_admin_survey_viral_sample_7a.png)

   * 此範本包含競爭表單的連結，以及供裁判訂閱電子報的訂閱連結。

     訂閱連結會透過個人化區塊插入。 依預設，它可讓您訂閱設定檔至&#x200B;**電子報**&#x200B;服務。 您可以變更此個人化區塊以符合您的需求，例如為收件者訂閱不同的服務。

   * 內部名稱（此處為「referrer」）將用於訊息傳遞指令碼，如下所示。

   >[!NOTE]
   >
   >如需傳遞範本的詳細資訊，請參閱[Campaign v8檔案](https://experienceleague.adobe.com/docs/campaign/campaign-v8/send/create-templates.html?lang=zh-Hant){target="_blank"}。

1. 建立用於傳遞訂閱訊息的第二個指令碼。

   ![指令碼方塊轉介者儲存及訊息傳送，其程式碼會將轉介電子郵件通知排入轉介者佇列](assets/s_ncs_admin_survey_viral_sample_7c.png)

   ```javascript
   // Updtate visitor to have a link to the referrer recipient
   ctx.recipient.visitor.@referrerId = ctx.recipient.@id
   ctx.recipient.visitor.@xtkschema = "nms:visitor"
   ctx.recipient.visitor.@_operation = "update" 
   ctx.recipient.visitor.@_key = "@id" 
   xtk.session.Write(ctx.recipient.visitor)
   
   // Send email to friend
   nms.delivery.QueueNotification("referrer",
   <delivery>
   <targets>
     <deliveryTarget>
       <targetPart type='query' exclusion='false' ignoreDeleteStatus='false'>
         <where>
           <condition expr={'@id IN ('+ ctx.recipient.visitor.@id +')' }/>
         </where>
       </targetPart>
      </deliveryTarget>
     </targets>
    </delivery>)
   ```

1. 發佈競爭表單並傳送邀請給初始目標的收件者。 當其中一個邀請朋友時，會建立以&#x200B;**轉介選件**&#x200B;範本為基礎的傳遞。

   ![已完成測驗頁面，其中包含「邀請朋友」區段，以及「傳遞」清單，顯示該傳遞進行中](assets/s_ncs_admin_survey_viral_sample_8.png)

   被推薦者已新增至&#x200B;**[!UICONTROL Administration > Visitors node]**&#x200B;中的訪客資料夾：

   ![訪客資料夾列出被推薦者，訪客的[一般]索引標籤顯示名稱、電子郵件和反向連結](assets/s_ncs_admin_survey_viral_sample_9.png)

   其設定檔包含其反向連結輸入的資訊。 它會根據在表單指令碼中輸入的設定進行儲存。 如果他們決定訂閱電子報，則會儲存在收件者表格中。
