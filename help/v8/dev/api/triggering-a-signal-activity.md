---
title: 觸發訊號活動
description: 瞭解如何使用API觸發訊號活動。
audience: developing
content-type: reference
topic-tags: campaign-standard-apis
role: Developer
level: Experienced
exl-id: 9f94e98f-fe04-4369-8946-1380e02cdece
TQID: 'https://experienceleague.adobe.com/dBlJVUgC7x6qy7aztj9BLEL9aHnPsLlODzIwI0Ao8QE'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: b12f6872-9271-4369-85e5-86969a0b99a2
    internal-label: APIs
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '360'
ht-degree: 2%
---
# 觸發訊號活動 {#triggering-a-signal-activity}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何執行GET要求，以擷取具有來源和引數屬性的觸發程式URL和POST要求，以便您可以輕鬆將Campaign自動化與外部系統整合。

>[!ENDSHADEBOX]

在Adobe Campaign Standard工作流程中，可以有一或多個&#x200B;**外部訊號**&#x200B;活動。 這些活動是等待觸發的「監聽器」。

Campaign Standard API可讓您觸發&#x200B;**外部訊號**&#x200B;活動以呼叫工作流程。 API呼叫可包含將擷取至工作流程事件變數的引數（要定位的對象名稱、要匯入的檔案名稱、部分訊息內容等）。 如此一來，您便可輕鬆將Campaign自動化與外部系統整合。

>[!NOTE]
>
>外部訊號活動的觸發頻率不得超過每10分鐘一次，且目標工作流程必須已在執行中。

若要觸發工作流程，請遵循下列步驟：

1. 在工作流程上執行&#x200B;**GET**&#x200B;要求，以擷取外部訊號活動觸發程式URL。

   `GET https://mc.adobe.io/<ORGANIZATION>/campaign/workflow/execution/<workflowID>`

1. 在傳回的URL上執行&#x200B;**POST**&#x200B;要求，以觸發訊號活動，並在承載中加上&#x200B;**&quot;source&quot;**&#x200B;引數。 此屬性為必要屬性，可讓您指定觸發要求來源。

如果您想要使用引數呼叫工作流程，請將其新增至具有&#x200B;**&quot;parameters&quot;**&#x200B;屬性的裝載中。 語法由引數名稱及其值組成（支援下列型別： **字串**、**數字**、**布林值**&#x200B;和&#x200B;**日期/時間**）。

```bash
  -X POST <TRIGGER_URL>
  -H 'Authorization: Bearer <ACCESS_TOKEN>' \
  -H 'Cache-Control: no-cache' \
  -H 'X-Api-Key: <API_KEY>' \
  -H 'Content-Type: application/json;charset=utf-8' \
  -H 'Content-Length:79' \
  -i
  -d {
  -d    "source":"<SOURCE>",
  -d    "parameters":{
  -d      "<PARAMETER_NAME":"<PARAMETER_VALUE>",
  -d      "<PARAMETER_NAME":"<PARAMETER_VALUE>",
  -d      "<PARAMETER_NAME":"<PARAMETER_VALUE>",  
  -d      "<PARAMETER_NAME":"<PARAMETER_VALUE>"
  -d    }
  -d }
```

>[!NOTE]
>
>將引數新增至承載時，請確定其&#x200B;**name**&#x200B;和&#x200B;**type**&#x200B;值與External signal活動中宣告的資訊一致。 此外，承載大小不應超過64Ko。

<br/>

***範例要求***

在工作流程上執行GET要求。

```bash
-X GET https://mc.adobe.io/<ORGANIZATION>/campaign/workflow/execution/<workflowID> \
-H 'Content-Type: application/json' \
-H 'Authorization: Bearer <ACCESS_TOKEN>' \
-H 'Cache-Control: no-cache' \
-H 'X-Api-Key: <API_KEY>'
```

它會傳回工作流程訊號活動和相關的觸發程式URL。

```json
{
"PKey": "<PKEY>",
"activities": {
  "activity": {
    "signal1": {
      ...
      "trigger": {
        "href": "https://mc.adobe.io/<ORGANIZATION>/campaign/workflow/execution/<PKEY>/activities/activity/<PKEY>/trigger/"
        },
        ...
      }
    }
  }
}
```

若要觸發訊號活動，請使用「source」在觸發程式URL上執行POST要求。 如果要使用引數呼叫工作流程，請新增「引數」屬性。

```bash
-X POST https://mc.adobe.io/<ORGANIZATION>/campaign/workflow/execution/<PKEY>/activities/activity/<PKEY>/trigger \
-H 'Content-Type: application/json' \
-H 'Authorization: Bearer <ACCESS_TOKEN>' \
-H 'Cache-Control: no-cache' \
-H 'X-Api-Key: <API_KEY>' \
-i
-d '{
-d "source":"API",
-d "parameters":{
-d    "audience":"audience",
-d    "email":"anna.varney@mail.com",
-d    "template":"05",
-d    "contentURL":"http://www.adobe.com/tw",
-d    "test":"true",
-d    "segmentCode":"my segment",
-d    "attribute":"2019-04-03 08:17:19.100Z"}
-d  }'
```

<!-- + réponse -->

如果未在外部訊號活動中宣告其中一個引數，POST要求會傳回以下錯誤，指出遺漏了哪個引數。

```text
RST-360011 An error has occurred - please contact your administrator.
'contentURL' parameter isn't defined in signal activity.
XTK-170006 Unable to parse expression 'HandleTrigger(@name, $(source), $({parameters}))'.
RST-360000 Error while assessing 'HandleTrigger(@name, $(source), $({parameters}))' expression ('xtk:workflow:execution/activities/signal/trigger' resource)
```
