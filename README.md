# Exploring the Personality Traits, Preferences, and Consumption Behavior of Anime Enthusiasts through Survey Analysis
Conducted a quantitative survey analysis of 18–24-year-old anime enthusiasts using one-sample and two-sample t-tests, ANOVA, chi-square/Fisher's exact tests, and standardized multiple linear regression to examine personality, preferences, and merchandise spending.

**Group 7**
- B114020042 Qi Lin (林琦)
- B114020047 Yun-Pei Huang (黄云沛)
- B114020003 Chia-Yu Chung (鍾佳佑)
- B114020040 Yi-Hsuan Chu (朱怡宣)
- B114020021 Wei-Hsuan Lu (呂維軒)
- B114020019 Shih-Chuan Tung (董世詮)
- B114020016 Chien-Wei Tseng (曾健瑋)
- B094030025 Chia-Chen Chu (鞠佳蓁)

---

## 1. Research Overview

### Research Topic
Exploring the Personality Traits, Preferences, and Consumption Behavior of Anime Enthusiasts through Survey Analysis

### Motivation
As the popularity of animation works grows, related merchandise has brought substantial revenue. Therefore, we want to study the relationship between the personality traits, preferences, and consumption behavior of anime lovers.

### Survey Content
1. **Animation:** Selected 10 different animations to survey the level of liking (plus an input box for participants to enter the name of their favorite work).
2. **Personality Traits:** Introverted, cheerful, lively, rational, proactive, shy, careful, cautious, frugal, confident, impulsive, creative, conservative (and optimistic/calm as evaluated in the dataset).
3. **Age:** Focus on the 18–24 demographic.
4. **Living Situation:** Renting a house/alone, school dormitory, living with family (with private space), living with family (without private space).
5. **Preference Reasons:** Drawing style, author/artist, trend, plot, character, theme, worldview.
6. **Spending Categories:** Figures/models/prize figures/dolls, official original manga/novels, official artbooks/setting collections, official physical merchandise (autograph boards, wall scrolls, acrylic stands, keychains, mousepads, etc.), fan-made doujinshi/artbooks, fan-made physical goods (stands, badges, pins), apparel (hats, clothes, bags), collaborative game top-ups, offline physical events, and others.
7. **Total Cost:** Overall expenditure on anime-related works and merchandise.

---

## 2. One-Sample t-Test

A one-sample t-test is a statistical analysis method used to examine whether the mean of a sample significantly differs from a known population mean. In this section, we conduct a one-sample t-test analysis on the average spending amounts of anime enthusiasts aged 18–24 across various consumption categories, as well as on various personality traits.

### 2.1 Average Spending Amounts Across Consumption Categories

* **Preface:** Assume that the average spending in the specified category for the general population is $0$.
* **Hypotheses:**
  * $H_0$: The average spending amounts across various consumption categories for anime enthusiasts aged 18–24 are equivalent to those of the general population.
  * $H_1$: The average spending amounts of anime enthusiasts aged 18–24 across various consumption categories are higher than those of the general population.

#### Results

| Item | Mean | p-value | t-value |
| :--- | :---: | :---: | :---: |
| Models, Prize Figures, Dolls | 2134.95 | $9.21 \times 10^{-10}$ | 6.3244 |
| Official Original Manga & Novels | 1125.674 | $1.593 \times 10^{-13}$ | 7.7339 |
| Official Artbooks & Setting Collections (Print) | 521.4286 | $4.272 \times 10^{-8}$ | 5.6241 |
| Official Original Physical Merchandise | 2405.718 | 0.001774 | 3.1539 |
| Fan-Made Doujinshi & Artbooks (Print) | 710.8638 | 0.03665 | 2.099 |
| Fan-Made Acrylic Stands, Badges, Pins (Physical) | 276.5116 | $1.595 \times 10^{-6}$ | 4.8968 |
| Apparel (Hats, Clothes, Backpacks, etc.) | 473.4884 | $8.902 \times 10^{-11}$ | 6.7244 |
| Collaborative Game Top-Ups | 739.5349 | 0.07931 | 1.7607 |
| Offline Physical Events | 292.1927 | $3.516 \times 10^{-6}$ | 4.7266 |

