---
product: campaign
title: 向匿名設定檔呈現優惠方案（傳入互動）
description: 瞭解如何向匿名設定檔呈現優惠方案
feature: Interaction, Offers
version: Campaign v8, Campaign Classic v7
role: User, Admin
exl-id: b7a04360-f8c6-4c69-9594-2b44d3f819b7
TQID: 'https://experienceleague.adobe.com/rl7SIcS-OkMmLnxvPiEfjs51xouGSSyLJV4in-vsoCE'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: 65702805-0026-5ca1-843a-144fa79f0883
    internal-label: Interaction
  - id: ea08db70-4682-59a2-9408-9aedd9548e07
    internal-label: Offers
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '483'
ht-degree: 0%
---
# 匿名互動 {#anonymous-interactions}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何建立匿名環境、從瀏覽器的記錄中識別訪客，以及儲存未識別訪客的資料，以便您可以建議特別針對此型別訪客的優惠。

>[!ENDSHADEBOX]

## 匿名互動的環境 {#environment-for-anonymous-interactions}

根據預設，Campaign **互動**&#x200B;模組附有預先設定的環境，以鎖定內建的收件者表格（已識別的優惠）。 如果您需要鎖定其他表格、匿名選件的訪客表格或自訂收件者表格等，則必須使用目標對應精靈來建立環境。 [進一步瞭解環境](interaction-env.md)。

當您透過對應建立精靈建立匿名環境時，**[!UICONTROL Environment dedicated to incoming anonymous interactions]**&#x200B;方塊會在環境的&#x200B;**[!UICONTROL General]**&#x200B;標籤中自動勾選。

**[!UICONTROL Targeting dimension]**&#x200B;已自動完成。 依預設，它會連結至訪客表格。

**[!UICONTROL Visitor folder]**&#x200B;欄位隨即顯示。 連結至&#x200B;**[!UICONTROL Visitors]**&#x200B;資料夾會自動完成。 此欄位可讓您選擇存放訪客設定檔的位置。

![優惠方案環境，其環境專用於已選取的傳入匿名互動和訪客資料夾欄位](assets/anonymous_environment_option.png)

>[!NOTE]
>
>如果您想要篩選數種型別的訪客，例如，當呈現給一個或多個品牌的匿名優惠方案時，您需要為每個品牌建立一個環境，並為每個環境建立一個&#x200B;**[!UICONTROL Visitors]**&#x200B;型別資料夾。

## 匿名互動的優惠方案目錄 {#offer-catalog-for-anonymous-interactions}

就像傳出互動一樣，傳入互動會整理在優惠方案目錄中，由類別和優惠方案組成。

若要建立類別和空間，請套用與已識別訪客相同的程式。 請參閱[建立優惠方案類別](interaction-offer-catalog.md#creating-offer-categories)和[建立優惠方案環境](interaction-env.md#create-an-offer-environment)。

## 匿名訪客 {#anonymous-visitors}

匿名訪客在連線時，可能會提交至Cookie識別程式。 此隱含辨識是以訪客的瀏覽器記錄為基礎。

在此步驟中，會比較Cookie復原的資料與資料庫中的資料。 在某些情況下，訪客會被識別（然後以隱含方式識別），而在其他情況下，訪客則無法識別（因此會維持匿名）。

若要執行此分析，請核取優惠方案空間的&#x200B;**[!UICONTROL Implicitly identify the individual based on their browser history]**&#x200B;選項。

![根據選取的瀏覽器歷程記錄選項，以隱含方式識別個人的優惠方案空間](assets/identification_anonymous_visitors.png)

## 處理未識別的匿名訪客 {#processing-unidentified-anonymous-visitors}

分析之後，如果未識別匿名訪客，您可以將他們的資料儲存在指定的空間。 這可讓您根據指定的型別規則，建議專門針對這類訪客的優惠方案。

如果沒有可讓您識別連絡人的元素，或您不想向可隱含識別的連絡人建議已識別的優惠，您可以選擇對匿名環境執行遞補。

若要這麼做，請核取&#x200B;**[!UICONTROL Fall back on an anonymous environment if no individuals were identified]**，然後在指定選件空間時，指定&#x200B;**[!UICONTROL Linked anonymous space]**&#x200B;中這些未識別訪客的專屬環境。

![已選取「退回到匿名環境」選項以及「已連結」匿名空間欄位的優惠空間](assets/anonymous_to_anonymous_environment.png)
