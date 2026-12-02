---
title: Web參與儀表板
description: 使用頁面檢視分析、地區深入分析和產業細分來分析網站訪客行為，為您的內容策略提供資訊。
feature: Dashboards, Landing Pages
level: Beginner
role: User
exl-id: 9d067d68-fd35-4b1e-9f23-7fbb6c33ad75
autotag-review: 2026-03-30T22:41:52.137Z
TQID: 'https://experienceleague.adobe.com/Uq-9dwXH-k9Y0jmVDXoSfI29i-8gw384J8dXTG07EZk'
product_v2:
  - id: aacce07f-424e-489e-8d02-a4fb2f4211bd
    internal-label: Journey Optimizer B2B Edition
feature_v2:
  - id: f979fe0e-02fe-4599-b492-7b3df1d4e7dc
    internal-label: Intelligent Insights
  - id: 7da10825-0f0b-5df3-8450-465ae8d76951
    internal-label: Dashboards
  - id: e666e996-b2cf-4c45-8fc2-1c625212abab
    internal-label: Content management
subfeature_v2:
  - id: a96755d6-1f54-4f3f-a971-d31f83705ab7
    internal-label: Landing pages
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
source-git-commit: 33d5362f38ad8230c124c787ec99f70ce63447c4
workflow-type: tm+mt
source-wordcount: '605'
ht-degree: 9%
---
# 網頁參與儀表板

使用[!DNL Adobe Journey Optimizer B2B Edition]中的Web參與儀表板來瞭解訪客如何與您的網頁互動。 檢閱頁面檢視、已知和未知訪客的檢視分享率，以及依帳戶地區和產業區分的活動。

若要存取&#x200B;_Web Engagement儀表板_，請在左側導覽中選取&#x200B;**[!UICONTROL 儀表板]**&#x200B;專案。 然後選取頁面頂端的&#x200B;**[!UICONTROL Web參與]**&#x200B;索引標籤。

![Web參與儀表板](./assets/web-engagement-dashboard.png){width="700" zoomable="yes"}

## 控制面板母體 {#dashboard-population}

儀表板會計算頁面檢視次數，包括相同訪客的重複檢視次數。 頁面檢視總計是活動計數，而不是不重複訪客計數。 已知和未知的訪客百分比代表每個群組的頁面檢視比例。

帳戶區域和產業圖表需要有效的帳戶關聯。 它們可能不包括顯示在[最上層頁面檢視](#top-page-views)中的所有檢視。

[參與總覽儀表板](./engagement-dashboard.md)會計算不同的帳戶、購買群組，以及具有相符活動的人員，與此不同，此儀表板會測量網站活動量。 這兩個儀表板會衡量參與度的不同層面，因此其總數無法直接比較。

## 篩選資料 {#filter-data}

按一下左上方的&#x200B;_篩選器_ （![篩選器圖示](../assets/do-not-localize/icon-filter.svg) ）圖示，使用下列任何屬性來篩選顯示的資料：

* **[!UICONTROL 帳戶區域]** — 依與帳戶相關聯的一或多個選取的地理區域篩選資料。
* **[!UICONTROL 帳戶產業]** — 依與帳戶相關聯的一或多個選取的產業分類來篩選資料。
* **[!UICONTROL 日期範圍]** — 依選取的日期範圍篩選資料。 預設範圍為目前日期。

![依屬性篩選顯示的資料](./assets/web-engagement-dashboard-filters-dialog.png){width="500"}

Select會提供您想要用來篩選資料並按一下&#x200B;**[!UICONTROL 套用]**&#x200B;的所有屬性值。

## [!UICONTROL 排名最高的頁面檢視次數] {#top-page-views}

>[!CONTEXTUALHELP]
>id="ajo-b2b_web_engagement_top_page_views"
>title="排名最高的頁面檢視次數"
>abstract="網站上檢視次數最多的頁面，可協助您識別哪些內容帶來最多流量。"

此表格顯示前10個最常檢視的網頁，可協助您識別哪些內容最受訪客歡迎。 資料包括：

| 欄 | 說明 |
| ------ | ----------- |
| 頁面名稱 | 網頁的名稱或標題。 |
| 檢視總數 | 頁面被檢視的總次數，包括同一位訪客的重複檢視。 |
| 已知訪客(%) | 歸因至已知（已識別）訪客的頁面檢視百分比。 |
| 未知的訪客(%) | 歸因不明（匿名）訪客的頁面檢視百分比。 |

![最上層頁面檢視表](./assets/web-engagement-dashboard-top-page-views.png){width="650" zoomable="yes"}

## [!UICONTROL 依帳戶區域的頁面檢視次數] {#page-views-by-region}

>[!CONTEXTUALHELP]
>id="ajo-b2b_web_engagement_page_views_by_region"
>title="依帳戶區域的頁面檢視次數"
>abstract="依有效關聯帳戶的地理區域區分的頁面檢視計數。"

此視覺效果可依帳戶區域顯示與作用中帳戶關聯之檢視的頁面檢視計數。 用它來比較各地區的網頁活動。 將滑鼠指標暫留在圖表中的長條圖上，即可檢視下列詳細資訊：

* 帳戶區域的名稱
* 頁面檢視次數

![依帳戶區域的頁面檢視次數](./assets/web-engagement-dashboard-page-views-by-account-region.png){width="500" zoomable="yes"}

## [!UICONTROL 依帳戶產業的頁面檢視次數] {#page-views-by-industry}

>[!CONTEXTUALHELP]
>id="ajo-b2b_web_engagement_page_views_by_industry"
>title="依帳戶產業的頁面檢視次數"
>abstract="依主動關聯帳戶的產業分類區分的頁面檢視計數。"

此視覺效果可依帳戶產業顯示具有有效帳戶關聯的檢視的頁面檢視計數。 用它來比較不同產業間的網頁活動。 將滑鼠指標暫留在圖表中的長條圖上，即可檢視下列詳細資訊：

* 帳戶產業的名稱
* 頁面檢視次數

![依帳戶產業的頁面檢視次數](./assets/web-engagement-dashboard-page-views-by-account-industry.png){width="500" zoomable="yes"}

## 與資料互動 {#engage-with-data}

若要與資料互動，請使用&#x200B;_更多_ (**...**) 每個圖表右上方的功能表，並選擇&#x200B;**[!UICONTROL 檢視更多]**&#x200B;以檢視擴充的資料和深入分析。

顯示的快顯視窗包括圖表和顯示資料劃分的表格。

若要下載資料，請按一下資料表格右上角的&#x200B;**[!UICONTROL 下載CSV]**。

![最上層頁面檢視表檢視更多快顯功能表 — 按一下「下載CSV」](./assets/web-engagement-dashboard-top-page-views-view-more.png){width="700" zoomable="yes"}