#### Conclusion & Summary
* Except for **Collaborative Game Top-Ups**, the p-values for all other items are less than the significance level $\alpha = 0.05$, rejecting $H_0$.
* The larger the t-value, the greater the standardized difference between the sample mean and the hypothesized mean. **Official Original Manga & Novels** has the highest t-value ($7.7339$), indicating it is one of the most favored consumption categories. **Collaborative Game Top-Ups** has the lowest t-value ($1.7607$) and fails to reach statistical significance, showing relatively weak appeal.
* **Summary:** Anime enthusiasts aged 18–24 exhibit distinct consumption preferences. Companies can leverage these demand features when developing and marketing related products to achieve better market performance.

---

### 2.2 Personality Traits

* **Preface:** Assume that the average level for these personality traits in the general population is $5$ points.
* **Hypotheses:**
  * $H_0$: Anime enthusiasts aged 18–24 do not exhibit significant differences from the general population in various personality traits.
  * $H_1$: Anime enthusiasts aged 18–24 exhibit significant differences from the general population across various personality traits.

#### Results

| Personality Trait | Mean | p-value | t-value |
| :--- | :---: | :---: | :---: |
| Introverted | 6.249169 | $4.885 \times 10^{-16}$ | 8.5884 |
| Cheerful | 5.847176 | $1.157 \times 10^{-9}$ | 6.2844 |
| Rational | 6.232558 | $< 2.2 \times 10^{-16}$ | 10.631 |
| Proactive | 4.694352 | 0.02194 | -2.3035 |
| Shy | 5.906977 | $4.755 \times 10^{-10}$ | 6.4394 |
| Careful | 5.51495 | $5.04 \times 10^{-5}$ | 4.1134 |
| Cautious | 5.900332 | $8.663 \times 10^{-12}$ | 7.1074 |
| Frugal | 5.451827 | 0.0009372 | 3.342 |
| Confident | 4.754153 | 0.08111 | -1.7502 |
| Optimistic | 5.767442 | $1.07 \times 10^{-6}$ | 4.9809 |
| Calm | 5.767442 | $1.374 \times 10^{-9}$ | 6.2541 |
| Impulsive | 5.139535 | 0.2512 | 1.1497 |
| Conservative | 5.139535 | 0.2727 | 1.0988 |
| Creative | 5.445183 | 0.001057 | 3.3071 |

#### Conclusion & Summary
* Except for **Confident**, **Impulsive**, and **Conservative**, all traits have $p < 0.05$, showing significant differences from the general population.
* Anime enthusiasts aged 18–24 score significantly higher in **Introverted** ($t = 8.5884$), **Rational** ($t = 10.631$), and **Shy** ($t = 6.4394$), while scoring significantly lower in **Proactive** ($t = -2.3035$).
* **Summary:** Anime enthusiasts aged 18–24 exhibit distinct personality characteristics, particularly in being more introverted, rational, and shy compared to the general population.

---

## 3. Two-Sample t-Test: Calm vs. Impulsive Spending Habits

### Introduction & Hypotheses
This study compares the effects of two contrasting personality traits ("Calm" and "Impulsive") on overall expenditure on anime works through an independent samples t-test.
* **Null Hypothesis ($H_0$):** Individuals with impulsive personality traits will have higher expenditures on anime works (or there is no significant difference in higher expenditure).
* **Alternative Hypothesis ($H_1$):** Individuals with impulsive personality traits will not have higher expenditures on anime works.

### Overall Expenditure Results

| Metric | Calm | Impulsive |
| :--- | :---: | :---: |
| **Mean** | 21,728.10 | 52,541.98 |
| **Standard Deviation** | 27,734.52 | 56,793.52 |

