---
title: 將電子郵件選擇退出與[!DNL Marketo Engage]對齊
description: 瞭解如何保持電子郵件取消訂閱在[!DNL Journey Optimizer B2B Edition]、[!DNL Experience Platform]和生產[!DNL Marketo Engage]執行個體間對齊。
feature: Setup, Channels
role: Admin, User
autotag-review: '2026-10-06T17:03:28.864Z'
TQID: 'https://experienceleague.adobe.com/u8z1-RuRtIAz1Ejr2hE5hT7-h4BziipgnhVYar50Bzo'
product_v2:
  - id: aacce07f-424e-489e-8d02-a4fb2f4211bd
    internal-label: Journey Optimizer B2B Edition
feature_v2:
  - id: 4515ee43-e3ce-55db-9ba1-60b2b42b9d75
    internal-label: Privacy
  - id: a4b836d9-ffdd-4df3-a62a-f78b830cf059
    internal-label: Journeys
  - id: d77af7eb-afc3-53f3-a50c-dabc0d05ecfd
    internal-label: Channels
  - id: f01b5556-e951-40ba-8625-2e3001864f2b
    internal-label: Communication channels
subfeature_v2:
  - id: ff0c35fa-aa7e-4050-a37c-198fcacd09e6
    internal-label: Email channel
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
topic_v2:
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
source-git-commit: bf630917cb9c6c5542dcbde3f9fd5707c87ca636
workflow-type: tm+mt
source-wordcount: '1219'
ht-degree: 1%
---
# 將電子郵件選擇退出與[!DNL Marketo Engage]對齊 {#align-opt-outs}

如果您也使用生產[!DNL Marketo Engage]執行個體，您可以保持電子郵件選擇退出（取消訂閱）在[!DNL Journey Optimizer B2B Edition]、[!DNL Experience Platform]和[!DNL Marketo Engage]間一致。 然後取消訂閱一個系統的人員會在所有系統中被隱藏。 生產[!DNL Marketo Engage]執行個體是選用的，因此此頁面只有在您使用時才會套用。 有關[!DNL Journey Optimizer B2B Edition]在傳送時如何評估同意的資訊，請參閱[同意偏好設定](./channels-consent-preferences.md)。

## 涉及的系統 {#align-systems}

| 系統 | 選擇退出對齊方式中的角色 |
| --- | --- |
| [!DNL Experience Platform] ([!DNL Real-Time CDP]) | [!DNL Journey Optimizer B2B Edition]的設定檔存放區和信任來源。 它包含所有來源都會更新的同意屬性。 |
| [!DNL Journey Optimizer B2B Edition] | 透過電子郵件取消訂閱事件傳送電子郵件並擷取取消訂閱。 |
| 為[!DNL Journey Optimizer B2B Edition]布建的[!DNL Marketo Engage]執行個體 | 支援[!DNL Journey Optimizer B2B Edition]電子郵件傳遞和工作流程的背景執行個體。 它不是面向客戶的，而且您沒有直接使用它。 |
| 生產[!DNL Marketo Engage]執行個體 | 您的主要[!DNL Marketo Engage]執行個體 它可以執行從[!DNL Journey Optimizer B2B Edition]觸發的動作，但不與[!DNL Journey Optimizer B2B Edition]共用資料。 它的資料只有在您設定為來源連線時才會達到[!DNL Experience Platform]。 |

下圖顯示選擇退出在這些系統之間的移動方式，以及本頁稍後將說明的每個對齊選項。

![三個選項可在歷程電子郵件、[!DNL Marketo Engage]和[!DNL Experience Platform]間協調電子郵件同意。](./assets/opt-out-alignment-overview.svg){width="800" zoomable="yes"}

## 如何儲存同意 {#align-consent-storage}

所有來源都會更新[!DNL Experience Platform]設定檔上的單一同意屬性（選擇加入或選擇退出）。 [!DNL Journey Optimizer B2B Edition]和[!DNL Marketo Engage]都寫入相同的屬性。 另外，當人員透過電子郵件選擇退出時，會在[!DNL Journey Optimizer B2B Edition]和[!DNL Marketo Engage]中產生取消訂閱事件。

