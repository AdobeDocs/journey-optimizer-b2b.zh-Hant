---
title: 採取動作
description: 設定帳戶和人員動作的動作節點 — 傳送電子郵件、更新購買群組、變更分數，以及在Journey Optimizer B2B Edition中與Marketo Engage整合。
feature: Account Journeys
role: User
exl-id: 167cb627-96ee-42a8-8657-bb8040bb4bfe
autotag-review: '2026-04-29T23:21:59.633Z'
product_v2:
  - id: aacce07f-424e-489e-8d02-a4fb2f4211bd
    internal-label: Journey Optimizer B2B Edition
feature_v2:
  - id: a4b836d9-ffdd-4df3-a62a-f78b830cf059
    internal-label: Journeys
subfeature_v2:
  - id: af7eab5e-3580-4254-9f56-3c20b4f6ef42
    internal-label: Journey Actions
  - id: c31bc6c7-76bc-467b-80c0-7315a4e3f6be
    internal-label: Account Journeys
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: d00e9f03-e50b-4162-b143-0c0817c937c2
    internal-label: Customer journeys
source-git-commit: d713d57bddf2ac6f8cf7e7a7d163281f607d729c
workflow-type: tm+mt
source-wordcount: '2358'
ht-degree: 3%
---
# 採取動作

若要執行動作，例如傳送電子郵件、變更分數或指派給購買群組，請在您的歷程中新增&#x200B;_[!UICONTROL 採取動作]_&#x200B;節點。 動作通常是您因某種觸發器（例如事件或之前的動作）而想要發生的動作。

