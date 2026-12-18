---
product: campaign
title: 管理行銷資源
description: 瞭解如何管理行銷資源
feature: Campaigns, Resource Management
version: Campaign v8, Campaign Classic v7
role: User
exl-id: 4d91fb7d-f846-4644-b83d-5a6a988ae297
TQID: 'https://experienceleague.adobe.com/YowEClSN-SSHkR3yXX57hKjwXY-6JUjakGlccGKS6V8'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: 8d5d4b17-44c6-5e7b-891c-b4277613013d
    internal-label: Resource Management
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1372'
ht-degree: 1%
---
# 管理行銷資源{#managing-marketing-resources}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何新增、鎖定、核准及發佈行銷資源，並將其連結至行銷活動，以便您隨時可以追蹤每個資源的狀態和歷史記錄。

>[!ENDSHADEBOX]

使用Adobe Campaign管理和追蹤行銷活動生命週期中涉及的行銷資源。 這些行銷資源可以是白皮書、資料檔案、標誌或與行銷活動相關的任何其他資產。

對於透過Adobe Campaign管理的每個行銷資源，您可以隨時追蹤其狀態和歷史記錄，並檢視目前版本。

根據預設，行銷資源儲存在Campaign檔案總管的&#x200B;**[!UICONTROL MRM > Marketing resources]**&#x200B;資料夾中。

## 新增行銷資源 {#adding-a-marketing-resource}

若要新增行銷資源，請遵循下列步驟：

1. 瀏覽至&#x200B;**[!UICONTROL Campaigns]**&#x200B;標籤，然後選取&#x200B;**[!UICONTROL Marketing resouces]**。

1. 按一下 **[!UICONTROL Create]** 按鈕。
   ![行銷資源清單位於[行銷活動]索引標籤中，並反白顯示[建立]按鈕。](assets/add-a-mkt-resource.png)
1. 在「行銷資源」視窗中拖放檔案，將其上傳至Campaign伺服器。 您也可以使用&#x200B;**[!UICONTROL Upload file to server...]**&#x200B;連結。
   ![行銷資源建立視窗，其中包含上傳檔案至伺服器連結以新增檔案。](assets/mkt-resource-creation.png)

上傳完成後，資源會新增至可用資源清單中。

## 管理行銷資源 {#manage-marketing-resources}

上傳後，所有Adobe Campaign操作員都可使用行銷資源。 他們可以檢視、製作復本以修改檔案，或更新伺服器上的檔案。

![行銷資源儀表板，包含儀表板、編輯和預覽標籤、狀態、檔案和指派的運運算元。](assets/open-a-marketing-resource.png)

使用&#x200B;**[!UICONTROL Edit]**&#x200B;索引標籤中的&#x200B;**[!UICONTROL Assigned to]**&#x200B;下拉式清單來選取負責資源的運運算元。

![在已開啟指派至運運算元下拉式清單的行銷資源編輯標籤。](assets/assign-a-mkt-resource.png)

您也可以選取負責資源驗證和資源發佈的運運算元或運運算元群組。 若要存取這些選項，請按一下&#x200B;**[!UICONTROL Advanced parameters]**&#x200B;連結。

啟動資源驗證程式時，會以電子郵件通知這些操作者。

如果未選取任何檢閱者，則資源&#x200B;**[!UICONTROL cannot be]**&#x200B;需經過核准。

使用&#x200B;**[!UICONTROL Audit]**&#x200B;索引標籤來新增校訂閱讀器並定義資源的可用日期。 在此日期之後，它將會顯示為&#x200B;**[!UICONTROL Late]**&#x200B;狀態。

>[!NOTE]
>
>**[!UICONTROL History]**&#x200B;索引標籤包含資源的下載和更新記錄。 **[!UICONTROL Details]**&#x200B;按鈕可讓您檢視選取的版本。
>
>**[!UICONTROL Audit]**&#x200B;索引標籤可讓您監視對資源執行的任何動作：核准、拒絕核准、相關評論或出版物。

### 鎖定/解除鎖定資源 {#locking-unlocking-a-resource}