| 系統 | 欄位 | 值 |
| --- | --- | --- |
| [!DNL Experience Platform] （[!DNL Journey Optimizer B2B Edition]的真實來源） | `consents.marketing.email.val` | `n` （選擇退出），或沒有值 |
| [!DNL Marketo Engage] | `unsubscribed` | `TRUE` / `FALSE` |

[!DNL Marketo Engage]來源連線將`unsubscribed`對應至`consents.marketing.email.val`。 `TRUE`變成`n`。 `FALSE`沒有產生值，[!DNL Journey Optimizer B2B Edition]會將其視為選擇加入。

>[!CAUTION]
>
>這些欄位使用不同的值格式和含義。 例如，在[!DNL Marketo Engage]中，`unsubscribed = TRUE`表示人員選擇退出，而在[!DNL Experience Platform]中，`val = n`表示人員選擇退出。 請仔細對應值。
>
>由於[!DNL Journey Optimizer B2B Edition]和[!DNL Marketo Engage]會寫入相同的同意屬性，因此單獨在屬性上同步可能會導致上次更新覆寫先前的更新並建立回饋迴路。 以下選項可透過從取消訂閱事件或單一來源同步來避免此情況。

## 同步處理排程 {#align-sync-schedule}

[!DNL Journey Optimizer B2B Edition]和[!DNL Experience Platform]以非對稱排程在背景同步處理同意：

* [!DNL Journey Optimizer B2B Edition]至[!DNL Experience Platform]：大約每4小時一次
* [!DNL Experience Platform]至[!DNL Journey Optimizer B2B Edition]：大約每24小時

大約每15分鐘會透過來源連線串流進入[!DNL Experience Platform]的[!DNL Marketo Engage]資料。

>[!NOTE]
>
>此頁面上的延遲是測試期間觀察到的近似值。 它們不是服務層級承諾。

## 對齊方式選項 {#align-options}

下列選項涵蓋同步化的兩個方向。 選項1和2會將選擇退出從[!DNL Journey Optimizer B2B Edition]傳送至[!DNL Marketo Engage]。 選項3會將選擇退出從[!DNL Marketo Engage]傳送至[!DNL Journey Optimizer B2B Edition]，也支援選擇加入。

| | 選項1：歷程動作 | 選項2：對象啟用 | 選項3： [!DNL Marketo Engage]取消訂閱頁面 |
| --- | --- | --- | --- |
| 方向 | [!DNL Journey Optimizer B2B Edition]至[!DNL Marketo Engage] | [!DNL Journey Optimizer B2B Edition]至[!DNL Marketo Engage] | [!DNL Marketo Engage]至[!DNL Journey Optimizer B2B Edition] |
| 擷取取消訂閱的位置 | [!DNL Journey Optimizer B2B Edition] | [!DNL Journey Optimizer B2B Edition] | [!DNL Marketo Engage] |
| 近似延遲 | 大約30分鐘 | 大約24到48小時 | 大約24小時 |

### 選項1：歷程動作 {#align-option-journey}

[!DNL Journey Optimizer B2B Edition]個人歷程會聽取取消訂閱事件並直接呼叫[!DNL Marketo Engage]行銷活動。 此選項是最快的選項，可提供近乎即時的隱藏功能。 變更透過現有[!DNL Marketo Engage]來源連線傳回[!DNL Experience Platform]。

![個人歷程要求[!DNL Marketo Engage]行銷活動以記錄電子郵件取消訂閱和同步同意。](./assets/opt-out-option-1-journey-action.svg){width="800" zoomable="yes"}

**資料流程：**

