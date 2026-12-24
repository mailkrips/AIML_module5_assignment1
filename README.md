### Will the Customer Accept the Coupon?

#### 1 Objective
The primary objective of this notebook is to analyze and distinguish between customers who accept a driving coupon versus those who do not. By leveraging visualizations and exploratory data analysis (EDA), this project aims to identify the key demographic, contextual, and coupon-specific factors that influence coupon acceptance rates. The analysis specifically focuses on investigating **Bar** and **Coffee House** coupons to build actionable insights and predictive intuition for marketing campaigns.

#### 2 Summary of findings
##### 2.1 Bar coupons
Based on analysis, it can be observed that there is higher likelihood of bar coupons being accepted among groups (1) drivers who are between the age of 21 to 30  and (2) No kid passengers riding with them. The mentioned groups are likely to accept coupon only if they have been to a bar atleast once.
##### 2.2 Coffee Coupons
Following observations came out of coffee coupon data anaysis:
- Most of the coffee coupons are getting accepted during the 10am and 2pm slots. Majority of these coupons are being accepted by occupations listed in [plot](https://github.com/mailkrips/AIML_module5_assignment1/blob/main/images/acceptance_by_time_and_occupation.png).
- If a driver has been to Coffee House more than 1 time, their acceptance percentage is 65% or higher. This should be a good target category.
- If coupon is for a coffee shop located 15 mins or lesser then, the acceptance rate is much higher. Given most of the acceptance are during midday(10 am or 2pm), it makes sense that most drivers are just taking a break from work with a coffee and hence would prefer going to a closer cafe.
- Even though people driving in same direction have shown much higher acceptance they only represent 1/7th of the targeted group. This is probably good target group in the future campaigns.
- Significantly higher acceptance rate is seen for coupons expiring in 1d(compared to expiring in 2hrs). This is inspite of most drivers are in "not urgent" category. It would be good to have data points to see if these drivers are actually using the coupon or are only accepting it.
- People above the age of 30 represent 50% of the coffee_data. Yet as the age increases, there is a decline in acceptance. Is there a different means to deliver coupon to older age category?
- Below 21 age group has close to 70% acceptance. Yet only 180 coupons were targeted at this group compared to the total 3990. Should this group be targeted more?

#### 3 Project files along with description
| Name | Type | Description | Location |
| :--- | :--- | :--- | :--- |
| **prompt.ipynb** | Notebook | The main interactive Jupyter notebook containing data cleaning, exploratory analysis, visualization code, and logical insights. | [prompt.ipynb](https://github.com/mailkrips/AIML_module5_assignment1/blob/main/prompt.ipynb) |
| **coupons.csv** | Dataset | The comma-separated values file containing user, contextual, and coupon characteristics. | [coupons.csv](https://github.com/mailkrips/AIML_module5_assignment1/blob/main/data/coupons.csv) |
| **coupon_type.png** | Image | Bar plot displaying the overall frequency distribution of different coupon types delivered. | [coupon_type.png](https://github.com/mailkrips/AIML_module5_assignment1/blob/main/images/coupon_type.png) |
| **temp_dist.png** | Image | Histogram displaying the distribution of temperature values recorded during coupon deliveries. | [temp_dist.png](https://github.com/mailkrips/AIML_module5_assignment1/blob/main/images/temp_dist.png) |
| **visualizing_columns_part1.png** | Image | Stacked bar charts displaying coupon acceptance rates grouped by various user demographics (Part 1). | [visualizing_columns_part1.png](https://github.com/mailkrips/AIML_module5_assignment1/blob/main/images/visualizing_columns_part1.png) |
| **visualizing_columns_part2.png** | Image | Stacked bar charts displaying coupon acceptance rates grouped by context and driver habits (Part 2). | [visualizing_columns_part2.png](https://github.com/mailkrips/AIML_module5_assignment1/blob/main/images/visualizing_columns_part2.png) |
| **non_urgent_place_plot.png** | Image | Distribution of accepted coffee coupons for non-urgent trips, grouped by time and top occupations. | [non_urgent_place_plot.png](https://github.com/mailkrips/AIML_module5_assignment1/blob/main/images/non_urgent_place_plot.png) |
| **driving_with_friends_or_partners.png** | Image | Bar plot showing accepted coffee coupons when driving with friends or partners relative to the time of day. | [driving_with_friends_or_partners.png](https://github.com/mailkrips/AIML_module5_assignment1/blob/main/images/driving_with_friends_or_partners.png) |
| **percent_student_unemployed.png** | Image | Bar plot visualizing the proportion of students and unemployed drivers accepting coffee coupons when with friends. | [percent_student_unemployed.png](https://github.com/mailkrips/AIML_module5_assignment1/blob/main/images/percent_student_unemployed.png) |
| **midday_occupation_acceptance.png** | Image | Horizontal bar plot showcasing coffee coupon acceptance rate by driver occupation during midday hours (10 AM & 2 PM). | [midday_occupation_acceptance.png](https://github.com/mailkrips/AIML_module5_assignment1/blob/main/images/midday_occupation_acceptance.png) |
| **acceptance_by_time_and_occupation.png** | Image | Detailed comparative bar plot comparing 10 AM vs 2 PM coffee coupon acceptance rate across top occupations. | [acceptance_by_time_and_occupation.png](https://github.com/mailkrips/AIML_module5_assignment1/blob/main/images/acceptance_by_time_and_occupation.png) |