建立之後，行銷資源儀表板中就會提供資源，操作員可以編輯和修改資源。

當運運算元開始處理資源時，最佳實務是鎖定該資源，以防止其他運運算元同時修改資源。 接著會保留資源：它仍可存取，但無法由其他運運算元在伺服器上發佈或更新。

只有當行銷資源未核準時，才能鎖定該資源。

若要鎖定資源，您必須按一下資源儀表板中的&#x200B;**[!UICONTROL Lock]**&#x200B;按鈕。

![具有指向[鎖定]按鈕之箭頭的行銷資源儀表板。](assets/lock-a-resource.png)


更新資源後，按一下資源儀表板中的&#x200B;**[!UICONTROL Lock]**&#x200B;按鈕，讓所有操作員都可以再次使用。

特殊訊息會通知任何嘗試存取該訊息的操作者：

![編輯索引標籤訊息，指出檔案在伺服器上，且正在由其他運運算元編輯。](assets/mkt-resource-locked.png)

**[!UICONTROL Tracking]**&#x200B;索引標籤指出鎖定資源的操作員名稱。

![行銷資源的[稽核]索引標籤，其日誌中有校訂閱讀器、可用性日期、擁有者和鎖定專案。](assets/mkt-resource-audit-tab.png)


>[!NOTE]
>
>只有鎖定資源的操作員與具有管理員許可權的操作員才有權解鎖資源。

### 論壇 {#discussion-forums}

對於每個資源，**[!UICONTROL Forum]**&#x200B;索引標籤可讓參與者共用資訊。

![行銷資源上的討論區對話方塊，其主旨、訊息和運運算元要通知欄位。](assets/mkt-resource-forum.png)

在[討論區](discussion-forums.md)區段中瞭解更多。

### 核准流程 {#approval-process}

如果在&#x200B;**[!UICONTROL Tracking]**&#x200B;索引標籤中指定了預期的可用日期，則會在資源詳細資料中顯示該日期。 一旦達到此日期，您就可以使用資源儀表板中的&#x200B;**[!UICONTROL Submit for approval]**&#x200B;按鈕執行核准流程。 資源狀態接著會變更為&#x200B;**[!UICONTROL Approval in progress]**。

若要核准資源，請按一下其控制面板上的&#x200B;**[!UICONTROL Approve the resource]**&#x200B;按鈕。

![行銷資源儀表板，其箭頭指向[核准資源]按鈕。](assets/mkt-resouce-approve.png)

然後，授權的操作員可以接受或拒絕核准。 此動作是可能的：透過已傳送的電子郵件訊息（按一下通知訊息中的連結），或透過使用者端主控台（按一下&#x200B;**[!UICONTROL Approve]** ）按鈕。

核准視窗可讓您輸入註解。

![資源對話方塊上的動作，包含[接受]和[拒絕]選項、[註解]欄位及[核准]按鈕。](assets/mkt-resource-approval-confirmation.png)

瀏覽至&#x200B;**[!UICONTROL Tracking]**&#x200B;索引標籤以檢查核准。

>[!NOTE]
>
>除了為每個行銷資源指定的檢閱者之外，具有管理員許可權的操作者和資源管理員也被授權核准行銷資源。

### 發佈資源 {#publishing-a-resource}

核准後，必須發佈行銷資源。 發佈程式必須根據公司需求進行特定實施。 這表示資源可發佈至外部網路或任何其他伺服器，特定資訊可傳送至外部服務提供者等。

若要發佈資源，請按一下行銷資源控制面板編輯區域中的&#x200B;**[!UICONTROL Publish]**&#x200B;按鈕。

![已核准的行銷資源儀表板，其箭頭指向[發佈]按鈕。](assets/mkt-resource-publish.png)

您也可以透過工作流程自動發佈資源。

發佈資源即表示該資源可供使用（例如供其他任務使用）。 視您資源的性質而定，發佈內容可能會有所不同：對於傳單，發佈可能表示將檔案傳送到印表機；對於網站代理商，發佈可能表示將檔案發佈到網站等。