* **Test Statistics:** $t = 1.065$, $p = 0.144$.
* Since $p > 0.05$, the difference in total overall spending does not reach statistical significance.

### Category-Specific Breakdown

| Item | Mean (Calm) | Mean (Impulsive) | t-value | p-value |
| :--- | :---: | :---: | :---: | :---: |
| Models, Prize Figures, Dolls | 3514.33 | 3841.76 | -0.1829 | 0.855 |
| Official Original Manga & Novels | 1358.91 | 1436.89 | -0.2023 | 0.840 |
| Official Artbooks & Setting Collections (Print) | 427.78 | 818.83 | -2.1503 | **0.032** |
| Official Physical Merchandise (Autograph Boards, Scrolls, Stands, Keychains, Mousepads, etc.) | 1444.28 | 4484.14 | -2.0159 | **0.045** |
| Fan-Made Doujinshi & Artbooks (Print) | 324.01 | 1346.49 | -1.7396 | 0.084 |
| Fan-Made Acrylic Stands, Badges, Pins (Physical) | 177.98 | 429.98 | -2.4051 | **0.017** |
| Apparel (Hats, Clothes, Backpacks, etc.) | 345.62 | 861.18 | -2.4356 | **0.016** |
| Collaborative Game Top-Ups | 533.66 | 1252.71 | -0.8542 | 0.394 |
| Offline Physical Events | 187.86 | 416.54 | -2.0974 | **0.037** |

### Conclusion & Summary
* Although the average total spending of impulsive individuals ($52,541.98) is higher than that of calm individuals ($21,728.10), high variance prevents total spending from reaching statistical significance ($p > 0.05$).
* However, at the category level, impulsive individuals spend **significantly more** ($p < 0.05$) on:
  1. Official Artbooks & Setting Collections ($p = 0.032$)
  2. Official Physical Merchandise ($p = 0.045$)
  3. Fan-Made Physical Goods ($p = 0.017$)
  4. Apparel ($p = 0.016$)
  5. Offline Physical Events ($p = 0.037$)

---

## 4. ANOVA Analysis

Before conducting single-factor ANOVA, three assumptions were verified: independence, normality, and homogeneity of variance.

### 4.1 Single-Factor Analysis (Categorical): Residential Status vs. Total Expenses
* **Hypotheses:**
  * $H_0$: There is no difference in total expenses due to different living situations.
  * $H_A$: Otherwise.
* **Assumption Checks:** Initial normality and homogeneity tests failed ($p < 0.05$). After applying a logarithmic transformation ($\log$) to the expense data, both normality and homogeneity tests passed ($p > 0.05$).
* **Results:** $F = 6.501$, $p = 0.000269$.
* **Conclusion:** Since $p < 0.05$, we reject $H_0$. Different residential statuses have a significant impact on total expenses (e.g., living with family without private space tends to result in lower spending).

### 4.2 Single-Factor Analysis (Quantitative): Conservatism vs. Total Expenses
* **Hypotheses:**
  * $H_0$: There is no difference in spending based on different levels of conservatism (Low / Medium / High).
  * $H_A$: Otherwise.
* **Assumption Checks:** Numerical conservatism scores were categorized into Low, Medium, and High groups. Normality was satisfied via large sample size, and Levene's test confirmed homogeneity of variance ($p > 0.05$).
* **Results:** $F = 1.041$, $p = 0.354$.
* **Conclusion:** Since $p > 0.05$, we do not reject $H_0$. Different levels of conservatism do not significantly affect total anime expenses.

---

## 5. Chi-Squared & Fisher's Exact Tests

### 5.1 Residential Status vs. Total Expenses
* **Method:** Total expenses were divided into three equal quartiles ("Low", "Medium", "High") and tested against the 4 residential categories.
* **Results:** $\chi^2 = 0.64455$, $df = 6$, $p = 0.9956$.
* **Conclusion:** Do not reject $H_0$; no significant categorical association was found between residential status and expense quartiles.

