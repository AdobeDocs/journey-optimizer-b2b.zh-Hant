---
title: Select體驗事件和欄位
description: Select Experience Platform事件和欄位，用於根據客戶行為在歷程中觸發即時決策。
feature: Setup, Integrations
role: Admin
solution: Journey Optimizer B2B Edition, Experience Platform
exl-id: a7696d03-f4c4-4f64-8ef2-b15e59b59770
autotag-review: 2026-03-27T22:58:08.848Z
TQID: 'https://experienceleague.adobe.com/vmRXmmc19LjpJf6EQ0BipW8oXn5GdKT3r-boHLd-XmQ'
product_v2:
  - id: aacce07f-424e-489e-8d02-a4fb2f4211bd
    internal-label: Journey Optimizer B2B Edition
  - id: edbd1a0e-46c8-49da-8c10-dba9ec80bba9
    internal-label: Experience Platform
feature_v2:
  - id: c8f3fb27-3167-48ac-a66a-fa4bc3f58dda
    internal-label: Integrations
  - id: d6e625c1-468f-4d73-9f32-fd1edb87f96b
    internal-label: Administration
subfeature_v2:
  - id: f6df9def-cdf7-4728-9ec8-3f65716828c7
    internal-label: Setup
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 1d739148fbf05e510451628fe49892c016211d1b
workflow-type: tm+mt
source-wordcount: '1650'
ht-degree: 12%
---
# Select體驗事件和欄位

