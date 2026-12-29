# BUJSA-Instagram-Marketing-Analytics
A data-driven analysis of BUJSA's Instagram content performance, audience engagement, follower acquisition, and event promotion using Python.
# Optimizing Instagram Content Strategy: BUJSA Marketing Analytics

## Overview

This independent marketing analytics project analyzes Instagram content published by the Boston University Japanese Student Association (BUJSA) during the Fall 2026 semester.

Using Python and real-world Instagram Insights data, this project investigates how content formats, content characteristics, audience composition, and promotional timing are associated with social media performance. The objective is to translate data-driven insights into actionable marketing recommendations that support audience engagement and organizational growth.

---

## Business Objective

**How can BUJSA optimize its Instagram content strategy to increase audience engagement and attract new followers?**

### Research Questions

1. Which content formats and purposes perform best?
2. What content characteristics are associated with higher engagement?
3. What content is most effective at attracting new audiences?
4. How can BUJSA optimize its event promotion strategy?

---

## Dataset

The dataset consists of 73 Instagram content observations manually collected from Instagram Insights during the Fall 2026 semester.

### Content Distribution

| Content Format | Observations | Percentage |
|---|---:|---:|
| Story | 36 | 49.3% |
| Single Image | 21 | 28.8% |
| Carousel | 10 | 13.7% |
| Reel | 6 | 8.2% |
| **Total** | **73** | **100%** |

![Content Format Distribution](visuals/content_format_distribution.png)

![Content Purpose Distribution](visuals/content_purpose_distribution.png)

### Key Variables

- Content format, purpose, and visual style
- Publication date and promotional timing
- Member presence and organizational collaboration
- Views and unique viewers
- Follower and non-follower view percentages
- Likes, comments, shares, saves, and reposts
- Profile visits and follows
- Story navigation and exit behavior

Stories and permanent content were analyzed separately where appropriate due to differences in content lifespan and available performance metrics.

---

## Tools and Technologies

- **Microsoft Excel:** Data collection and organization
- **Python:** Data cleaning, transformation, and analysis
- **Pandas:** Data manipulation and aggregation
- **NumPy:** Numerical calculations
- **Matplotlib:** Data visualization
- **Jupyter Notebook:** Analysis and documentation

---

## Methodology

### 1. Data Collection

- Manually collected historical Instagram Insights data.
- Classified content by format, purpose, visual style, member presence, collaboration, and promotional timing.

### 2. Data Cleaning

- Inspected missing values, duplicate observations, inconsistent categories, and numerical discrepancies.
- Validated follower percentages, navigation metrics, and publication dates.
- Preserved unavailable and non-applicable metrics as missing values.

### 3. Feature Engineering

Calculated additional performance metrics, including:

- Engagement rate
- Views per viewer
- Profile visit rate
- Follow rate
- Follower conversion proxy
- Story exit rate
- Story navigation rates

### 4. Exploratory Data Analysis

- Examined content distribution and publishing frequency.
- Evaluated overall content performance.
- Identified top-performing content by views and engagement rate.
- Visualized performance distributions using bar charts, line graphs, and boxplots.

### 5. Business Analysis

- Compared performance across content formats and purposes.
- Conducted sensitivity analysis to evaluate the influence of exceptionally high-performing content.
- Performed within-category comparisons to investigate potential confounding variables.
- Evaluated audience acquisition and event promotion timing.

---

## Key Findings

### RQ1: Content Format and Purpose

![Views Distribution by Content Format](visuals/views_distribution_by_content_format.png)

![Engagement by Content Format](visuals/engagement_by_content_format.png)

![Engagement by Content Purpose](visuals/engagement_by_content_purpose.png)

- Reels generate the highest average engagement rate (4.04%) among permanent content formats.
- Excluding the highest-viewed reel reduces average reel views by 55.4%, but the average engagement rate remains strong at 4.09%.
- Single-image posts generate the highest median views.
- Carousels generate the highest average profile visit rate (5.41%).
- Member introductions generate the highest average views and profile visit rates among content purposes.

These findings suggest that different content formats and purposes support different marketing objectives.

