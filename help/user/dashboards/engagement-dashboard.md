---
title: 參與總覽儀表板
description: 瞭解活動和篩選器如何在「參與概觀」儀表板中判斷帳戶、購買群組和人員的參與和未參與計數。
feature: Dashboards, Engagement
role: User
exl-id: 46363ed8-755a-4368-b53c-0b3629b64934
autotag-review: 2026-03-30T22:44:41.871Z
TQID: 'https://experienceleague.adobe.com/kPDEmNYLphx3OIt8Q7LmK3Ofjsj9Gl8giNQ2aTh9H-0'
product_v2:
  - id: aacce07f-424e-489e-8d02-a4fb2f4211bd
    internal-label: Journey Optimizer B2B Edition
feature_v2:
  - id: afadf741-c5fe-42cd-8013-23bb6ff2d1bc
    internal-label: Buying Groups
  - id: f979fe0e-02fe-4599-b492-7b3df1d4e7dc
    internal-label: Intelligent Insights
  - id: 7da10825-0f0b-5df3-8450-465ae8d76951
    internal-label: Dashboards
subfeature_v2:
  - id: d5e018de-9479-48a8-96a8-176c73166631
    internal-label: Engagement
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
topic_v2:
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: b5520579-b31f-4df7-9281-f0d9f91e2edc
    internal-label: Customer engagement
source-git-commit: 0bc88b797fe052d0e103d556c3dbacf1c651f558
workflow-type: tm+mt
source-wordcount: '693'
ht-degree: 5%
---
# 參與總覽儀表板

使用[!DNL Adobe Journey Optimizer B2B Edition]中的參與概觀儀表板來監視跨帳戶、購買群組和人員的參與。 環形圖會摘要參與狀態，折線圖則顯示一段時間的變化。

若要存取&#x200B;_參與儀表板_，請在左側導覽中選取&#x200B;**[!UICONTROL 儀表板]**&#x200B;專案。 然後選取頁面頂端的&#x200B;**[!UICONTROL 參與]**&#x200B;索引標籤。

<!-- To generate a shareable PDF of your current view, click **[!UICONTROL Export]** at the top-right corner of the page. To engage with the data, use the action menu in the top-right corner. -->

![參與儀表板](./assets/engagement-dashboard.png){width="800" zoomable="yes"}

## 控制面板母體規則 {#dashboard-population}

控制面板會計算相異帳戶、購買群組，以及活動符合所選日期範圍和屬性篩選器的人員。 計數會排除已刪除的記錄，並需要相關的作用中關係。

相符的記錄分類如下：

* **[!UICONTROL 已參與]**：在選取的報告期間，至少有一個符合資格的輸入參與活動的記錄。
* **[!UICONTROL 未參與]**：具有相符活動的記錄，但在該期間沒有符合資格的傳入參與活動。

[!UICONTROL 未參與]計數不包括資料庫中所有非使用中的記錄。 記錄必須具有符合所選日期範圍的活動，以及要顯示在任一類別中的篩選器。

這些分類與[參與分數](../buying-groups/engagement-scores.md)不同，後者使用加權活動和角色來計算數值分數。 儀表板在報告期間使用合格活動，而不是數字分數臨界值。

不像[網頁參與儀表板](./web-engagement-dashboard.md)會計算頁面檢視次數，此儀表板會計算具有相符活動的相異記錄。 這兩個儀表板會衡量參與度的不同層面，因此其總數無法直接比較。

## 依帳戶/購買群組/人員的參與度 {#engagement-accounts-buying-groups-people}

圓形圖將相符的帳戶、購買群組或人員劃分為[!UICONTROL 已參與]和[!UICONTROL 未參與]類別。 中央圖顯示該圖表的相符記錄總數。

![帳戶和人員的參與度](assets/engagement-accounts.png){width="500"}

## 帳戶/購買群組/一段時間內的參與人員 {#engagement-over-time}