### 5.2 Personality (Frugality) vs. Total Expenses
* **Method:** Both Frugality and Total Expenses were categorized into "Low", "Medium", and "High" quartiles.
* **Results:** $\chi^2 = 27.907$, $df = 4$, $p = 1.303 \times 10^{-5}$.
* **Conclusion:** Reject $H_0$ ($p < 0.05$). There is a statistically significant relationship between frugality and total expenses.

### 5.3 Preferences (Anime Theme) vs. Total Expenses
* **Method:** Due to expected cell frequency conditions not being met for a standard Chi-squared test, Fisher's Exact Test was applied.
* **Results:** $p = 0.0003343$.
* **Conclusion:** Reject $H_0$ ($p < 0.05$). Preferences for anime themes significantly relate to total expenses. *(Note: Testing the relationship between Anime Themes and Frugality yielded $p = 0.8637$, so a three-way interaction analysis was not pursued).*

---

## 6. Multiple Linear Regression Analysis

All variables were standardized prior to regression analysis to prevent unit scaling issues and multicollinearity errors.

### 6.1 Total Anime Expense vs. Personality Traits

| Variable | Estimate | Std. Error | t-value | $Pr(>\|t\|)$ | Significance |
| :--- | :---: | :---: | :---: | :---: | :---: |
| (Intercept) | 15727.76 | 1838.32 | 8.556 | $7.63 \times 10^{-16}$ | *** |
| Introverted | 3748.72 | 2326.59 | 1.611 | 0.1082 | |
| Cheerful | -4682.76 | 2679.52 | -1.748 | 0.0816 | |
| Rational | -99.51 | 2318.68 | -0.043 | 0.9658 | |
| Proactive | -2803.89 | 2520.11 | -1.113 | 0.2668 | |
| **Shy** | **-6933.56** | **2676.87** | **-2.590** | **0.0101** | ***** |
| Careful | 4252.94 | 2830.25 | 1.503 | 0.1340 | |
| Cautious | -3064.35 | 2997.37 | -1.022 | 0.3075 | |
| **Frugal** | **-5602.44** | **2123.79** | **-2.638** | **0.0088** | ****** |
| Confident | -3492.39 | 2932.04 | -1.191 | 0.2346 | |
| Optimistic | 1549.57 | 2805.38 | 0.552 | 0.5811 | |
| Calm | 2313.75 | 2617.60 | 0.884 | 0.3775 | |
| **Impulsive** | **4611.06** | **2221.54** | **2.076** | **0.0388** | ***** |
| Conservative | 2061.31 | 2168.69 | 0.950 | 0.3427 | |
| **Creative** | **4854.86** | **2080.58** | **2.333** | **0.0203** | ***** |

* **Model Fit:** Multiple $R^2 = 0.1044$, Adjusted $R^2 = 0.05991$, $F = 2.348$, $p = 0.004362$.
* **Key Findings:** **Creativity** and **Impulsiveness** have significant positive effects on total anime spending, while **Shyness** and **Frugality** have significant negative effects.

### 6.2 Total Expense on Chosen Anime vs. Personality Traits