1. 某人透過[!DNL Journey Optimizer B2B Edition]電子郵件取消訂閱。 這會產生`directMarketing.emailUnsubscribed`事件，範圍設定為`mailingKey.sourceType`。
1. 個人歷程會聆聽事件並執行&#x200B;**要求行銷活動**&#x200B;動作。
1. 生產[!DNL Marketo Engage]執行個體中的觸發促銷活動執行&#x200B;**變更資料值**&#x200B;流程步驟，該步驟將`unsubscribed`設定為`TRUE`。
1. 更新會透過[!DNL Marketo Engage]來源連線傳回[!DNL Experience Platform]。

取消訂閱也透過背景同步處理，從[!DNL Journey Optimizer B2B Edition]直接到達[!DNL Experience Platform] （約4小時）。

**延遲：**&#x200B;約30分鐘。 這包括[!DNL Journey Optimizer B2B Edition]至[!DNL Marketo Engage] （近乎即時）、[!DNL Marketo Engage]智慧型行銷活動，以及[!DNL Marketo Engage]至[!DNL Experience Platform] （約15分鐘）。

**您設定的專案：**

* 在[!DNL Journey Optimizer B2B Edition]中：與生產[!DNL Marketo Engage]執行個體的整合、`emailUnsubscribed` （包括`mailingKey.sourceType`）的XDM事件設定，以及具有&#x200B;**要求促銷活動**&#x200B;動作的人員歷程。
* 在[!DNL Marketo Engage]中：在&#x200B;**要求行銷活動**&#x200B;上具有觸發行銷活動，且執行&#x200B;**變更資料值**&#x200B;的作業方案。

**優點：**

* 三個選項中速度最快的。
* 範圍由`sourceType`設定，因此僅會傳播源自[!DNL Journey Optimizer B2B Edition]的取消訂閱。

**考量事項：**&#x200B;您必須建置並維護歷程動作和接收智慧型行銷活動。

### 選項2：對象啟用 {#align-option-audience}

[!DNL Experience Platform]從取消訂閱事件建立對象，並將其啟動至[!DNL Marketo Engage]。 邏輯存在於[!DNL Experience Platform]中。 支援選擇加入必須有以時間為準的標準。

![[!DNL Experience Platform]對[!DNL Marketo Engage]啟用取消訂閱對象，其中行銷活動會記錄選擇退出。](./assets/opt-out-option-2-audience-activation.svg){width="800" zoomable="yes"}

**資料流程：**

1. 人員透過[!DNL Journey Optimizer B2B Edition]電子郵件取消訂閱，且取消訂閱事件已傳送至[!DNL Experience Platform]。
1. 在[!DNL Experience Platform]中，對象是以取消訂閱事件為基礎，使用以時間為基礎的選擇加入條件。
1. 對象已透過[!DNL Marketo Engage]目的地啟用至[!DNL Marketo Engage]。
1. [!DNL Marketo Engage]智慧型行銷活動會讀取對象成員資格，並將`unsubscribed`設為`TRUE`。

**延遲：**&#x200B;約24-48小時。 這包括[!DNL Journey Optimizer B2B Edition]至[!DNL Experience Platform] （約4小時）、[!DNL Experience Platform]批次分段（每24小時）、啟用（約2小時）、[!DNL Marketo Engage]智慧型行銷活動以及[!DNL Marketo Engage]至[!DNL Experience Platform] （約15分鐘）。

**您設定的專案：**

* 在[!DNL Experience Platform]中：以取消訂閱事件（非共用同意屬性）、選擇加入的時間准則以及啟用的[!DNL Marketo Engage]目的地為基礎的對象。
* 在[!DNL Marketo Engage]中：讀取對象成員資格並執行&#x200B;**變更資料值**&#x200B;的智慧行銷活動。

**優點：**

* 建置在事件而非共用屬性上，可避免回饋迴路。
* 以時間為準的標準會在使用者選擇重新加入時，將他們從取消訂閱對象中移除。

**考量事項：**

