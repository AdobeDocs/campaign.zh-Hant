---
title: 擴充行銷活動綱要
description: 瞭解如何延伸Campaign綱要
feature: Schema Extension, Data Model
role: Developer
level: Intermediate, Experienced
exl-id: e4dcb228-0683-437a-88cd-bd7ed33da921
TQID: 'https://experienceleague.adobe.com/KxMO1S6yuFZUJAUIeSaF-J-s-SBLoODGWcOxImPONg0'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: b82389f8-9b5e-4083-8e3b-3cef299fb8b9
    internal-label: Schemas
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: a72a22e0-8c8d-4019-ba42-3f2644aa91a3
    internal-label: Schema extension
  - id: a1681cd8-6b2e-4955-9113-33b5f7a22b8c
    internal-label: Data model architecture
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '386'
ht-degree: 1%
---
# 擴充綱要{#extend-schemas}

>[!BEGINSHADEBOX]

**在此頁面上：**&#x200B;瞭解如何建立擴充功能綱要、更新資料庫結構並調整輸入表單，以便您可以自訂Campaign資料模型以符合實作需求。

>[!ENDSHADEBOX]

身為技術使用者，您可以自訂Campaign資料模型以符合實作需求：新增元素至現有結構描述、修改結構描述中的元素或刪除元素。

自訂Campaign資料模型的主要步驟為：

1. 建立擴充功能綱要
1. 更新Campaign資料庫
1. 調整輸入表單

>[!CAUTION]
>不可直接修改內建結構描述。 如果您需要調整內建方案，必須擴充方案。

如需深入瞭解Campaign內建資料表及其互動，請參閱[開始使用Campaign資料模型](datamodel.md)。 在[在Campaign](create-schema.md)中建立新結構描述時，另請參閱建議。

若要擴充方案，請遵循下列步驟：

1. 導覽至Explorer中的&#x200B;**[!UICONTROL Administration > Configuration > Data schemas]**&#x200B;資料夾。
1. 按一下「**新增**」按鈕並選取「**[!UICONTROL Extend the data in a table using an extension schema]**」。

   ![使用選取的延伸結構描述來延伸資料表中資料的結構描述型別步驟](assets/extend-schema-option.png)

1. 識別要擴充的內建方案並加以選取。

   ![已針對收件者篩選Source結構描述選取對話方塊，已選取收件者(nms)](assets/extend-schema-select.png)

   依照慣例，請將擴充功能綱要命名為與內建綱要相同的名稱，並使用自訂名稱空間。  請注意，某些名稱空間僅供內部使用。 [了解更多](schemas.md#reserved-namespaces)

   具有名稱空間cus、名稱收件者及標籤收件者的擴充結構描述的![結構描述引數步驟](assets/extend-schema-validate.png)

1. 在架構編輯器中，使用內容功能表新增所需的元素並儲存。

   ![結構描述編輯器，在Attribute上開啟[插入]功能表，列出String、Boolean、Integer、Date和其他型別](assets/extend-schema-edit.png)

   在下列範例中，我們新增&#x200B;**MembershipYear**&#x200B;屬性、設定姓氏的長度限制（此限制會覆寫預設值），並從內建結構描述中移除出生日期。

   ![延伸結構描述XML新增MembershipYear、50個字元的lastName長度並刪除birthDate](assets/extend-schema-sample.png)

   ```xml
   <srcSchema created="YYYY-MM-DD" desc="Recipient table" extendedSchema="nms:recipient"
           img="nms:recipient.png" label="Recipients" labelSingular="Recipient" lastModified="YYYY-MM-DD"
           mappingType="sql" name="recipient" namespace="cus" xtkschema="xtk:srcSchema">
    <element desc="Recipient table" img="nms:recipient.png" label="Recipients" labelSingular="Recipient" name="recipient">
       <attribute label="Member since" name="MembershipYear" type="long"/>
       <attribute length="50" name="lastName"/>
       <attribute _operation="delete" name="birthDate"/>
   </element>
   </srcSchema>
   ```

1. 中斷連線並重新連線至Campaign，以檢查&#x200B;**[!UICONTROL Structure]**&#x200B;索引標籤中的結構描述結構更新。

   cus:recipient結構描述清單欄位的![結構標籤，包括欄位之後的新成員](assets/extend-schema-structure.png)

1. 更新資料庫結構以套用變更。 [了解更多](update-database-structure.md)

1. 在資料庫中實作變更後，您可以調整收件者輸入表單以顯示變更。 [了解更多](forms.md)