| Variable | Estimate | Std. Error | t-value | $Pr(>\|t\|)$ | Significance |
| :--- | :---: | :---: | :---: | :---: | :---: |
| (Intercept) | 6394.710 | 660.232 | 9.686 | $< 2 \times 10^{-16}$ | *** |
| **Introverted** | **2497.032** | **835.593** | **2.988** | **0.00305** | ****** |
| Cheerful | -1316.263 | 962.350 | -1.368 | 0.17248 | |
| Rational | -506.202 | 832.752 | -0.608 | 0.54376 | |
| Proactive | -3.237 | 905.096 | -0.004 | 0.99715 | |
| **Shy** | **-2656.003** | **961.397** | **-2.763** | **0.00611** | ****** |
| Careful | 1305.606 | 1016.482 | 1.284 | 0.20004 | |
| Cautious | -172.045 | 1076.505 | -0.160 | 0.87314 | |
| **Frugal** | **-3170.787** | **762.758** | **-4.157** | **$4.28 \times 10^{-5}$** | ******* |
| **Confident** | **-2146.777** | **1053.041** | **-2.039** | **0.04242** | ***** |
| Optimistic | 1316.543 | 1007.550 | 1.307 | 0.19239 | |
| Calm | -665.820 | 940.110 | -0.708 | 0.47938 | |
| Impulsive | 1265.435 | 797.865 | 1.586 | 0.11385 | |
| Conservative | 45.404 | 778.885 | 0.058 | 0.95356 | |
| Creative | 215.806 | 747.241 | 0.289 | 0.77294 | |

* **Model Fit:** Multiple $R^2 = 0.1578$, Adjusted $R^2 = 0.116$, $F = 3.774$, $p = 7.578 \times 10^{-6}$.
* **Key Findings:** **Introversion** positively impacts spending on a specific chosen anime, whereas **Shyness**, **Frugality**, and **Confidence** negatively impact it.

### 6.3 Total Expense on Chosen Anime vs. Preference Factors

| Variable | Estimate | Std. Error | t-value | $Pr(>\|t\|)$ | Significance |
| :--- | :---: | :---: | :---: | :---: | :---: |
| (Intercept) | 6394.71 | 681.93 | 9.377 | $< 2 \times 10^{-16}$ | *** |
| Drawing Style | -22.27 | 801.85 | -0.028 | 0.977866 | |
| **Author / Artist** | **2743.97** | **800.41** | **3.428** | **0.000696** | ******* |
| **Plot** | **-1620.90** | **809.66** | **-2.002** | **0.046225** | ***** |
| **Character** | **1964.66** | **785.94** | **2.500** | **0.012982** | ***** |
| Worldview | -912.23 | 762.18 | -1.197 | 0.232342 | |
| **Trend** | **-1466.08** | **712.48** | **-2.058** | **0.040514** | ***** |
| Theme | -15.16 | 716.22 | -0.021 | 0.983126 | |

* **Model Fit:** Multiple $R^2 = 0.07923$, Adjusted $R^2 = 0.05693$, $F = 3.553$, $p = 0.001112$.
* **Key Findings:** Preference for the **Author/Artist** and **Characters** drives higher spending. Conversely, preference for **Plot** and **Trends** correlates with lower spending—likely because plot-focused viewers tend to rewatch the series rather than buy physical merchandise, while trend-followers move on quickly.

### 6.4 Preference Scores on Chosen Anime vs. Personality Traits (Significant Predictors)

| Preference Target | Significant Predictors | Estimate | t-value | Predictor p-value | Model $R^2$ | Model p-value |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| **1. Drawing Style** | Confidence<br>Impulsive | 0.48189<br>0.35238 | 2.959<br>2.856 | 0.00335<br>0.00461 | 0.112 | **0.001932** |
| **2. Author / Artist** | Rational<br>Impulsive | 0.53357<br>0.41366 | 2.598<br>2.102 | 0.00987<br>0.03642 | 0.08895 | **0.02031** |
| **3. Plot** | Confidence | 0.35903 | 2.296 | 0.0224 | 0.07152 | 0.09258 |
| **4. Character** | Frugal<br>Creative | -0.17042<br>0.23878 | -2.079<br>2.974 | 0.0385<br>0.0032 | 0.07062 | 0.09944 |
| **5. Worldview** | Creative | 0.38241 | 2.997 | 0.00297 | 0.06605 | 0.1407 |
| **6. Trend** | Proactive (Initiative) | 0.48689 | 2.064 | 0.040 | 0.0741 | 0.07524 |
| **7. Theme** | Impulsive | 0.44096 | 2.303 | 0.0220 | 0.05937 | 0.2245 |