這些折線圖顯示一段時間內相符帳戶、購買群組或人員的計數。 個別的行顯示[!UICONTROL Engaged]和[!UICONTROL Not engaged]記錄。 將滑鼠指標停留在行上以檢視指定日期的計數。

![帳戶和人員在一段時間內的參與](assets/engagement-accounts-over-time.png){width="500"}

## 篩選資料 {#filter-data}

您可以依日期範圍和屬性篩選顯示的資料。

### 日期範圍篩選 {#date-range-filter}

使用右上角的&#x200B;_[!UICONTROL 日期範圍篩選器]_，根據日期範圍篩選資料。

![依日期範圍篩選顯示的資料](./assets/engagement-date-filter.png){width="380"}

若為&#x200B;**[!UICONTROL 自訂]**&#x200B;範圍，請按一下&#x200B;_行事曆_ （ ![行事曆圖示](../assets/do-not-localize/icon-calendar.svg) ）圖示以指定開始和結束日期。 結束日期預設為當天。

![依屬性篩選顯示的資料](./assets/engagement-date-filter-custom.png){width="380"}

### 屬性篩選 {#attribute-filter}

按一下左上方的&#x200B;_篩選器_ （![篩選器圖示](../assets/do-not-localize/icon-filter.svg) ）圖示，使用下列任一屬性來篩選顯示的資料：

* 解決方案興趣
* 參與類型
* 區域
* 行業
* 購買群組成員角色

![依屬性篩選顯示的資料](./assets/engagement-dashboard-filters.png){width="500"}

Select會提供您想要用來篩選資料並按一下&#x200B;**[!UICONTROL 套用]**&#x200B;的所有屬性值。

## 與資料互動 {#engage-with-data}

若要與資料互動，請使用每個圖表右上方的&#x200B;_更多_ ( **...** )功能表。

![參與儀表板資料 — 動作功能表](assets/engagement-action-menu.png){width="300"}

### 鑽研 {#drill-through}

對於圓形圖，請選擇&#x200B;**[!UICONTROL 鑽研]**&#x200B;以深入分析個別群組參與資料。

套用至控制面板的全域篩選器（日期範圍和屬性）會移轉過來。 按一下左上方的&#x200B;_篩選器_ （![篩選器圖示](../assets/do-not-localize/icon-filter.svg)）圖示至[變更鑽研檢視的屬性篩選器](#filter-data)。 使用右上角的日期範圍選擇器來[變更鑽研檢視的日期範圍](#date-range-filter)。

![鑽研以存取圖表資料](./assets/engagement-buying-groups-drill-through.png){width="700" zoomable="yes"}

| 依帳戶劃分的參與 | 依購買群組劃分的參與 | 依人員劃分的參與 |
| ---------------------- | --------------------------- | -------------------- |
| <li>帳戶名稱 <li>狀態 <li>參與人數（數字）<li>參與活動（數量） <li>上次參與（日期） | <li>購買群組 <li>帳戶 <li>解決方案興趣 <li>狀態 <li>參與活動（數量） | <li>名稱 <li>狀態 <li>電子郵件（地址） <li>參與活動（數量） <li>上次參與（日期） |

您可以按一下右上方的&#x200B;_更多_&#x200B;功能表圖示( **...** )，然後選擇&#x200B;**[!UICONTROL 檢視更多]**&#x200B;以[檢視擴充的資料和深入分析](#view-more)。

### 檢視更多 {#view-more}

選擇&#x200B;**[!UICONTROL 檢視更多]**&#x200B;以取得擴充資料和深入分析。

![帳戶和人員的參與度](./assets/engagement-buying-groups-time-view-more.png){width="700" zoomable="yes"}

根據圖表，會有下列專案的延伸資料：

| 依帳戶/購買群組/人員的參與度 | 帳戶/購買群組/一段時間內的參與人員 |
| ----------------------------------------------- | -------------------------------------------------- |
| <li>已參與 <li>未參與 | <li>日期 <li>帳戶/購買群組/人員（數字） <li>已參與/未參與 |

若要複製延伸資料，請按一下右上方的&#x200B;**[!UICONTROL 下載CSV]**。