為了讓Adobe Campaign能夠發佈，您需要建立足夠的工作流程並將其連結至資源。 若要這麼做，請開啟資源的&#x200B;**[!UICONTROL Advanced settings...]**&#x200B;方塊，然後在&#x200B;**[!UICONTROL Post-processing]**&#x200B;欄位中選取所需的工作流程。

![進階引數對話方塊與資源發佈底下的後處理工作流程欄位。](assets/mkt-resource-post-processing-wf.png)

工作流程會執行：

* 當稽核者按一下&#x200B;**[!UICONTROL Publish resource]**&#x200B;連結時（或者，如果未定義稽核者，則為負責資源的人員）。
* 如果資源是透過行銷資源建立任務來管理，只要在任務中勾選&#x200B;**[!UICONTROL Publish the marketing resource]**&#x200B;方塊，它就會在任務設定為&#x200B;**[!UICONTROL Finished]**&#x200B;時執行。 [深入瞭解](creating-and-managing-tasks.md#marketing-resource-creation-task))

如果未立即啟動工作流程（如果執行個體已停止工作流程），資源的狀態會變更為&#x200B;**[!UICONTROL Pending publication]**。 工作流程啟動後，資源的狀態會變更為&#x200B;**[!UICONTROL Published]**。 此狀態未考慮發佈程式中可能出現的錯誤。 檢查工作流程的狀態，確認工作流程已正確執行。

## 將資源連結至行銷活動 {#linking-a-resource-to-a-campaign}

### 參考行銷資源 {#referencing-a-marketing-resource}

假設已在[行銷活動範本](../campaigns/marketing-campaign-templates.md)中選取此功能，則行銷資源可與行銷活動相關聯。

瀏覽至行銷活動儀表板中的&#x200B;**[!UICONTROL Edit > Documents > Resources]**&#x200B;索引標籤，然後按一下&#x200B;**[!UICONTROL Add]**&#x200B;以選取相關資源。

![具有[新增]按鈕的行銷活動的[資源]索引標籤，以及行銷資源選取對話方塊。](assets/link-a-mkt-resource-to-a-campaign.png)

您可以依狀態、性質或型別篩選資源，或套用個人化篩選。

使用&#x200B;**[!UICONTROL Details]**&#x200B;按鈕編輯及預覽資源。

### 將行銷資源新增至傳遞大網 {#adding-a-marketing-resource-to-a-delivery-outline}

行銷資源可以透過傳遞大網與傳遞建立關聯。

深入瞭解[行銷活動傳遞](../campaigns/marketing-campaign-deliveries.md)中的傳遞大綱。

若要這麼做，請在傳遞大網上按一下滑鼠右鍵，然後選取&#x200B;**新增>資源**。

![傳遞概述內容功能表，並選取[新增]和[資源]選項。](assets/mkt-resource-add-in-del-outline.png)

輸入資產名稱，並從&#x200B;**行銷資源**&#x200B;下拉式清單中選取它。

![傳遞大網行銷資源下拉式清單，顯示可選取的可用資源。](assets/mkt-resource-select-in-del-outline.png)


## 庫存管理 {#stock-management}

您可以將行銷資源與一或多個庫存建立關聯，以便管理您的供給，並在庫存不足時在控制面板上顯示警告。


若要將行銷資源與股票建立關聯，請遵循下列步驟：

1. 編輯庫存或建立新庫存。 深入瞭解[庫存管理](../campaigns/providers-stocks-and-budgets.md#stock-management)中的庫存。

1. 新增庫存行，並選取對應的行銷資源。

   ![與行銷資源欄位、初始庫存和警示等級的庫存行對話方塊。](assets/mkt-resource-in-a-stock-line.png)

   選取資源後，您就可以透過資源右側的&#x200B;**[!UICONTROL Edit the link]**&#x200B;圖示編輯選取的資源。

1. 指定初始庫存和警示庫存，然後儲存。

行銷資源&#x200B;**庫存**&#x200B;索引標籤中會指出庫存。