* **Summary of Regression Analysis:** Only **Drawing Style** and **Author/Artist** produced statistically significant overall regression models ($p < 0.05$). Notably, both *Rational* and *Impulsive* traits positively predict preference for the Author/Artist, suggesting two distinct viewer segments (impulsive fans attracted immediately to an artist's style vs. rational fans who evaluate creators thoroughly). Across all regression models, $R^2$ values remain low ($\le 0.1578$), indicating that consumer spending and preferences are complex and influenced by many additional external factors beyond personality alone.

---

## 7. Overall Conclusion & Literature Comparison

### Key Takeaways
1. **Consumption Preferences:** Anime enthusiasts aged 18–24 show strong spending across almost all merchandise categories except collaborative game top-ups. Companies should target these core categories (especially official manga/novels and physical merchandise) when developing marketing strategies.
2. **Comparison with Domestic Literature:** Our findings align with *"A Study on the Consumption Behavior of Japanese Anime by University Anime Clubs in Northern Taiwan"* (`北部大學動漫社團近用日本動漫之消費行為研究`), which found that students purchase anime peripheral products at higher rates than white-collar workers (accounting for 53.6% of surveyed buyers, with over 90% of students agreeing they purchase derivative merchandise and 83.7% reporting that character merchandise stimulates purchase desire).
3. **Personality Profile & Literature Comparison:** Anime enthusiasts aged 18–24 are significantly more **introverted**, **rational**, and **shy** than the general population. Furthermore, **creativity** and **impulsiveness** drive higher total spending, whereas **shyness** and **frugality** reduce it. This aligns with *"Pale and Geeky: Prevailing Stereotypes of Anime Fans"*, which confirmed via one-sample t-tests ($N = 146$) that anime fans are strongly associated with introversion (lower extraversion, $M = 3.41, p < .001$) and openness/creativity ($M = 4.92, p < .001$).

---

## 8. References

* **Chi-Square & Fisher's Exact Test:**
  * [Yongxi Stat - Chi-Squared Test of Independence in R](https://www.yongxi-stat.com/thechisquaredtestofindependence-r/)
  * [RPubs - Chi-Square Analysis](https://rpubs.com/agogonono/754226)
  * [Yongxi Stat - Goodness of Fit Test in R](https://www.yongxi-stat.com/test-of-goodness-of-fit-r/)
  * [Wenwu53 - R Chi-Square](https://wenwu53.com/r-chi-square/)
  * [Zhihu - Chi-Square Guide](https://zhuanlan.zhihu.com/p/42803826)
  * [TMU Web Stat - Chi2 Goodness](http://rweb.tmu.edu.tw/stat/step1.php?method=chi2_test_goodness)
  * [iT邦幫忙 - Chi-Square Article](https://ithelp.ithome.com.tw/m/articles/10303428)
  * [Haosquare - Chi-Squared Test](https://haosquare.com/chi-squared-test/)
* **Multiple Regression & SPSS:**
  * [Yongxi Stat - Multiple Regression Analysis](https://www.yongxi-stat.com/multiple-regression-analysis/)
* **ANOVA:**
  * [R-Stat - ANOVA](https://r-stat.neocities.org/anova)
  * [Qualtrics - Research ANOVA](https://www.qualtrics.com/hk/experience-management/research/anova/)
* **Literature Review:**
  * [NTNU Institutional Repository - Consumption Behavior of Japanese Anime](https://api.lib.ntnu.edu.tw:8443/server/api/core/bitstreams/48a33107-9911-480c-b7f5-193be0a62b39/content)
  * [Academia.edu - Pale and Geeky: Prevailing Stereotypes of Anime Fans](https://www.academia.edu/24286823/Pale_and_Geeky_Prevailing_Stereotypes_of_Anime_Fans)