### RQ2: Content Characteristics

![Profile Visit Rate by Member Presence](visuals/profile_visit_by_member.png)

- Content featuring members generates an average profile visit rate of 4.94%, compared to 2.04% for content without members, representing a 142% relative difference.
- The positive association between member presence and profile visit rates persists within single-image posts, event reminders, and recruitment content.
- Collaborative posts generate approximately 59% more average views and 60% higher average engagement rates than non-collaborative posts.
- Video content generates approximately 26% higher average engagement rates than graphic content.

Member-focused content appears particularly effective at encouraging profile exploration, while collaborative and video content demonstrate potential for increasing visibility and engagement.

### RQ3: Audience Acquisition

![Non-Follower Views by Content Format](visuals/non_follower_views.png)

- Reels generate the highest average non-follower view percentage (84.38%).
- Carousels generate the highest average profile visit and follow rates among content formats.
- Member introductions generate the highest average profile visit rate (7.31%) and follow rate among content purposes.

These results suggest that reels may be particularly effective for audience discovery, while carousels and member introductions may encourage greater interest in the organization.

### RQ4: Event Promotion Strategy

![Engagement Rate by Promotional Timing](visuals/promotion_timing.png)

- Posts and reels published 4–7 days before an event generate the highest average engagement rate (6.08%).
- Stories published 1–3 days before an event demonstrate the lowest average exit rate (20.16%).
- Same-day stories generate the highest average story views, although differences across timing categories are relatively small.

These findings suggest potential benefits from combining earlier promotional posts with timely story reminders.

---

## Marketing Recommendations

| Marketing Objective | Recommended Strategy | Supporting Evidence |
|---|---|---|
| Audience Discovery | Increase reel utilization | 84.38% average non-follower view percentage |
| Engagement | Experiment with reels and collaborations | 4.04% and 5.41% average engagement rates, respectively |
| Profile Interest | Feature members and utilize carousels | 4.94% and 5.41% average profile visit rates, respectively |
| Follower Acquisition | Increase member introduction content | Highest average follow rate by content purpose |
| Event Promotion | Implement a phased promotional schedule | 6.08% engagement rate for posts and reels published 4–7 days before events |

### Proposed Event Promotion Schedule

| Timing | Recommended Action |
|---|---|
| 4–7 days before | Publish an initial promotional post or reel to generate awareness |
| 1–3 days before | Publish reminder stories to reinforce event information |
| Event day | Publish a final story reminder with essential event details |

Rather than relying on a single content format, BUJSA should test a diversified content strategy that aligns individual content decisions with specific marketing objectives.

---

## Limitations

- **Sample Size:** The dataset contains 73 observations from a single academic semester, with relatively small samples for certain content categories.
- **Unequal Exposure Periods:** Posts and reels accumulate views over time, while stories generally remain available for 24 hours.
- **Missing Data:** Certain Instagram Insights metrics were unavailable for some observations.
- **Confounding Variables:** Content format, purpose, visual style, member presence, and event popularity may simultaneously influence performance.
- **Observational Data:** The findings represent descriptive associations rather than statistically established or causal relationships.
- **Limited Conversion Tracking:** Event attendance and actual club membership data were unavailable.
- **Observation Independence:** Multiple content pieces may promote the same event, meaning observations are not necessarily independent.

Future research could incorporate additional semesters of data, controlled content experiments, standardized collection periods, and event attendance metrics to evaluate marketing effectiveness more comprehensively.

---

## Conclusion

This project demonstrates how social media analytics can support practical marketing decision-making.

The findings indicate that reels show strong potential for audience discovery and engagement, carousels encourage profile exploration, and member-focused content is consistently associated with higher profile visit rates. Collaborative content demonstrates strong visibility and engagement, while promotional timing analysis suggests potential benefits from a phased event promotion strategy.

By translating real-world social media performance data into actionable recommendations, this project highlights how data analytics can help organizations develop more intentional, audience-centered marketing strategies.

---

## Author

**Mahoko Tsukada**

Boston University | Questrom School of Business

B.S. in Business Administration

Business Analytics

Minor in Violin Performance