管理員可以在體驗事件聯合結構描述中，選取特定的Adobe Experience Platform (AEP) [體驗事件](https://experienceleague.adobe.com/zh-hant/docs/experience-platform/xdm/classes/experienceevent){target="_blank"}及其相關欄位。 選取後，使用者可以設定決策規則來監聽這些Experience事件，以根據近乎即時的事件資料啟用動態且鎖定的行銷活動動作。

![影片](../../assets/do-not-localize/icon-video.svg){width="30"}[觀看概觀影片](#overview-video)
>[!PREREQUISITES]
>
>在Journey Optimizer B2B Edition中使用體驗事件和欄位需要啟用設定檔的體驗事件結構。 如需詳細資訊，請參閱Experience Platform教學課程中的[啟用即時客戶設定檔](https://experienceleague.adobe.com/zh-hant/docs/platform-learn/getting-started-for-data-architects-and-data-engineers/enable-profiles){target="_blank"}。

在歷程中使用AEP體驗事件有兩個步驟：

1. 管理員[在Journey Optimizer B2B Edition設定中新增AEP Experience事件和欄位](#add-an-event)。

1. 在歷程中，行銷人員會以兩種方式之一使用已設定的事件：

   * 新增&#x200B;_接聽事件_&#x200B;節點，[選取體驗事件](../journeys/listen-for-event-nodes.md#experience-events-account-people)以根據歷程期間的即時事件活動觸發歷程進展。
   * 新增&#x200B;_依人員_&#x200B;節點分割的路徑，並在&#x200B;**[!UICONTROL 事件歷史記錄]**&#x200B;資料夾的事件[&#128279;](../journeys/split-merge-paths-nodes.md#experience-event-history-filtering)上設定篩選的路徑。

>[!BEGINSHADEBOX]

## 指引和限制 {#guidelines-and-limitations}

選取符合組織目標的事件時，請考量下列事項：

* 您最多可以選取50個事件，每個事件最多可選取100個欄位。

* 歷程可以聆聽使用Experience Platform串流功能（例如Web SDK或HTTP API）擷取的體驗事件。

* 當事件存在於Journey Optimizer B2B Edition資料庫中時，歷史體驗事件資料會開始累積個人資料。 對於首次設定事件型別時已存在的人員，回填會在設定時開始。 對於新的人員，累積會在第一次新增人員時開始（無法回溯取得其先前的歷史記錄）。

* 目前累計的事件歷程記錄沒有刪除機制。 長期保留原則可能會有所變更。

* 當您使用體驗事件並發佈歷程時，可以新增更多欄位，但無法移除先前選取的欄位。

* 您可在多個歷程中參考體驗事件，或是在相同歷程中多次使用它。

>[!NOTE]
>
>為&#x200B;_[!UICONTROL Standard]_、_[!UICONTROL Relational]_&#x200B;或&#x200B;_[!UICONTROL Events]_&#x200B;選取XDM欄位時，僅支援純量資料型別。 不允許陣列、對應和物件。 如需支援的資料型別及其值限制，請參閱[支援的欄位型別和限制](./xdm-field-management.md#field-types-limits)。

>[!ENDSHADEBOX]

## 管理體驗事件 {#manage-experience-events}

1. 在左側導覽列中，選擇&#x200B;**[!UICONTROL 管理]** > **[!UICONTROL 組態]**。

1. 按一下中繼面板上的&#x200B;**[!UICONTROL XDM組態]**，然後按一下&#x200B;**[!UICONTROL 事件]**&#x200B;索引標籤以顯示可用事件的清單。

   ![存取選取的體驗事件](./assets/configurations-xdm-classes-events.png){width="800" zoomable="yes"}

   清單會根據&#x200B;_[!UICONTROL 上次更新]_&#x200B;欄顯示，最近更新的事件預設會顯示在頂端。

   從此頁面，您可以[選取](#add-an-event)和[編輯](#edit-an-event)事件，以用於歷程。

   若要存取所選事件的詳細資訊，請按一下事件名稱。

### 篩選事件清單 {#filter-the-event-list}

在&#x200B;_[!UICONTROL 搜尋]_&#x200B;欄位中輸入文字，以篩選顯示的事件以符合事件名稱。

![依名稱篩選選取的事件清單](./assets/configurations-xdm-classes-events-search.png){width="600" zoomable="yes"}

### 新增事件 {#add-an-event}

若要讓體驗事件可供歷程中的&#x200B;_接聽事件_&#x200B;節點使用，請選取事件和支援的欄位。

1. 按一下右上角的&#x200B;**[!UICONTROL Select體驗事件]**。

   此時會顯示事件詳細資訊頁面。 您可以在此頁面選擇事件型別和欄位。

   新事件的![事件詳細資料](./assets/configurations-xdm-classes-events-select-new.png){width="700" zoomable="yes"}

1. 選擇事件型別。

   * 按一下&#x200B;**[!UICONTROL Select事件型別]**。

   * 在對話方塊中，選擇事件型別。

     使用&#x200B;_[!UICONTROL 搜尋]_&#x200B;欄位，依名稱篩選顯示的清單。 使用&#x200B;**[!UICONTROL 僅顯示選取的欄位]**&#x200B;滑桿來檢閱目前的選取專案。

     ![Select事件型別對話方塊](./assets/configurations-xdm-classes-select-event-type-dialog.png){width="450" zoomable="yes"}

   * 按一下&#x200B;**[!UICONTROL Select]**。

1. 為事件型別選擇一或多個欄位。

   * 按一下&#x200B;**[!UICONTROL Select欄位]**。

   * 在對話方塊中，選取要用來作為相符事件限制條件的欄位。

     使用&#x200B;_[!UICONTROL 搜尋]_&#x200B;欄位，依名稱篩選顯示的清單。 使用&#x200B;**[!UICONTROL 僅顯示選取的欄位]**&#x200B;滑桿來檢閱目前的選取專案。

     ![Select欄位對話方塊](./assets/configurations-xdm-classes-select-fields-dialog.png){width="450" zoomable="yes"}

   * 按一下&#x200B;**[!UICONTROL Select]**。

1. 在事件詳細資訊頁面中，按一下&#x200B;**[!UICONTROL 儲存]**。

_[!UICONTROL 事件]_&#x200B;索引標籤上的清單會顯示已儲存的事件。

### 編輯事件 {#edit-an-event}

若要變更欄位，請編輯事件詳細資訊。

1. 按一下事件名稱，或按一下&#x200B;_更多功能表_ ( **...** )圖示並選擇&#x200B;**[!UICONTROL 編輯]**。

   ![按一下[更多]功能表圖示](./assets/configurations-xdm-classes-events-more-menu.png){width="500" zoomable="yes"}

1. 按一下&#x200B;**[!UICONTROL 編輯欄位]**&#x200B;以開啟&#x200B;_[!UICONTROL Select欄位]_&#x200B;對話方塊並新增更多欄位。

   您無法移除在使用此事件的歷程發佈後先前選取的欄位。

1. 按一下&#x200B;**[!UICONTROL Select]**&#x200B;儲存您的選擇。

### 移除事件 {#remove-an-event}

若要防止在歷程中的&#x200B;_接聽事件_&#x200B;節點中使用體驗事件，請移除該事件。 如果處於&#x200B;_已排程_、_即時_&#x200B;或&#x200B;_已完成_&#x200B;狀態的歷程使用事件，則無法移除該事件。

1. 按一下事件名稱旁的&#x200B;_更多功能表_ ( **...** )圖示，然後選擇&#x200B;**[!UICONTROL 移除]**。

1. 在確認對話方塊中，按一下&#x200B;**[!UICONTROL 移除]**。

   ![確認事件移除](./assets/configurations-xdm-events-remove.png){width="500" zoomable="yes"}

## 事件和欄位 {#events-and-fields}

針對[!DNL Journey Optimizer B2B Edition]，某些人員層級活動會擷取為[!DNL Experience Platform]個體驗事件。 這些事件儲存在使用XDM體驗事件結構描述並包含歷程特定欄位群組的系統資料集中。 您可以在[!UICONTROL Journey Optimizer B2B Edition]中使用這些事件，就像任何其他體驗事件一樣。

每個事件會顯示定義的一組欄位，可用於歷程&#x200B;_接聽事件_&#x200B;節點（根據事件進行決策）。 若要決定要在這些歷程節點中使用的事件和欄位，請檢閱可用的事件型別及其欄位：

### 電子郵件已傳送 {#email-sent}

此事件會追蹤何時將行銷電子郵件傳送給個人。

事件型別： `directMarketing.emailSent`

+++欄位

| 顯示名稱 | 路徑 |
| ------------ | ---- |
| 識別碼 | `_id` |
| 事件類型 | `eventType` |
| 時間戳記 | `timestamp` |
| 人員 ID | `personID` |
| 個人來源識別碼 | `personKey.sourceID` |
| 個人來源型別 | `personKey.sourceType` |
| 個人來源例項ID | `personKey.sourceInstanceID` |
| 個人來源金鑰 | `personKey.sourceKey` |
| 電子郵件來源ID | `directMarketing.emailSent.mailingKey.sourceID` |
| 電子郵件來源型別 | `directMarketing.emailSent.mailingKey.sourceType` |
| 電子郵件來源執行個體ID | `directMarketing.emailSent.mailingKey.sourceInstanceID` |
| 電子郵件來源金鑰 | `directMarketing.emailSent.mailingKey.sourceKey` |
| 郵寄名稱 | `directMarketing.emailSent.mailingName` |
| 歷程 ID | `_experience.journeyOrchestration.stepEvents.journeyID` |
| 節點ID | `_experience.journeyOrchestration.stepEvents.nodeID` |

+++

### 電子郵件已傳遞 {#email-delivered}

此事件會追蹤電子郵件何時成功傳遞至個人的電子郵件服務。

事件型別： `directMarketing.emailDelivered`

+++欄位

| 顯示名稱 | 路徑 |
| ------------ | ---- |
| 識別碼 | `_id` |
| 事件類型 | `eventType` |
| 時間戳記 | `timestamp` |
| 人員 ID | `personID` |
| 個人來源識別碼 | `personKey.sourceID` |
| 個人來源型別 | `personKey.sourceType` |
| 個人來源例項ID | `personKey.sourceInstanceID` |
| 個人來源金鑰 | `personKey.sourceKey` |
| 郵寄來源ID | `directMarketing.mailingKey.sourceID` |
| 郵寄來源型別 | `directMarketing.mailingKey.sourceType` |
| 郵寄來源執行個體ID | `directMarketing.mailingKey.sourceInstanceID` |
| 郵寄來源金鑰 | `directMarketing.mailingKey.sourceKey` |
| 郵寄名稱 | `directMarketing.mailingName` |
| 歷程 ID | `_experience.journeyOrchestration.stepEvents.journeyID` |
| 節點ID | `_experience.journeyOrchestration.stepEvents.nodeID` |

+++

### 電子郵件已開啟 {#email-opened}

此事件會追蹤使用者何時開啟行銷電子郵件。

事件型別： `directMarketing.emailOpened`

+++欄位

| 顯示名稱 | 路徑 |
| ------------ | ---- |
| 識別碼 | `_id` |
| 事件類型 | `eventType` |
| 時間戳記 | `timestamp` |
| 人員 ID | `personID` |
| 個人來源識別碼 | `personKey.sourceID` |
| 個人來源型別 | `personKey.sourceType` |
| 個人來源例項ID | `personKey.sourceInstanceID` |
| 個人來源金鑰 | `personKey.sourceKey` |
| 郵寄來源ID | `directMarketing.mailingKey.sourceID` |
| 郵寄來源型別 | `directMarketing.mailingKey.sourceType` |
| 郵寄來源執行個體ID | `directMarketing.mailingKey.sourceInstanceID` |
| 郵寄來源金鑰 | `directMarketing.mailingKey.sourceKey` |
| 郵寄名稱 | `directMarketing.mailingName` |
| 是行動裝置 | `device.isMobileDevice` |
| 裝置型號 | `device.model` |
| 使用者代理 | `environment.browserDetails.userAgent` |
| 作業系統 | `environment.operatingSystem` |
| 歷程 ID | `_experience.journeyOrchestration.stepEvents.journeyID` |
| 節點ID | `_experience.journeyOrchestration.stepEvents.nodeID` |

+++

### 電子郵件已點按 {#email-clicked}

此事件會追蹤使用者何時點按行銷電子郵件中的連結。

事件型別： `directMarketing.emailClicked`

+++欄位

| 顯示名稱 | 路徑 |
| ------------ | ---- |
| 識別碼 | `_id` |
| 事件類型 | `eventType` |
| 時間戳記 | `timestamp` |
| 人員 ID | `personID` |
| 個人來源識別碼 | `personKey.sourceID` |
| 個人來源型別 | `personKey.sourceType` |
| 個人來源例項ID | `personKey.sourceInstanceID` |
| 個人來源金鑰 | `personKey.sourceKey` |
| 郵寄來源ID | `directMarketing.mailingKey.sourceID` |
| 郵寄來源型別 | `directMarketing.mailingKey.sourceType` |
| 郵寄來源執行個體ID | `directMarketing.mailingKey.sourceInstanceID` |
| 郵寄來源金鑰 | `directMarketing.mailingKey.sourceKey` |
| 郵寄名稱 | `directMarketing.mailingName` |
| 連結Url | `directMarketing.linkURL` |
| 是行動裝置 | `device.isMobileDevice` |
| 模型 | `device.model` |
| 使用者代理 | `environment.browserDetails.userAgent` |
| 作業系統 | `environment.operatingSystem` |
| 歷程 ID | `_experience.journeyOrchestration.stepEvents.journeyID` |
| 節點ID | `_experience.journeyOrchestration.stepEvents.nodeID` |

+++

### 電子郵件已退回 {#email-bounced}

此事件會追蹤傳送給個人的電子郵件何時退回。

事件型別： `directMarketing.emailBounced`

+++欄位

| 顯示名稱 | 路徑 |
| ------------ | ---- |
| 識別碼 | `_id` |
| 事件類型 | `eventType` |
| 時間戳記 | `timestamp` |
| 人員 ID | `personID` |
| 個人來源識別碼 | `personKey.sourceID` |
| 個人來源型別 | `personKey.sourceType` |
| 個人來源例項ID | `personKey.sourceInstanceID` |
| 個人來源金鑰 | `personKey.sourceKey` |
| 郵寄來源ID | `directMarketing.mailingKey.sourceID` |
| 郵寄來源型別 | `directMarketing.mailingKey.sourceType` |
| 郵寄來源執行個體ID | `directMarketing.mailingKey.sourceInstanceID` |
| 郵寄來源金鑰 | `directMarketing.mailingKey.sourceKey` |
| 郵寄名稱 | `directMarketing.mailingName` |
| 電子郵件 | `directMarketing.email` |
| 電子郵件退回代碼 | `directMarketing.emailBouncedCode` |
| 電子郵件退回細節 | `directMarketing.emailBouncedDetails` |
| 歷程 ID | `_experience.journeyOrchestration.stepEvents.journeyID` |
| 節點ID | `_experience.journeyOrchestration.stepEvents.nodeID` |

+++

### 電子郵件已退回 (暫時性) {#email-bounced-soft}

此事件會追蹤傳送給個人的電子郵件何時軟跳出。

事件型別： `directMarketing.emailBouncedSoft`

+++欄位

| 顯示名稱 | 路徑 |
| ------------ | ---- |
| 識別碼 | `_id` |
| 事件類型 | `eventType` |
| 時間戳記 | `timestamp` |
| 人員 ID | `personID` |
| 個人來源識別碼 | `personKey.sourceID` |
| 個人來源型別 | `personKey.sourceType` |
| 個人來源例項ID | `personKey.sourceInstanceID` |
| 個人來源金鑰 | `personKey.sourceKey` |
| 郵寄來源ID | `directMarketing.mailingKey.sourceID` |
| 郵寄來源型別 | `directMarketing.mailingKey.sourceType` |
| 郵寄來源執行個體ID | `directMarketing.mailingKey.sourceInstanceID` |
| 郵寄來源金鑰 | `directMarketing.mailingKey.sourceKey` |
| 郵寄名稱 | `directMarketing.mailingName` |
| 電子郵件 | `directMarketing.email` |
| 電子郵件退回代碼 | `directMarketing.emailBouncedCode` |
| 電子郵件退回細節 | `directMarketing.emailBouncedDetails` |
| 歷程 ID | `_experience.journeyOrchestration.stepEvents.journeyID` |
| 節點ID | `_experience.journeyOrchestration.stepEvents.nodeID` |

+++

### 電子郵件已取消訂閱 {#email-unsubscribed}

此事件會追蹤個人何時取消訂閱行銷電子郵件。

事件型別： `directMarketing.emailUnsubscribed`

+++欄位

| 顯示名稱 | 路徑 |
| ------------ | ---- |
| 識別碼 | `_id` |
| 事件類型 | `eventType` |
| 時間戳記 | `timestamp` |
| 人員 ID | `personID` |
| 個人來源識別碼 | `personKey.sourceID` |
| 個人來源型別 | `personKey.sourceType` |
| 個人來源例項ID | `personKey.sourceInstanceID` |
| 個人來源金鑰 | `personKey.sourceKey` |
| 郵寄來源ID | `directMarketing.mailingKey.sourceID` |
| 郵寄來源型別 | `directMarketing.mailingKey.sourceType` |
| 郵寄來源執行個體ID | `directMarketing.mailingKey.sourceInstanceID` |
| 郵寄來源金鑰 | `directMarketing.mailingKey.sourceKey` |
| 郵寄名稱 | `directMarketing.mailingName` |
| 歷程 ID | `_experience.journeyOrchestration.stepEvents.journeyID` |
| 節點ID | `_experience.journeyOrchestration.stepEvents.nodeID` |

+++

### 造訪網頁 {#visit-web-page}

此事件型別是將點選標示為頁面檢視的標準方法。

事件型別： `web.webpagedetails.pageViews`

+++欄位

| 顯示名稱 | 路徑 |
| ------------ | ---- |
| 識別碼 | `_id` |
| 事件類型 | `eventType` |
| 時間戳記 | `timestamp` |
| 人員 ID | `personID` |
| 個人來源識別碼 | `personKey.sourceID` |
| 個人來源型別 | `personKey.sourceType` |
| 個人來源例項ID | `personKey.sourceInstanceID` |
| 個人來源金鑰 | `personKey.sourceKey` |
| 網頁來源ID | `web.webPageDetails.webPageKey.sourceID` |
| 網頁來源型別 | `web.webPageDetails.webPageKey.sourceType` |
| 網頁來源例項ID | `web.webPageDetails.webPageKey.sourceInstanceID` |
| 網頁來源金鑰 | `web.webPageDetails.webPageKey.sourceKey` |
| 網頁名稱 | `web.webPageDetails.name` |
| 網頁URL | `web.webPageDetails.URL` |
| 網頁查詢引數 | `web.webPageDetails.queryParameters` |
| 網頁ID | `web.webPageDetails.webPageID` |
| 使用者代理 | `environment.browserDetails.userAgent` |
| 反向連結URL | `web.webReferrer.URL` |

+++

### 表單已填寫 {#form-filled-out}

此事件會追蹤某人何時在網頁上填寫表單。

事件型別： `web.formFilledOut`

+++欄位

| 顯示名稱 | 路徑 |
| ------------ | ---- |
| 識別碼 | `_id` |
| 事件類型 | `eventType` |
| 時間戳記 | `timestamp` |
| 人員 ID | `personID` |
| 個人來源識別碼 | `personKey.sourceID` |
| 個人來源型別 | `personKey.sourceType` |
| 個人來源例項ID | `personKey.sourceInstanceID` |
| 個人來源金鑰 | `personKey.sourceKey` |
| 網頁表單來源ID | `web.fillOutForm.webFormKey.sourceID` |
| 網頁表單來源型別 | `web.fillOutForm.webFormKey.sourceType` |
| 網頁表單來源執行個體ID | `web.fillOutForm.webFormKey.sourceInstanceID` |
| 網頁表單來源金鑰 | `web.fillOutForm.webFormKey.sourceKey` |
| 網頁表單ID | `web.fillOutForm.webFormID` |
| 網頁表單名稱 | `web.fillOutForm.webFormName` |
| 網頁查詢引數 | `web.webPageDetails.queryParameters` |
| 網頁ID | `web.webPageDetails.webPageID` |
| 使用者代理 | `environment.browserDetails.userAgent` |
| 反向連結URL | `web.webReferrer.URL` |

+++

### 網頁連結已點按 {#web-link-clicked}

事件代表Web SDK已自動記錄連結點選。

事件型別： `web.webinteraction.linkClicks`

+++欄位

| 顯示名稱 | 路徑 |
| ------------ | ---- |
| 識別碼 | `_id` |
| 事件類型 | `eventType` |
| 時間戳記 | `timestamp` |
| 人員 ID | `personID` |
| 個人來源識別碼 | `personKey.sourceID` |
| 個人來源型別 | `personKey.sourceType` |
| 個人來源例項ID | `personKey.sourceInstanceID` |
| 個人來源金鑰 | `personKey.sourceKey` |
| 網路互動來源ID | `web.webInteraction.webInteractionKey.sourceID` |
| 網路互動來源型別 | `web.webInteraction.webInteractionKey.sourceType` |
| 網路互動來源執行個體ID | `web.webInteraction.webInteractionKey.sourceInstanceID` |
| 網路互動來源金鑰 | `web.webInteraction.webInteractionKey.sourceKey` |
| 網頁互動連結識別碼 | `web.webInteraction.linkID` |
| 網頁互動連結URL | `web.webInteraction.linkURL` |
| 網頁查詢引數 | `web.webPageDetails.queryParameters` |
| 網頁ID | `web.webPageDetails.webPageID` |
| 使用者代理 | `environment.browserDetails.userAgent` |
| 反向連結URL | `web.webReferrer.URL` |

+++

### 有趣的時刻 {#interesting-moment}

此事件會追蹤何時為個人錄製有趣的時刻。

事件型別： `leadOperation.interestingMoment`

+++欄位

| 顯示名稱 | 路徑 |
| ------------ | ---- |
| 識別碼 | `_id` |
| 事件類型 | `eventType` |
| 時間戳記 | `timestamp` |
| 人員 ID | `personID` |
| 個人來源識別碼 | `personKey.sourceID` |
| 個人來源型別 | `personKey.sourceType` |
| 個人來源例項ID | `personKey.sourceInstanceID` |
| 個人來源金鑰 | `personKey.sourceKey` |
| 時刻日期 | `leadOperation.interestingMoment.date` |
| 時刻說明 | `leadOperation.interestingMoment.description` |
| 時刻來源 | `leadOperation.interestingMoment.source` |
| 時刻型別 | `leadOperation.interestingMoment.type` |
| 歷程 ID | `_experience.journeyOrchestration.stepEvents.journeyID` |
| 節點ID | `_experience.journeyOrchestration.stepEvents.nodeID` |

+++

## 概觀影片

>[!VIDEO](https://video.tv.adobe.com/v/3448694/?captions=chi_hant&learn=on)