* 比其他選項慢，因為它取決於批次分段排程。
* 更多系統需要對齊（[!DNL Journey Optimizer B2B Edition]到[!DNL Experience Platform]、[!DNL Experience Platform]到[!DNL Marketo Engage]和[!DNL Marketo Engage]到[!DNL Experience Platform]）。

### 選項3： [!DNL Marketo Engage]取消訂閱頁面 {#align-option-marketo-page}

請在您的生產執行個體中使用[!DNL Marketo Engage]取消訂閱頁面，而不使用[!DNL Journey Optimizer B2B Edition]取消訂閱頁面。 當人員取消訂閱時，[!DNL Marketo Engage]會將人員的`unsubscribed`欄位設定為`TRUE`。 [!DNL Marketo Engage]來源連線會將人員記錄同步至[!DNL Experience Platform]，並將欄位對應至同意屬性。 背景同步處理接著會將變更傳遞給[!DNL Journey Optimizer B2B Edition]。

![[!DNL Marketo Engage]取消訂閱更新[!DNL Experience Platform]設定檔以隱藏歷程電子郵件。](./assets/opt-out-option-3-marketo-unsubscribe-page.svg){width="800" zoomable="yes"}

**資料流程：**

1. 人員透過[!DNL Marketo Engage]取消訂閱頁面（或透過網路表單或CRM更新）取消訂閱。 [!DNL Marketo Engage]在人員記錄上將`unsubscribed`設為`TRUE`。
1. [!DNL Marketo Engage]來源連線會將人員記錄同步到[!DNL Experience Platform]，並將`unsubscribed`對應到`consents.marketing.email.val` （設定為`n`）。
1. 背景同步會將更新的同意屬性從[!DNL Experience Platform]傳給[!DNL Journey Optimizer B2B Edition]。
1. 已在[!DNL Journey Optimizer B2B Edition]中隱藏該人員。

**延遲：**&#x200B;約24小時。 這包括[!DNL Marketo Engage]至[!DNL Experience Platform] （約15分鐘）和[!DNL Experience Platform]至[!DNL Journey Optimizer B2B Edition] （約24小時）。

**您設定的專案：**&#x200B;現有的[!DNL Marketo Engage]取消訂閱選項（電子郵件、網頁表單或CRM）以及[!DNL Experience Platform]中的現有[!DNL Marketo Engage]來源連線。

**優點：**

* 可重複使用現有的來源連線，因此不需要太多新設定。
* 為取消訂閱和選擇加入都提供一個路徑。

**考量事項：**

* [!DNL Marketo Engage]取消訂閱頁面上發生的取消訂閱未包含在[!DNL Journey Optimizer B2B Edition]電子郵件報告中。
* 由於來自[!DNL Experience Platform]的背景同步處理，[!DNL Journey Optimizer B2B Edition]中的強制執行大約需要24小時。

## 選擇加入建議 {#align-opt-in}

在[!DNL Marketo Engage]路由上保留選擇加入。 重新同意源自[!DNL Marketo Engage]，並流經與選項3相同的來源連線路徑，而不是流經[!DNL Journey Optimizer B2B Edition]內建的個別偏好設定中心。

![[!DNL Marketo Engage]選擇加入更新[!DNL Experience Platform]設定檔以還原歷程電子郵件的資格。](./assets/opt-in-marketo-route.svg){width="700" zoomable="yes"}

1. 人員透過[!DNL Marketo Engage]網頁表單選擇重新加入，或銷售代表更新CRM中的記錄。
1. [!DNL Marketo Engage]來源連線會將人員記錄同步至[!DNL Experience Platform]。 當`unsubscribed`設為`FALSE`時，會清除同意屬性，並將人員視為已選擇加入。
1. 此人有資格再次接收來自[!DNL Journey Optimizer B2B Edition]的電子郵件。

此路由會重複使用現有設定、保留重新同意的單一來源，並避免從多個系統寫入共用同意屬性（發生覆寫和回饋回圈風險的地方）。 如果您使用選項2，也要使用對象的時間型條件，讓選擇退出的人員退出取消訂閱對象。
