---
audience: end-user
user-guide-title: Campaign v8
user-guide-description: Adobe Campaign v8 產品文件 (用戶端主控台)。
title: Adobe Campaign v8 文件
description: Campaign v8 文件
breadcrumb-title: Campaign v8 文件
source-git-commit: dcaf4715ba4db2f22764577c250136627442ba5c
workflow-type: tm+mt
source-wordcount: '1384'
ht-degree: 85%
---

# Adobe Campaign v8 (主控台) 文件 {#campaign-v8}

+ [Campaign v8 文件](campaign-home.md)
+ 發行說明 {#releases}
  + {hide-from-toc}[早期發行說明](start/e-release-notes.md)
  + [版本和升級](start/upgrades.md)
  + [最新版本](start/release-notes.md)
  + 先前版本 {#previous-rn}
    + [2026](start/release-notes-2026.md)
    + [2025](start/release-notes-2025.md)
    + [2024](start/release-notes-2024.md)
    + {hide-from-toc}[2023](start/release-notes-2023.md)
    + {hide-from-toc}[2022](start/release-notes-2022.md)
    + {hide-from-toc}[2021](start/release-notes-2021.md)
  + [護欄](start/ac-guardrails.md)
  + {hide-from-toc}[已知問題](start/known-issues.md)
  + [相容性比較表](start/compatibility-matrix.md)
  + {hide-from-toc}[文件更新](start/documentation-updates.md)
+ 開始使用 {#new}
  + [開始使用 Adobe Campaign](start/get-started.md)
  + [主要功能](start/whats-new.md)
  + [Coworker](start/coworker.md)
  + [探索使用者介面](start/campaign-ui.md)
  + [連線至 Campaign](start/connect.md)
  + [元件與流程](start/ac-components.md)
  + [從 Campaign Classic v7 到 v8](start/v7-to-v8.md)
  + [從 Campaign Standard 至 v8](start/acs-to-v8.md)
  + [常見問題集](start/campaign-faq-comprehensive.md)
  + {hide-from-toc}[電子郵件追蹤畫素和CNIL指引](start/cnil-pixel-tracking.md)
+ 訊息 {#send}
  + [開始使用訊息](start/gs-message.md)
  + [建立您的第一個傳遞](start/create-message.md)
  + [使用傳遞範本](send/create-templates.md)
  + [關於傳遞的最佳實務](start/delivery-best-practices.md)
  + 電子郵件 {#emails}
    + [設計和驗證電子郵件](send/email.md)
    + [定義電子郵件內容](send/defining-the-email-content.md)
    + [定義互動式內容](send/defining-interactive-content.md)
    + [連結至鏡像頁面](send/mirror-page.md)
    + [新增密件副本地址](send/email-bcc.md)
    + [定義額外電子郵件參數](send/email-parameters.md)
    + [傳送和監視電子郵件](send/send.md)
    + [在日文的行動裝置上傳送電子郵件](send/sending-emails-on-japanese-mobiles.md)
    + [將檔案附加到電子郵件](send/attaching-files.md)
  + 簡訊 {#sms}
    + [開始使用簡訊](send/sms/sms.md)
    + [關於SMS聯結器型別](send/sms/sms-connectors.md)
    + [簡訊管道特性](send/sms/sms-channel.md)
    + [建立簡訊傳遞](send/sms/create-sms.md)
    + [定義內容](send/sms/sms-content.md)
    + [選取客群](send/sms/sms-audience.md)
    + [傳送SMS證明](send/sms/sms-proofs.md)
    + [傳送給對象](send/sms/sms-send.md)
    + [監視和追蹤簡訊](send/sms/sms-monitor.md)
    + 設定簡訊頻道 {#config-sms}
      + [簡訊傳遞設定](send/sms/sms-delivery-settings.md)
      + [SMPP 外部帳戶設定](send/sms/smpp-external-account.md)
      + [驗證 SMPP 連線](send/sms/smpp-connection.md)
      + {hide-from-toc}[獨立執行個體](send/sms/sms-standalone-instance.md)
      + [中間來源基礎結構](send/sms/sms-mid-sourcing.md)
      + [SMPP聯結器說明](send/sms/smpp-connector-delivery.md)
  + 推播通知 {#push}
    + [建立和傳送推播通知](send/push.md)
    + 豐富推播 {#rich-push}
      + [設計 Android 豐富的推播傳遞](send/rich-push-android.md)
      + [設計 iOS 豐富的推播傳遞](send/rich-push-ios.md)
    + [設定推播通知頻道](send/push-settings.md)
    + [設定資料收集的推播通知](send/push-data-collection.md)
  + 其他管道 {#other-channels}
    + [LINE 訊息](send/line/line.md)
    + [直接郵件](send/direct-mail.md)
    + [X (Twitter)](send/twitter.md)
    + [自訂外部管道](send/custom-channel.md)
  + 將內容個人化 {#personalize}
    + [開始使用個人化](send/personalize.md)
    + [個人化資料](send/personalization-data.md)
    + [新增個人化欄位](send/personalization-fields.md)
    + [使用個人化區塊](send/personalization-blocks.md)
    + [建立條件](send/conditions.md)
    + [個人化優惠券](send/personalized-coupons.md)
    + [產生個人化 PDF 文件](send/generating-personalized-pdf-documents.md)
    + [自訂表情符號清單](send/customizing-emoticon-list.md)
    + {hide-from-toc}[前置處理指示](delivery/pre-processing-instructions.md)
  + 使用種子地址 {#using-seed-addresses}
    + [使用實例：依條件選取種子地址](delivery/use-case-selecting-seed-addresses-on-criteria.md)
    + [使用實例：設定欄位替代](delivery/use-case-configuring-the-field-substitution.md)
  + A/B 測試 {#a-b-testing}
    + [開始使用 A/B 測試](delivery/get-started-a-b-testing.md)
    + [設定 A/B 測試](delivery/configuring-a-b-testing.md)
    + 使用案例 {#use-case}
      + [關於此使用實例](delivery/a-b-testing-use-case.md)
      + [建立目標定位工作流程](delivery/a-b-testing-uc-targeting-workflow.md)
      + [設定群體樣本](delivery/a-b-testing-uc-population-samples.md)
      + [建立傳遞範本](delivery/a-b-testing-uc-delivery-templates.md)
      + [設定傳遞](delivery/a-b-testing-uc-configuring-deliveries.md)
      + [建立指令碼](delivery/a-b-testing-uc-script.md)
      + [定義最終傳遞](delivery/a-b-testing-uc-final-delivery.md)
      + [開始工作流程](delivery/a-b-testing-uc-start-workflow.md)
      + [分析結果](delivery/a-b-testing-uc-analyzing.md)
  + 驗證和傳送您的傳遞 {#validate}
    + [預覽和校樣](send/preview-and-proof.md)
    + [傳遞分析](send/delivery-analysis.md)
    + [設定並傳送傳遞](send/configure-and-send.md)
    + [傳送時間最佳化](send/predictive.md)
  + 監視您的傳遞 {#monitor}
    + [在Campaign UI中監視傳遞](send/delivery-dashboard.md)
    + [傳遞狀態](send/delivery-statuses.md)
    + [傳遞失敗](send/delivery-failures.md)
    + [隔離](send/quarantines.md)
  + 傳遞性管理 {#deliverability-management}
    + [什麼是傳遞性](send/about-deliverability.md)
    + [控制訊息內容](send/control-message-content.md)
    + [監視傳遞性](send/monitoring-deliverability.md)
    + [收件匣轉譯](send/inbox-rendering.md)
    + [SpamAssassin](send/spamassassin.md)
  + 交易型訊息 {#real-time}
    + [開始使用異動訊息](send/transactional.md)
    + [建立並發佈範本](send/transactional-template.md)
    + 事件管理 {#event}
      + [收集和處理事件](send/event-processing.md)
      + [了解事件說明](send/event-description.md)
      + [傳送和監視訊息](send/delivery-execution.md)
  + 服務與訂閱 {#subscriptions-and-referrals}
    + [管理訂閱](delivery/managing-subscriptions.md)
    + [病毒式行銷及社交行銷](delivery/viral-and-social-marketing.md)
  + 內容管理模組 {#content-management}
    + [關於內容管理](delivery/about-content-management.md)
    + [內容管理員資源與原則](delivery/content-manager-resources-and-principles.md)
    + [使用實例：建立內容管理](delivery/use-case-creating-content-management.md)
    + [資料結構描述](delivery/data-schemas.md)
    + [輸入表單](delivery/input-forms.md)
    + [格式](delivery/formatting.md)
    + [發佈範本](delivery/publication-templates.md)
    + [使用內容範本](delivery/using-a-content-template.md)
    + [豐富內容](delivery/enriching-content.md)
    + [透過工作流程自動化](delivery/automating-via-workflows.md)
+ 設定檔與對象 {#audience}
  + [開始使用輪廓和客群](audiences/gs-audiences.md)
  + [配合客群](start/audiences.md)
  + [存取輪廓](audiences/view-profiles.md)
  + [使用篩選器](audiences/create-filters.md)
  + 新增輪廓 {#add-profiles}
    + [手動建立輪廓](audiences/create-profiles.md)
    + [從檔案匯入輪廓](audiences/import-profiles.md)
    + [在網路表單中收集輪廓資料](audiences/collect-profiles.md)
    + [使用目標對應](audiences/target-mappings.md)
    + [建立測試輪廓](audiences/test-profiles.md)
  + 建立客群 {#create-audiences}
    + [建立連絡人清單](audiences/create-audiences.md)
    + {hide-from-toc}[與Adobe解決方案共用對象](start/shared-audiences.md)
    + [向 Adobe 提交請求](integrations/submitting-request-to-adobe.md)
    + [設定共用受眾整合](integrations/configuring-shared-audiences-integration-in-adobe-campaign.md)
    + [匯入和匯出客群](integrations/importing-and-exporting-audiences.md)
    + {hide-from-toc}[疑難排解對象共用](integrations/integrations-troubleshooting.md)
  + {hide-from-toc}[最佳實務](audiences/audiences-best-practices.md)
  + [管理訂閱](start/subscriptions.md)
+ 登陸頁面與表單 {#content}
  + [建立登陸頁面](dev/landing-pages.md)
  + [設計網頁應用程式和表單](dev/webapps.md)
  + 網頁應用程式 {#web-applications}
    + [開始使用網路應用程式](dev/web/about-web-applications.md)
    + [建立新的網站應用程式](dev/web/creating-a-new-web-application.md)
    + [設計網站應用程式](dev/web/designing-a-web-application.md)
    + [使用案例：建立概觀](dev/web/use-cases-creating-overviews.md)
    + [追蹤網站應用程式](dev/web/translating-a-web-application.md)
    + [追蹤網站應用程式的瀏覽次數](dev/web/tracking-a-web-application.md)
    + [網站應用程式追蹤選擇退出](dev/web/web-application-tracking-opt-out.md)
  + 編輯 HTML 內容 {#editing-html-content}
    + [開始使用 HTML 編輯器](dev/web/about-campaign-html-editor.md)
    + [範本管理](dev/web/template-management.md)
    + [內容編輯器介面](dev/web/content-editor-interface.md)
    + [編輯內容](dev/web/editing-content.md)
    + [內容編輯最佳實務](dev/web/content-editing-best-practices.md)
    + [設定登陸頁面](dev/web/creating-a-landing-page.md)
    + [使用實例：建立電子郵件傳遞](dev/web/use-case-creating-an-email-delivery.md)
  + 網路表單 {#web-forms}
    + [開始使用網路表單](dev/web/about-web-forms.md)
    + [使用網路表單範本](dev/web/using-a-web-form-template.md)
    + [新增欄位至網路表單](dev/web/adding-fields-to-a-web-form.md)
    + [網路表單中的靜態元素](dev/web/static-elements-in-a-web-form.md)
    + [定義網路表單版面](dev/web/defining-web-forms-layout.md)
    + [表單轉譯](dev/web/form-rendering.md)
    + [定義頁面順序](dev/web/defining-web-forms-page-sequencing.md)
    + [儲存網路表單答案](dev/web/web-forms-answers.md)
    + [發佈網路表單](dev/web/publishing-a-web-form.md)
    + [定義網路表單屬性](dev/web/defining-web-forms-properties.md)
    + [翻譯網路表單](dev/web/translating-a-web-form.md)
    + [使用實例：網路表單](dev/web/use-cases-web-forms.md)
  + 調查 {#surveys}
    + [開始使用意見調查](dev/surveys/about-surveys.md)
    + [建立調查的關鍵步驟](dev/surveys/getting-started-with-surveys.md)
    + [設計調查](dev/surveys/building-a-survey.md)
    + [管理答案](dev/surveys/managing-answers.md)
    + [發佈、追蹤及使用收集的資料](dev/surveys/publish-track-and-use-collected-data.md)
    + [設定調查](dev/surveys/configuring-surveys.md)
    + [使用實例：建立轉介表單](dev/surveys/use-case-creating-a-refer-a-friend-form.md)
    + [使用案例：針對線上調查的回答顯示報吿](dev/surveys/use-case-displaying-report-on-answers-to-an-online-survey.md)
+ 行銷活動 {#campaigns}
  + [開始使用行銷活動](start/campaigns.md)
  + [Campaign Orchestration檔案>](https://experienceleague.adobe.com/docs/campaign/automation/campaign-orchestration/set-up-campaigns.html?lang=zh-Hant)
+ 工作流程 {#workflows}
  + [開始使用工作流程](config/workflows.md)
  + [工作流程檔案>](https://experienceleague.adobe.com/docs/campaign/automation/workflows/introduction/about-workflows.html?lang=zh-Hant)
+ 優惠方案與互動 {#offers}
  + [開始使用即時互動](interaction/interaction.md)
  + [環境與架構](interaction/interaction-architecture.md)
  + [最佳實務](interaction/interaction-best-practices.md)
  + 組態設定 {#interaction-settings}
    + [建立運算子](interaction/interaction-operators.md)
    + [建立環境](interaction/interaction-env.md)
    + [建立預先定義的篩選器](interaction/interaction-predefined-filters.md)
    + [建立產品建議空間](interaction/interaction-offer-spaces.md)
  + [建立產品建議目錄](interaction/interaction-offer-catalog.md)
  + [建立產品建議](interaction/interaction-offer.md)
  + [傳送產品建議 (傳出)](interaction/interaction-send-offers.md)
  + 呈現產品建議 (傳入){#inbound}
    + [內容](interaction/interaction-present-offers.md)
    + [呼叫網頁中的產品建議](interaction/interaction-integration.md)
    + [管理匿名互動](interaction/anonymous-interactions.md)
  + 管理產品建議目錄 {#managing-an-offer-catalog}
    + [核准並啟用產品建議](interaction/approving-and-activating-an-offer.md)
    + [管理產品建議範本](interaction/managing-offer-templates.md)
    + [管理產品建議簡報](interaction/managing-offer-presentation.md)
  + 產品建議模擬 {#simulating-offers}
    + [關於產品建議模擬](interaction/about-offers-simulation.md)
    + [執行設定](interaction/execution-settings.md)
    + [模擬範圍](interaction/simulation-scope.md)
    + [模擬追蹤](interaction/simulation-tracking.md)
  + [報告和歷史記錄](interaction/interaction-tracking.md)
  + [使用案例](interaction/interaction-use-cases.md)
  + 使用案例範例 {#case-study}
    + [簡報規則](interaction/presentation-rules.md)
    + [傳入頻道上的產品建議](interaction/offers-on-an-inbound-channel.md)
    + [傳出頻道上的產品建議](interaction/offers-on-an-outbound-channel.md)
  + [進階設定](interaction/interaction-advanced-settings.md)
  + 進階參數 {#advanced-parameters}
    + [擴充功能範例](interaction/extension-example.md)
+ 查詢和資料 {#data}
  + 查詢資料庫 {#query}
    + [使用查詢編輯器](start/query-editor.md)
    + [設計查詢](start/design-queries.md)
    + [定義篩選條件](start/filter-conditions.md)
  + 匯入和匯出 {#import-export}
    + [匯入及匯出資料](platform/import-and-export-data.md)
    + [使用匯入和匯出助理](start/import.md)
    + [匯入範例](platform/import-operations-samples.md)
    + [監視作業執行](platform/monitoring-jobs-execution.md)
    + [壓縮及加密檔案](platform/compress-encrypt-files.md)
    + [SFTP伺服器最佳實務](platform/sftp-server-usage.md)
    + [匯入和匯出最佳實務](platform/import-export-best-practices.md)
+ 報告與追蹤 {#analytics}
  + 訊息追蹤 {#tracking}
    + [開始使用追蹤](send/tracking.md)
    + [設定追蹤的連結](send/tracked-links.md)
    + [設定 URL 追蹤選項](send/url-tracking.md)
    + [追蹤個人化連結](send/personalized-links.md)
    + [測試追蹤](send/testing-tracking.md)
    + [存取追蹤記錄](send/tracking-logs.md)
  + [行銷活動監控概觀](start/monitor.md)
  + [稽核軌跡](reporting/audit-trail.md)
  + 使用報告{#reports}
    + [開始使用報告](reporting/gs-reporting.md)
    + [報告的最佳實務](reporting/best-practices.md)
    + 建立多維度資料集{#cubes}
      + [開始使用多維度資料集](reporting/gs-cubes.md)
      + [建立多維度資料集](reporting/cube-indicators.md)
      + [利用多維度資料集來建立報告](reporting/cube-tables.md)
      + [自訂多維度資料集](reporting/customize-cubes.md)
    + 內建報告{#ac-reports}
      + [內建報告清單](reporting/built-in-reports.md)
      + [全域報告](reporting/global-reports.md)
      + [傳遞報告](reporting/delivery-reports.md)
      + [內建量度計算](reporting/metrics-calculation.md)
    + [自訂報告](reporting/custom-reports.md)
    + 分析群體 {#analyzing-populations}
      + [什麼是描述性分析](reporting/about-descriptive-analysis.md)
      + [建立您第一個描述性分析報告](reporting/using-the-descriptive-analysis-wizard.md)
      + [管理並設定您的分析報告](reporting/processing-a-report.md)
      + [分析報告使用案例](reporting/use-cases.md)
    + 建立新報吿 {#creating-new-reports}
      + [建立新報吿](reporting/creating-a-new-report.md)
      + [收集資料以進行分析](reporting/collecting-data-to-analyze.md)
      + [使用內容](reporting/using-the-context.md)
      + [建立表格](reporting/creating-a-table.md)
      + [建立圖表](reporting/creating-a-chart.md)
      + [元素版面](reporting/element-layout.md)
      + [定義條件式內容](reporting/defining-a-conditional-content.md)
      + [進階功能](reporting/advanced-functionalities.md)
      + [報吿屬性](reporting/properties-of-the-report.md)
      + [設定報告存取權](reporting/configuring-access-to-the-report.md)
      + [針對報吿的動作](reporting/actions-on-reports.md)
+ 整合 {#connect}
  + [連結 Campaign 與其他解決方案](connect/integration.md)
  + Campaign + Experience Platform {#ac-aep}
    + [共用及同步客群和輪廓屬性](connect/ac-aep.md)
    + [從 Campaign 登陸頁面更新 AEP 輪廓](connect/ac-aep-landing-pages.md)
  + [Campaign + Journey Optimizer](connect/ac-ajo.md)
  + [Campaign + Analytics](connect/ac-aa.md)
  + [Campaign + Experience Manager](connect/ac-aem.md)
  + [設定與Adobe Experience Manager的整合](integrations/configuring-the-integration.md)
  + [與Adobe CX Enterprise共用資產](integrations/sharing-assets-with-adobe-experience-cloud.md)
  + [設定Assets的存取權](integrations/configuring-access-to-assets.md)
  + [Campaign + Target](connect/ac-at.md)
  + [Campaign + Experience Cloud 觸發程式](connect/ac-triggers.md)
  + [設定管道](integrations/configuring-pipeline.md)
  + [設定自訂實施的事件](integrations/events.md)
  + [管道監視](integrations/pipeline-monitoring.md)
  + [管道疑難排解](integrations/pipeline-troubleshooting.md)
  + {hide-from-toc}[管線選項NmsPipeline_Config](integrations/nmspipeline-config.md)
  + [Campaign + Workfront](connect/ac-workfront.md)
  + [Campaign + X (Twitter)](connect/ac-tw.md)
  + [Campaign + 外部資料庫](connect/fda.md)
  + Campaign + 您的 CRM {#ac-crm}
    + [開始使用 CRM 連接器](connect/crm.md)
    + [使用 Campaign 及 SFDC](connect/ac-sfdc.md)
    + [使用 Campaign 及 Microsoft Dynamics](connect/ac-ms-dyn.md)
    + [同步資料](connect/crm-data-sync.md)
+ 管理與許可權 {#permissions}
  + [開始使用權限](start/gs-permissions.md)
  + [管理使用者權限](start/manage-permissions.md)
  + [新增資料夾權限](start/folder-permissions.md)
  + [控制面板](config/self-service.md)
+ 隱私權與安全性 {#privacy}
  + [管理隱私權請求](start/privacy.md)
  + [選擇退出個人資訊銷售 (CCPA)](start/privacy-ccpa.md)
  + [安全性方針](config/security.md)
  + [增強式安全性附加元件](config/enhanced-security.md)
+ 架構 {#architecture}
  + [全域原則](architecture/general-architecture.md)
  + [架構模型](architecture/architecture.md)
  + {hide-from-toc}[內建套件](architecture/built-in-packages.md)
  + {hide-from-toc}[行銷活動選項](architecture/campaign-options.md)
  + [Campaign FDA 部署](architecture/fda-deployment.md)
  + 企業 (FFDA) 部署 {#ffda}
    + [什麼是 Campaign FFDA？](architecture/enterprise-deployment.md)
    + [金鑰管理和唯一性](architecture/keys.md)
    + [新 API](architecture/new-apis.md)
    + [API 準備機制](architecture/staging.md)
    + [複製機制](architecture/replication.md)
+ 設定 {#config}
  + 實作 {#implement}
    + [實施步驟](start/implement.md)
    + [自訂您的執行個體](dev/customize.md)
    + [資料模型最佳實務](dev/datamodel-best-practices.md)
  + 設定 {#settings}
    + [使用者介面設定](config/ui-settings.md)
    + [管理資料夾和檢視](audiences/folders-and-views.md)
    + [使用分項清單](config/enumerations.md)
    + [交易型訊息設定](config/transactional-msg-settings.md)
    + {hide-from-toc}[將Campaign SDK與您的應用程式整合 — 已棄用的頁面](config/push-config.md)
    + [外部帳戶](config/external-accounts.md)
+ 開發人員資源 {#developer}
  + [Campaign 資料模型](dev/datamodel.md)
  + 結構描述和表單 {#schemas-forms}
    + [使用結構描述](dev/schemas.md)
    + [建立結構描述](dev/create-schema.md)
    + [擴充結構描述](dev/extend-schema.md)
    + [篩選結構](dev/filter-schema.md)
    + [方案結構](dev/schema-structure.md)
    + [資料庫對應](dev/database-mapping.md)
    + [金鑰管理](dev/database-keys.md)
    + [連結管理](dev/database-links.md)
    + [限制 PI 檢視](dev/restrict-pi-view.md)
    + [使用自訂收件者表格](dev/custom-recipient.md)
    + [結構描述特性](configuration/schema-characteristics.md)
    + [目標對應](configuration/target-mapping.md)
    + [設定介面](configuration/configuring-the-interface.md)
    + [種子地址](configuration/seed-addresses.md)
    + [建立篩選器](configuration/creating-filters.md)
    + [使用工作流程建立設定檔清單](configuration/creating-a-profile-list-with-a-workflow.md)
    + [管理工作流程](configuration/managing-workflows.md)
    + [管理報告](configuration/managing-reports.md)
    + [更新資料庫](dev/update-database-structure.md)
    + [輸入表單](dev/forms.md)
    + [編輯表單](configuration/editing-forms.md)
  + [使用資料套件](dev/packages.md)
  + [Campaign API](dev/api.md)
  + {hide-from-toc}[使用queryDef](dev/query-api.md)查詢資料庫
  + REST API {#apis}
    + [開始使用REST API](dev/api/get-started-apis.md)
    + [建議與限制](dev/api/limitations.md)
    + [何時使用REST API](dev/api/why-using-campaign-standard-apis.md)
    + [設定 API 存取](dev/api/setting-up-api-access.md)
    + 全域概念 {#global-concepts}
      + [基本概念](dev/api/must-read.md)
      + [端點](dev/api/endpoints.md)
      + [中繼資料機制](dev/api/metadata-mechanism.md)
      + [動詞](dev/api/verbs.md)
      + [其他操作](dev/api/sorting.md)
      + [自訂資源](dev/api/custom-resources.md)
    + [與自訂資源互動](dev/api/interacting-with-custom-resources.md)
    + 管理用戶檔案 {#managing-profiles}
      + [擷取輪廓](dev/api/retrieving-profiles.md)
      + [更新輪廓](dev/api/updating-profiles.md)
      + [建立輪廓](dev/api/creating-profiles-api.md)
    + 管理服務與訂閱 {#managing-services-and-subscriptions}
      + [建立服務](dev/api/creating-a-service.md)
      + [擷取訂閱](dev/api/retrieving-subscriptions.md)
      + [執行訂閱](dev/api/perform-subscriptions.md)
      + [刪除訂閱](dev/api/deleting-subscriptions.md)
    + [管理異動訊息](dev/api/managing-transactional-messages.md)
    + 管理工作流程 {#managing-workflows}
      + [控管工作流程](dev/api/controlling-a-workflow.md)
      + [觸發訊號活動](dev/api/triggering-a-signal-activity.md)
+ API檔案 {#api-documentation}
  + [Campaign API檔案>](https://experienceleague.adobe.com/en/docs/campaign/campaign-api/home)
+ 額外資源 {#resources}
  + [Campaign技術說明>](https://experienceleague.adobe.com/zh-hant/docs/campaign/technotes-ac/technotes-home)
  + [Campaign網頁使用者介面檔案>](https://experienceleague.adobe.com/tw/docs/campaign-web/v8/campaign-web-home)