![影片](../../assets/do-not-localize/icon-video.svg){width="30"} [觀看概觀影片](#overview-video)

## 帳戶動作 {#account-actions}

在帳戶歷程中，當您想要將變更套用至節點路徑上屬於帳戶的所有人員時，請使用對帳戶的動作。

### 動作和限制 {#account-action-constraints}

| 動作 | 限制 |
| ------ | ----------- |
| [!UICONTROL 帳戶有趣的時刻] | 型別（電子郵件、里程碑或網頁）<br/>說明（選擇性） |
| [!UICONTROL 啟用到目的地] | 選取目的地 |
| [!UICONTROL 新增帳戶至（其他）歷程] | Select即時帳戶歷程 |
| [!UICONTROL 新增至帳戶清單] | 選取上線的靜態帳戶清單 |
| 從目的地[!UICONTROL 停用] | Select現有的虛擬對象<br/>Select目的地 |
| [!UICONTROL 從歷程移除帳戶] | Select即時帳戶歷程 |
| [!UICONTROL 從帳戶清單移除] | Select即時靜態帳戶清單 |
| [!UICONTROL 更新帳戶設定檔] | Select屬性<br/>新值 |
| [!UICONTROL 更新購買群組階段] | Select解決方案興趣<br/>Select購買團體階段 |
| [!UICONTROL 更新購買群組狀態] | Select解決方案興趣<br/>狀態（必要，最多50個字元） |

>[!NOTE]
>
>2025.10版已棄用&#x200B;_[!UICONTROL 帳戶變更資料值]_&#x200B;動作。 _[!UICONTROL 更新帳戶設定檔]_&#x200B;取代了Journey Optimizer B2B Edition中的此動作。<br/>
>
>管理員可以更新&#x200B;_[!UICONTROL XDM設定]_ > _[!UICONTROL 標準類別]_&#x200B;中的欄位，以設定XDM商業帳戶的可用屬性。 如需詳細資訊，請參閱[標準結構描述](../admin/xdm-field-management.md#standard-schemas)。

### 新增以帳戶為基礎的動作

1. 導覽至歷程圖。

1. 按一下路徑上的加號( **+** )圖示，然後選擇&#x200B;**[!UICONTROL 執行動作]**。

   ![新增歷程節點 — 採取動作](./assets/add-node-action.png){width="400"}

1. 在右側的節點屬性中，選擇動作的&#x200B;**[!UICONTROL 帳戶]**。

1. Select清單中的動作，並設定該動作的任何值。

   ![歷程節點 — 對帳戶採取動作](./assets/node-take-action-account.png){width="700" zoomable="yes"}

>[!BEGINSHADEBOX]

### 從目的地啟用或停用 {#activate-deactivate-destination}

使用&#x200B;_對目的地啟用_&#x200B;動作，直接從您的歷程對Experience Platform目的地啟用帳戶。 此動作可讓您根據購買群組篩選器、參與分數和其他條件，將合格帳戶推送至支援目的地上的相符受眾。

您可以將此動作與相同歷程中稍後的&#x200B;_從目的地_&#x200B;停用動作配對，以便在帳戶轉換或不再符合資格後停止鎖定帳戶。

>[!NOTE]
>
>從2025.10版開始，**_LinkedIn_**&#x200B;是第一個支援的目的地型別。 針對LinkedIn目的地使用動作，可消除多系統移交並減少延遲，進而簡化行銷活動的執行作業。 例如，身為行銷人員，您可以在關鍵購買角色遺失時，自動對LinkedIn啟用高意圖帳戶以重新進行目標定位，或根據閒置篩選器重新與休眠帳戶互動。
>
>如需在LinkedIn目的地使用帳戶相符對象的詳細資訊，請參閱[LinkedIn帳戶相符對象](../data/linkedin-account-matched-audiences.md)。

新增啟動至目的地節點(_T):_

1. 在歷程畫布中選取&#x200B;_執行動作_&#x200B;節點後，將帳戶&#x200B;**上的**&#x200B;動作設定為&#x200B;**[!UICONTROL 啟用到目的地]**。

1. 按一下&#x200B;**[!UICONTROL Select目的地]**。

   ![歷程節點 — 對帳戶採取動作 — 啟用到目的地](./assets/node-activate-destination-select-destination.png){width="600" zoomable="yes"}

1. 在對話方塊中，選取設定的LinkedIn目的地，然後按一下&#x200B;**[!UICONTROL 儲存]**。

   ![歷程節點 — 對帳戶採取動作 — 啟用到目的地 — 選取目的地對話方塊](./assets/node-activate-destination-select-destination-dialog.png){width="700" zoomable="yes"}

1. 輸入用來識別目的地中已啟動對象的&#x200B;**[!UICONTROL 對象名稱]**。

   ![歷程節點 — 對帳戶採取動作 — 啟用到目的地 — 完成的設定](./assets/node-activate-destination-settings.png){width="550" zoomable="yes"}

新增從目的地節點&#x200B;:_停用的(_T)

1. 在歷程畫布中選取&#x200B;_執行動作_&#x200B;節點後，將帳戶&#x200B;**上的**&#x200B;動作設定為&#x200B;**[!UICONTROL 從目的地]**&#x200B;停用。

   ![歷程節點 — 對帳戶採取動作 — 從目的地功能表停用](./assets/node-deactivate-destination-menu.png){width="500" zoomable="yes"}

1. 在&#x200B;**[!UICONTROL 虛擬對象]**&#x200B;底下，按一下&#x200B;**[!UICONTROL Select現有的虛擬對象]**，然後選擇您要從目的地移除其帳戶的虛擬對象。

1. 在「**[!UICONTROL 從目的地]**&#x200B;停用」底下，按一下「**[!UICONTROL Select目的地]**」，然後選擇要從中移除帳戶的目的地。

   在您設定&#x200B;_從目的地_&#x200B;節點停用後，它會顯示選取的虛擬對象和目的地。

>[!ENDSHADEBOX]

## 人員動作 {#people-actions}

在帳戶或個人歷程中，當您想要將變更套用至節點路徑上的所有人員時，對人員使用動作。 對於帳戶歷程，您可以在&#x200B;_依人員分割路徑_&#x200B;或&#x200B;_依帳戶分割路徑_&#x200B;節點內使用此節點型別。

### 動作和限制 {#people-action-constraints}

| 內容 | 動作 | 歷程型別 | 限制 |
| ------- | ------ | ------------ | ----------- |
| [Journey Optimizer B2B](#journey-optimizer-b2b-actions) | [!UICONTROL 將人員新增至（其他）歷程] | <li>帳戶歷程（對人員的動作） <li>人員歷程 | <li>選取上線的人員歷程 |
| | [!UICONTROL 新增至外部客戶對象] | <li>帳戶歷程 <li>人員歷程 | <li>選取外部客戶客群 |
| | [!UICONTROL 新增至人員清單] | <li>帳戶歷程（對人員的動作） <li>人員歷程 | <li>Select靜態人員清單 |
| | [!UICONTROL 指派給購買群組] | <li>帳戶歷程 | <li>選取解決方案興趣 <li>選取角色 |
| | [!UICONTROL 個人有趣的時刻] | <li>帳戶歷程 <li>人員歷程 | <li>類型 <li>說明 |
| | [!UICONTROL 個人化網頁體驗] (Beta) | <li>帳戶歷程 | <li>建立/編輯網站體驗 |
| | [!UICONTROL 從購買群組中移除] | <li>帳戶歷程 | <li>選取解決方案興趣 |
| | [!UICONTROL 從人員清單移除] | <li>帳戶歷程（對人員的動作） <li>人員歷程 | <li>Select靜態人員清單 |
| | [!UICONTROL 從歷程移除人員] | <li>人員歷程 | <li>選取人員歷程 |
| | [!UICONTROL 傳送電子郵件] | <li>帳戶歷程 <li>人員歷程 | <li>建立電子郵件 <li>傳送時間最佳化（選用，僅限個人歷程） |
| | [!UICONTROL 傳送簡訊] | <li>帳戶歷程 | <li>建立簡訊 |
| | [!UICONTROL 傳送WhatsApp] | <li>帳戶歷程 | <li>建立WhatsApp訊息 |
| | [!UICONTROL 更新個人設定檔] | <li>帳戶歷程 <li>人員歷程 | <li>Select個人屬性 <li>設定新值 |
| [Marketo Engage](#marketo-engage-actions) | [!UICONTROL 新增至Marketo要求行銷活動] | <li>帳戶歷程 <li>人員歷程 | <li>選取 Marketo Engage 工作區 <li>Select請求行銷活動 |
| | [!UICONTROL 新增至Marketo清單] | <li>帳戶歷程 <li>人員歷程 | <li>外部Marketo連線的名稱 <li>清單名稱 |
| | [!UICONTROL 從Marketo清單移除] | <li>帳戶歷程 <li>人員歷程 | <li>外部Marketo連線的名稱 <li>清單名稱 |

### 新增以人物為基礎的動作

1. 導覽至歷程圖。

1. 按一下路徑上的加號( **+** )圖示，然後選擇&#x200B;**[!UICONTROL 執行動作]**。

1. （_僅帳戶歷程_）在右側的節點屬性中，為動作內容選擇&#x200B;**[!UICONTROL 人員]**。

1. Select清單中的動作，並設定該動作的任何值。

   ![歷程節點 — 對人員採取動作](./assets/node-take-action-people.png){width="700" zoomable="yes"}

### Journey Optimizer B2B動作

Journey Optimizer B2B以人物為基礎的動作，專門設計用於透過已設定的管道管理通訊，以及管理購買群組與帳戶中的人物分類。 當具有人員設定檔的合格帳戶到達節點時，歷程會套用動作。

+++[!UICONTROL 將人員新增至（其他）歷程]

使用此動作將個人設定檔新增到即時個人歷程。 當人員進入動作節點時，系統會將他們新增為指定人員歷程的對象成員。

使用&#x200B;**[!UICONTROL Select即時個人歷程]**&#x200B;選擇器來指定您要將個人設定檔新增到的個人歷程。 您可以在欄位中輸入文字以篩選清單。

![採取動作 — 將人員新增到（其他）歷程](./assets/node-action-add-to-person-journey.png){width="300"}

+++

+++[!UICONTROL 新增至外部客戶對象]

使用此動作將人員推送至外部對象，該對象可以透過付費媒體頻道啟用，以便進一步將目標定位為購買群組的成員。 此動作透過Real-Time CDP B2B edition執行。

>[!NOTE]
>
>當具有人員設定檔的合格帳戶到達已發佈歷程中的&#x200B;_新增到外部客戶對象_&#x200B;節點時，這些設定檔可能需要48小時才能填入外部對象中。

![採取動作 — 新增至外部客戶對象](./assets/node-action-add-to-external-audience-options.png){width="300"}

選取此以人物為基礎的動作時，您可以建立新的外部對象，或從現有外部對象清單中選取。

* 針對現有對象，您可以選擇僅在[!DNL Journey Optimizer B2B Edition]中建立的外部客戶對象。
* 當您建立對象並將其用於此歷程動作時，請務必連線到目的地。 如需詳細資訊，請參閱[!DNL Experience Platform]檔案中的[建立新的目的地連線](https://experienceleague.adobe.com/zh-hant/docs/experience-platform/destinations/ui/connect-destination){target="_blank"}和[啟用總覽](https://experienceleague.adobe.com/zh-hant/docs/experience-platform/destinations/ui/activate/activation-overview#activate-audiences-from-the-destinations-catalog){target="_blank"}。

![影片](../../assets/do-not-localize/icon-video.svg){width="30"} [觀看付費媒體協調流程的影片概觀](../data/linkedin-account-matched-audiences.md#orchestrate-paid-media-engagement)

從2025.10版開始，您也可以透過[!DNL Experience Platform]中建立的外部對象（例如[!DNL Adobe Target]目的地）進行協調。 如需此對象整合的詳細資訊，請參閱[Adobe Target外部對象](../audiences/target-external-audience.md)。

建立外部對象(_T):_

1. 選擇&#x200B;**[!UICONTROL 新建]**。

1. 按一下&#x200B;**[!UICONTROL 建立外部客戶對象]**。

1. 為新外部對象輸入&#x200B;**[!UICONTROL Name]** （必要）和&#x200B;**[!UICONTROL Description]** （選用）。

   ![新增至外部客戶對象 — 建立對象](./assets/node-action-add-to-external-create-new.png){width="300"}

1. 按一下&#x200B;**[!UICONTROL 建立]**。

   系統會建立新對象並顯示確認訊息。 然後，您可以繼續將它用作節點動作的現有對象。

   >[!NOTE]
   >
   >從Journey Optimizer B2B Edition建立新的外部客戶對象時，會內建一個虛擬記錄(`test@email.com`)。 將第一個實際設定檔新增至歷程的外部對象時，就會覆寫此記錄。

使用現有的對象(_T):_

1. 按一下&#x200B;**[!UICONTROL Select外部客戶對象]**。

1. 在對話方塊中，選取您要使用的對象。

   ![新增至外部客戶對象 — 新增對象](./assets/node-action-add-to-external-audience-select.png){width="700" zoomable="yes"}

1. 按一下&#x200B;**[!UICONTROL 新增對象]**。

+++

+++[!UICONTROL 新增至人員清單]

使用此動作將人員新增至靜態[人員清單](../audiences/people-lists.md)。 當人員到達動作節點時，系統會將他們新增為所選清單的成員。 如果人員已是成員，該動作會遭忽略。

按一下&#x200B;**[!UICONTROL Select]**&#x200B;以選擇靜態人員清單，或按一下&#x200B;**[!UICONTROL 建立]**&#x200B;以建立新的靜態人員清單。 如需詳細資訊，請參閱[在歷程中使用人員清單](../audiences/people-lists-journeys.md)。

![採取動作 — 新增至人員清單](./assets/node-action-add-to-people-list.png){width="300"}

+++

+++[!UICONTROL 指派給購買群組]

使用此動作，根據選取的解決方案興趣和角色，將人員設定檔新增至[購買群組](../buying-groups/buying-groups-overview.md)。

![採取動作 — 新增至購買群組](./assets/node-action-add-to-buying-group.png){width="300"}

+++

+++[!UICONTROL 個人有趣的時刻]

使用此動作記錄人們有趣的時刻。 選擇型別（「電子郵件」、「里程碑」或「Web」）並新增說明（選用）。

![採取動作 — 個人有趣的時刻](./assets/node-action-person-interesting-moment.png){width="300"}

+++

+++[!UICONTROL 個人化網頁體驗] (Beta)

使用此動作直接[在您的網站上建立個人化體驗](../content/web-experiences.md)。 Web Channel功能提供彈性的工具組，可用來增強與量身打造的網頁內容的互動。

![採取動作 — 個人化網頁體驗](./assets/node-action-person-personalize-web-experience.png){width="300"}

+++

+++[!UICONTROL 從購買群組中移除]

使用此動作，根據選取的解決方案興趣，從[購買群組](../buying-groups/buying-groups-overview.md)移除人員設定檔。

![採取動作 — 從購買群組中移除](./assets/node-action-remove-from-buying-group.png){width="300"}

+++

+++[!UICONTROL 從人員清單移除]

使用此動作從靜態[人員清單](../audiences/people-lists.md)移除人員。 當人員到達動作節點時，系統會將他們從選取的清單中移除。 如果人員不是成員，該動作會被忽略。

按一下&#x200B;**[!UICONTROL Select]**&#x200B;以選擇靜態人員清單。 如需詳細資訊，請參閱[在歷程中使用人員清單](../audiences/people-lists-journeys.md)。

![採取動作 — 從人員清單移除](./assets/node-action-remove-from-people-list.png){width="300"}

+++

+++[!UICONTROL 從歷程移除人員]

使用此動作從個人歷程中移除個人設定檔。 當人員進入動作節點時，系統會將其移除，作為指定人員歷程的對象成員。

使用&#x200B;**[!UICONTROL Select個人歷程]**&#x200B;選擇器來指定您要移除個人設定檔的個人歷程。 您可以在欄位中輸入文字以篩選清單。

![採取動作 — 將人員從歷程移除](./assets/node-action-remove-from-person-journey.png){width="300"}

+++

+++[!UICONTROL 傳送電子郵件]

使用此動作傳送電子郵件。 在您[建立節點的電子郵件](../content/add-email.md#send-email-node)之後，您可以在電子郵件設計空間設計、個人化和預覽電子郵件訊息（請參閱[電子郵件編寫](../content/email-authoring.md)）。

![採取動作 — 傳送電子郵件](./assets/node-action-send-email.png){width="300"}

若是個人歷程，請使用[傳送時間最佳化](../content/email-send-time-optimization.md)，預測每個設定檔最有可能參與的時間，以個人化電子郵件傳遞時間。

>[!NOTE]
>
>您可以在帳戶歷程中使用電子郵件重複資料刪除，以確保在歷程中不會將相同的電子郵件多次傳送至相同的電子郵件地址。 如需詳細資訊，請參閱[電子郵件重複資料刪除](../content/email-deduplication.md)。

+++

+++[!UICONTROL 傳送簡訊]

使用此動作來傳送SMS訊息。 您可以在視覺化設計空間建立、個人化和預覽SMS訊息（請參閱[SMS製作](../content/sms-authoring.md)）。

![採取動作 — 傳送簡訊](./assets/node-action-send-sms.png){width="300"}

+++

+++[!UICONTROL 傳送WhatsApp]

使用此動作傳送WhatsApp訊息。 您可以在視覺化設計空間建立、個人化和預覽WhatsApp訊息（請參閱[WhatsApp製作](../content/whatsapp-authoring.md)）。

![採取動作 — 傳送WhatsApp](./assets/node-action-send-whatsapp.png){width="300"}

+++

+++[!UICONTROL 更新個人設定檔]

使用此動作來變更[人員設定檔屬性](../admin/field-mapping.md#xdm-business-person-attributes)的值。 Select屬性，然後設定新值。

![採取動作 — 更新人員設定檔](./assets/node-action-update-person-profile.png){width="300"}

>[!NOTE]
>
>_[!UICONTROL 更新人員設定檔]_&#x200B;動作會取代目前Journey Optimizer B2B Edition版本中的&#x200B;_[!UICONTROL 變更資料值]_&#x200B;動作。<br/>
>
>管理員可以更新&#x200B;_[!UICONTROL XDM設定]_ > _[!UICONTROL 標準類別]_&#x200B;中的欄位，以設定XDM個別設定檔的可用屬性。 如需詳細資訊，請參閱[標準結構描述](../admin/xdm-field-management.md#standard-schemas)。

+++

### Marketo Engage動作

[!DNL Marketo Engage]以人物為基礎的動作，是專為協調您在[!DNL Journey Optimizer B2B Edition]中的Account-Based Marketing協調流程與您在Marketo Engage中的潛在客戶基礎行銷工作所設計。 使用這些動作來協調清單成員資格並請求行銷活動。

>[!NOTE]
>
>Marketo Engage動作需要與一個或多個外部Marketo Engage執行個體進行已設定的整合。 若要尋找此設定的詳細資訊，請參閱&#x200B;[_啟用Marketo Engage連線以支援動作_](../admin/marketo-actions-connect.md)。

例如，針對屬於Journey Optimizer B2B Edition中購買群組的人員，在Marketo Engage中隱藏促銷活動。 在這種情況下，您可以在Marketo Engage中建立符合解決方案利益的靜態清單。 接著，在購買群組的分割路徑上，使用歷程節點的&#x200B;_新增至Marketo清單_&#x200B;動作。 此動作會將購買群組成員新增至已連線Marketo Engage執行個體中的特定靜態清單。 然後，在Marketo Engage中將以解決方案興趣為主的靜態清單用於智慧清單篩選器。

+++[!UICONTROL 新增至Marketo要求行銷活動]

使用此動作將人員設定檔新增至連線之Marketo Engage執行個體中的[請求行銷活動](https://experienceleague.adobe.com/zh-hant/docs/marketo/using/product-docs/core-marketo-concepts/smart-campaigns/flow-actions/request-campaign){target="_blank"}。

首先，選取連線的Marketo Engage執行個體。 接著，選取要求促銷活動名稱。

![採取動作 — 新增至Marketo Engage請求行銷活動](./assets/node-action-add-to-request-campaign-options.png){width="300"}

+++

+++[!UICONTROL 新增至Marketo清單]

使用此動作將人員新增至連線的Marketo Engage執行個體中的[靜態清單](https://experienceleague.adobe.com/zh-hant/docs/marketo/using/product-docs/core-marketo-concepts/smart-lists-and-static-lists/static-lists/understanding-static-lists){target="_blank"}。

首先，選取連線的Marketo Engage執行個體。 接著，選取清單名稱。

![採取動作 — 新增至Marketo清單](./assets/node-action-add-to-list-options.png){width="300"}

+++

+++[!UICONTROL 從Marketo清單移除]

使用此動作從Marketo Engage中的[靜態清單](https://experienceleague.adobe.com/zh-hant/docs/marketo/using/product-docs/core-marketo-concepts/smart-lists-and-static-lists/static-lists/understanding-static-lists){target="_blank"}移除人員。

首先，選取連線的Marketo Engage執行個體。 接著，選取清單名稱。

![採取動作 — 從Marketo清單移除](./assets/node-action-remove-from-list-options.png){width="300"}

+++

## 概觀影片

>[!VIDEO](https://video.tv.adobe.com/v/3443256/?captions=chi_hant&learn=on)
