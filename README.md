# Hotel Booking Cancellation & Revenue Analysis

## 1. Project Overview

This project analyzes 36,275 hotel reservations to identify booking cancellation patterns, evaluate their potential financial impact, and develop data-driven customer retention strategies.

Using Microsoft Excel, Power Query, Power BI, and DAX, I performed data cleaning, data validation, exploratory data analysis, KPI development, and interactive dashboard design.

The analysis focuses on booking behavior, customer loyalty, booking lead time, market segments, room types, and estimated revenue associated with canceled and non-canceled reservations.

The main objective is to transform raw reservation data into actionable business insights that could support hotel management in reducing cancellations, improving customer retention, and protecting potential revenue.

---

## 2. Business Problem

Hotel cancellations can create significant operational and financial challenges, including:

- Potential revenue loss.
- Unoccupied rooms.
- Reduced revenue predictability.
- Difficulties in demand forecasting.
- Inefficient resource allocation.
- Increased customer acquisition and retention costs.

Understanding the characteristics associated with cancellations can help hotel managers develop more effective customer retention and revenue management strategies.

---

## 3. Business Objectives

- Identify patterns associated with booking cancellations.
- Evaluate the potential financial impact of canceled reservations.
- Understand customer behavior and loyalty.
- Investigate the relationship between booking lead time and cancellation rates.
- Compare cancellation performance across market segments.
- Identify room types with greater financial exposure.
- Investigate monthly cancellation patterns.
- Develop targeted customer retention strategies.
- Support business decision-making through interactive dashboards.

---

## 4. Dataset Description

The dataset contains historical hotel reservation information, including customer characteristics, booking details, accommodation preferences, and reservation outcomes.

| Dataset Characteristic | Description |
|---|---|
| Total Reservations | 36,275 |
| Original Variables | 19 |
| Analysis Period | July 2017 – December 2018 |
| Canceled Reservations | 11,885 |
| Non-Canceled Reservations | 24,390 |
| Data Type | Structured historical reservation data |
| Unit of Analysis | Individual hotel reservation |

### Main Variables

| Variable | Description |
|---|---|
| Booking_ID | Unique reservation identifier |
| no_of_adults | Number of adult guests |
| no_of_children | Number of children |
| no_of_weekend_nights | Number of weekend nights reserved |
| no_of_week_nights | Number of weekday nights reserved |
| type_of_meal_plan | Selected meal plan |
| required_car_parking_space | Parking space requirement |
| room_type_reserved | Reserved room category |
| lead_time | Number of days between booking and planned arrival |
| arrival_year | Scheduled arrival year |
| arrival_month | Scheduled arrival month |
| arrival_date | Scheduled arrival day |
| market_segment_type | Booking market segment |
| repeated_guest | Returning guest indicator |
| no_of_previous_cancellations | Previous canceled reservations |
| no_of_previous_bookings_not_canceled | Previous non-canceled reservations |
| avg_price_per_room | Average room price associated with the reservation |
| no_of_special_requests | Number of special requests |
| booking_status | Reservation outcome |

### Dataset Reference & License

- **Dataset:** Hotel Reservations Classification Dataset
- **Source:** Kaggle
- **Publisher:** Ahsan81
- **Dataset Link:** [Hotel Reservations Classification Dataset](https://www.kaggle.com/datasets/ahsan81/hotel-reservations-classification-dataset)
- **License:** [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/)

The original dataset was modified for analytical purposes, including data cleaning, validation, transformation, feature engineering, customer segmentation, and financial calculations.

All data transformations, dashboard development, business insights, and strategic recommendations were developed by Yara Werneck Fulgoni.

This project is independently developed and is not endorsed by the original dataset publisher.

---

## 5. Tools & Technologies

| Tool | Application |
|---|---|
| Microsoft Excel | Initial data exploration, preparation, and validation |
| Power Query | Data cleaning, transformation, and preparation |
| Microsoft Power BI | Data analysis and interactive dashboard development |
| DAX | Calculated columns, measures, and KPI development |
| GitHub | Project documentation and portfolio presentation |

---

## 6. Project Methodology

The project followed a structured analytical workflow:

1. Business problem definition.
2. Initial data exploration.
3. Data quality assessment.
4. Data cleaning and validation.
5. Feature engineering.
6. Exploratory data analysis.
7. DAX measure development.
8. Interactive dashboard development.
9. Business insight identification.
10. Strategic recommendation development.
11. Dashboard validation and documentation.

---

## 7. Data Cleaning & Preparation

Data quality was assessed before developing the analytical model.

### Data Quality Assessment

The following aspects were investigated:

- Missing values.
- Duplicate reservation identifiers.
- Invalid arrival dates.
- Negative lead-time values.
- Zero-price reservations.
- Guest quantity inconsistencies.
- Unusual reservation characteristics.
- Potential outliers.
- Data types and formatting consistency.

### Price Validation

Reservations with zero room prices were investigated separately.

Instead of automatically treating all zero-price reservations as errors, the analysis considered the possibility of complimentary bookings.

Price validation was used to distinguish valid positive prices from records requiring additional investigation.

Financial measures were calculated using records classified as having valid prices.

### Date Validation

Arrival dates were constructed using the available year, month, and day fields.

Invalid calendar dates, including February 29, 2018, were identified during the validation process.

Date validation indicators were used to distinguish valid dates from records requiring further investigation.

### Lead Time Validation

Lead-time values were reviewed to identify potentially inconsistent records and unusually long booking periods.

Extreme values were not automatically considered invalid, since customers may legitimately make reservations far in advance.

### Guest and Stay Validation

Guest quantities and planned accommodation durations were investigated to identify potential inconsistencies and unusual reservation characteristics.

### Feature Engineering

Additional analytical fields were developed to support data validation, customer segmentation, and financial analysis.

These included:

- Price validation indicators.
- Date validation indicators.
- Guest validation indicators.
- Stay duration information.
- Estimated booking value.
- Cancellation indicators.
- Lead-time categories.
- Customer classifications.
- Stay classifications.

Validation indicators helped preserve data quality transparency rather than automatically removing every unusual observation.

---

## 8. Key Performance Indicators

| KPI | Result |
|---|---:|
| Total Bookings | 36,275 |
| Canceled Bookings | 11,885 |
| Non-Canceled Bookings | 24,390 |
| Cancellation Rate | 32.76% |
| Average Room Price | 105.00 |
| Estimated Revenue | 7.05M |
| Potential Revenue Loss | 4.30M |
| Total Potential Booking Value | 11.35M |
| Potential Revenue Loss Rate | 37.9% |

Financial values are presented in the dataset's original monetary units because the currency has not been independently confirmed.

### Financial Definitions

**Estimated Revenue:** Estimated booking value associated with non-canceled reservations.

**Potential Revenue Loss:** Estimated booking value associated with canceled reservations.

**Estimated Booking Value:** Average room price multiplied by the total number of planned nights.

**Potential Revenue Loss Rate:** Potential revenue loss divided by the combined estimated value of canceled and non-canceled reservations.

These indicators represent estimated booking values rather than confirmed accounting revenue or actual financial losses.

---

## 9. DAX Measures

The analytical model uses DAX measures to calculate business performance indicators dynamically.

### Total Bookings

```dax
Total Bookings =
DISTINCTCOUNT('hotel_reservations_clean'[Booking_ID])
```

### Canceled Bookings

```dax
Canceled Bookings =
CALCULATE(
    [Total Bookings],
    'hotel_reservations_clean'[booking_status] = "Canceled"
)
```

### Cancellation Rate

```dax
Cancellation Rate =
DIVIDE(
    [Canceled Bookings],
    [Total Bookings],
    0
)
```

### Average Room Price

```dax
Average Room Price =
CALCULATE(
    AVERAGE('hotel_reservations_clean'[avg_price_per_room]),
    'hotel_reservations_clean'[price_validation] = "Valid"
)
```

### Average Lead Time

```dax
Average Lead Time =
AVERAGE('hotel_reservations_clean'[lead_time])
```

### Average Length of Stay

```dax
Average Length of Stay =
AVERAGEX(
    'hotel_reservations_clean',
    'hotel_reservations_clean'[no_of_week_nights] +
    'hotel_reservations_clean'[no_of_weekend_nights]
)
```

### Estimated Revenue

```dax
Estimated Revenue =
CALCULATE(
    SUMX(
        'hotel_reservations_clean',
        'hotel_reservations_clean'[avg_price_per_room] *
        (
            'hotel_reservations_clean'[no_of_week_nights] +
            'hotel_reservations_clean'[no_of_weekend_nights]
        )
    ),
    'hotel_reservations_clean'[booking_status] = "Not_Canceled",
    'hotel_reservations_clean'[price_validation] = "Valid"
)
```

### Potential Revenue Loss

```dax
Potential Revenue Loss =
CALCULATE(
    SUMX(
        'hotel_reservations_clean',
        'hotel_reservations_clean'[avg_price_per_room] *
        (
            'hotel_reservations_clean'[no_of_week_nights] +
            'hotel_reservations_clean'[no_of_weekend_nights]
        )
    ),
    'hotel_reservations_clean'[booking_status] = "Canceled",
    'hotel_reservations_clean'[price_validation] = "Valid"
)
```

### Potential Revenue Loss Rate

The following calculation expresses the proportion of total potential booking value associated with cancellations.

```dax
Revenue Loss Rate =
DIVIDE(
    [Potential Revenue Loss],
    [Estimated Revenue] + [Potential Revenue Loss],
    0
)
```

---

## 10. Dashboard Overview

The Power BI report contains four interactive analytical pages designed to support different business perspectives.

### Page 1 — Executive Overview

Provides a high-level overview of reservation performance and potential financial exposure.

Main indicators:

- Total bookings.
- Canceled bookings.
- Cancellation rate.
- Average room price.
- Estimated revenue.
- Potential revenue loss.

![Executive Overview](images/executive_overview.png)

### Page 2 — Cancellation Analysis

Investigates the characteristics associated with canceled and non-canceled reservations.

Main analytical areas:

- Average room price.
- Average length of stay.
- Average booking lead time.
- Cancellation rates by market segment.
- Differences in reservation characteristics.

![Cancellation Analysis](images/cancellation_analysis.png)

### Page 3 — Customer & Booking Behavior

Explores customer loyalty, booking behavior, and cancellation patterns.

Main analytical areas:

- Returning versus non-returning guests.
- Cancellation rates by lead-time category.
- Booking volume.
- Potential financial exposure by lead-time category.
- Monthly cancellation patterns.

![Customer and Booking Behavior](images/customer_booking_behavior.png)

### Page 4 — Revenue Analysis

Evaluates estimated revenue and potential financial exposure across different business categories.

Main analytical areas:

- Estimated revenue by market segment.
- Potential revenue loss by market segment.
- Financial performance by room type.
- Cancellation rates by room type.
- Average room prices.
- Potential revenue loss rate.

![Revenue Analysis](images/revenue_analysis.png)

### Dashboard Interactivity

The report incorporates interactive visualizations, filters, cross-filtering, and tooltips, allowing users to investigate booking behavior and financial performance across different customer and reservation categories.

---

## 11. Key Business Findings

### Insight 1 — Overall Cancellation Rate

Approximately 33 out of every 100 hotel reservations are canceled.

The overall cancellation rate of 32.76% highlights the importance of developing effective cancellation prevention and customer retention strategies.

### Insight 2 — Room Price and Cancellations

| Booking Status | Average Room Price |
|---|---:|
| Canceled | 111 |
| Non-Canceled | 102 |

Canceled reservations have an average room price approximately 8.8% higher than non-canceled reservations.

This difference suggests that cancellations may have a disproportionate financial impact when higher-value reservations are involved.

However, the analysis does not establish that higher prices cause cancellations.

### Insight 3 — Length of Stay

| Booking Status | Average Planned Stay |
|---|---:|
| Canceled | 3.3 nights |
| Non-Canceled | 2.9 nights |

Canceled reservations are associated with longer planned stays.

Higher room prices combined with longer accommodation periods may help explain the financial exposure associated with canceled bookings.

### Insight 4 — Booking Lead Time

| Booking Status | Average Lead Time |
|---|---:|
| Canceled | 139 days |
| Non-Canceled | 59 days |

Canceled reservations are made substantially further in advance.

Customers who book earlier may experience more changes in travel plans, financial circumstances, or accommodation preferences before their scheduled arrival.

These explanations represent business hypotheses rather than confirmed causal relationships.

### Insight 5 — Market Segment Performance

| Market Segment | Cancellation Rate |
|---|---:|
| Online | 36.51% |
| Offline | 29.95% |
| Aviation | 29.60% |
| Corporate | 10.91% |

The online segment presents the highest cancellation rate among the displayed market segments.

Corporate reservations present a considerably lower cancellation rate.

Possible explanations include:

- Differences in booking flexibility.
- Professional travel commitments.
- Corporate agreements.
- Customer loyalty.
- Differences in promotional incentives.
- Differences in customer relationships.

Additional information would be required to validate these hypotheses.

### Insight 6 — Customer Loyalty

| Customer Type | Cancellation Rate |
|---|---:|
| Returning Guests | 1.72% |
| Non-Returning Guests | Approximately 33.6% |

Returning guests present a substantially lower cancellation rate.

The cancellation rate among non-returning guests is approximately 19.5 times higher than that of returning guests.

This finding suggests that customer retention and loyalty initiatives deserve further investigation as potential cancellation prevention strategies.

### Insight 7 — Lead-Time Categories

Reservations were classified into five lead-time categories.

| Lead-Time Category | Booking Advance |
|---|---|
| Last-Minute | 0–7 days |
| Short-Term | 8–30 days |
| Medium-Term | 31–90 days |
| Long-Term | 91–180 days |
| Very Long-Term | More than 180 days |

Cancellation rates increase progressively across the lead-time categories.

Reservations made more than 180 days in advance present the highest observed cancellation rate, approximately 74%.

Lead time therefore represents an important indicator for identifying reservations with elevated cancellation risk.

### Insight 8 — Cancellation Concentration

Reservations made more than 90 days in advance account for approximately 62.17% of all cancellations.

| Lead-Time Category | Canceled Bookings |
|---|---:|
| Long-Term | 3,490 |
| Very Long-Term | 3,899 |
| Combined | 7,389 |

The Very Long-Term category presents both a higher cancellation rate and a higher number of canceled reservations than the Long-Term category.

These categories represent important opportunities for targeted cancellation prevention initiatives.

### Insight 9 — Financial Impact by Lead Time

| Lead-Time Category | Potential Revenue Loss |
|---|---:|
| Long-Term | 1.33M |
| Very Long-Term | 1.25M |

Although the Very Long-Term category presents a higher cancellation rate, the Long-Term category generates greater potential revenue loss.

Differences in average room prices and planned accommodation duration may help explain this result.

This demonstrates why business decisions should consider both cancellation probability and potential booking value.

Prioritizing customers exclusively according to cancellation rates may overlook reservations with greater financial exposure.

### Insight 10 — Monthly Cancellation Patterns

The dataset covers 18 months, from July 2017 to December 2018.

Monthly cancellation patterns differ considerably between the two years.

Potential factors influencing monthly cancellations may include:

- School vacations.
- Weather conditions.
- Changes in holiday plans.
- Competitive accommodation prices.
- Promotional offers from other hotels.
- Changes in customer travel preferences.

However, the available historical period is insufficient to establish a consistent annual seasonal pattern.

Additional historical data would be necessary to validate seasonality and support more reliable forecasting and business decisions.

### Insight 11 — Online Market Segment

| Financial Indicator | Online | Offline |
|---|---:|---:|
| Estimated Revenue | 4.89M | 1.86M |
| Potential Revenue Loss | 3.32M | 0.89M |

The online segment is the largest source of estimated revenue but also represents the greatest potential revenue loss associated with cancellations.

Compared with the offline segment, online reservations generate approximately:

- 2.64 times more estimated revenue.
- 3.71 times more potential revenue loss.

Rather than reducing investment in the online segment, the hotel should focus on protecting its revenue potential through targeted cancellation prevention strategies.

### Insight 12 — Room Type Performance

| Indicator | Room Type 1 | Room Type 6 |
|---|---:|---:|
| Total Bookings | 28,130 | 966 |
| Cancellation Rate | 32.25% | 42.03% |
| Average Room Price | 97.26 | 185.28 |
| Estimated Revenue | 4.93M | 282.43K |
| Potential Revenue Loss | 2.86M | 282.62K |

Room Type 1 generates the highest estimated revenue and potential revenue loss, primarily associated with its high booking volume.

Room Type 6 presents a higher average room price and cancellation rate, with potential revenue loss slightly exceeding its estimated revenue.

These findings suggest that different room categories may require different customer retention strategies.

High-volume room categories and higher-priced accommodation categories should not necessarily receive identical promotional incentives.

### Insight 13 — Disproportionate Financial Impact

Approximately 33% of reservations are canceled, but these cancellations represent nearly 38% of the total potential booking value.

| Indicator | Percentage |
|---|---:|
| Cancellation Rate | 32.76% |
| Potential Revenue Loss Rate | Approximately 37.9% |

Higher average room prices and longer planned stays among canceled reservations may help explain this difference.

Cancellation prevention strategies should therefore consider both reservation volume and potential financial impact.

---

## 12. Business Recommendations

Based on the analytical findings, the following strategies are proposed to improve customer retention and reduce potential financial exposure.

These recommendations represent business initiatives to be tested rather than interventions whose effectiveness has already been established.

### Recommendation 1 — Target High-Risk Reservations

Develop targeted cancellation prevention strategies for reservations made more than 90 days in advance, particularly those made more than 180 days before arrival.

Potential initiatives include:

- Personalized booking confirmation messages.
- Periodic communication before arrival.
- Reservation reminders.
- Exclusive promotional offers.
- Personalized accommodation updates.
- Early identification of reservations requiring additional attention.

Investment decisions should consider cancellation rates, booking volume, and potential revenue loss.

### Recommendation 2 — Strengthen the Online Market Segment

Maintain investment in the online segment while developing strategies to reduce its financial exposure.

Potential initiatives include:

- Personalized and human-centered customer communication.
- Targeted promotional offers.
- Exclusive accommodation benefits.
- Hotel amenity discounts.
- Room upgrade opportunities.
- Customer loyalty incentives.

The objective is to protect the segment's revenue potential rather than reduce participation in the hotel's largest booking channel.

### Recommendation 3 — Develop Room-Specific Retention Strategies

Different room categories may require different customer retention approaches.

#### High-Volume Room Categories

For categories such as Room Type 1:

- Improve personalized customer service.
- Promote hotel amenities.
- Offer targeted service discounts.
- Provide promotional accommodation packages.
- Strengthen communication before arrival.

#### Higher-Priced Room Categories

For categories such as Room Type 6:

- Offer exclusive loyalty benefits.
- Provide personalized accommodation experiences.
- Offer future room upgrades.
- Consider additional guest privileges for future stays, subject to hotel policies.

These initiatives could encourage customer retention without relying exclusively on price reductions.

### Recommendation 4 — Develop a Customer Loyalty Strategy

Returning guests demonstrate considerably lower cancellation rates.

The hotel should investigate customer retention initiatives across the entire customer journey.

#### Before the Stay

- Send personalized booking confirmation messages.
- Provide human-centered customer support.
- Offer room video tours.
- Share information about hotel amenities and local attractions.
- Recognize returning guests with personalized messages.
- Offer exclusive room upgrades or welcome benefits.

#### During the Stay

- Provide complimentary drinks or selected amenities.
- Offer transportation or transfer benefits when financially feasible.
- Recognize returning guests through personalized services.
- Introduce exclusive benefits for future reservations.

#### After the Stay

- Maintain personalized communication after departure.
- Request customer feedback.
- Offer targeted promotions for future visits.
- Provide opportunities for upgrades to the next room category.
- Encourage customers to return through loyalty initiatives.

The objective is to strengthen customer relationships throughout the entire customer journey rather than focusing exclusively on the booking transaction.

### Recommendation 5 — Prioritize Financial Exposure

Cancellation prevention resources should be allocated using multiple business indicators.

These may include:

- Cancellation rate.
- Number of reservations.
- Estimated booking value.
- Potential revenue loss.
- Customer loyalty.
- Room category.
- Booking lead time.

A combined approach may help management identify reservations where retention efforts could generate greater financial benefits.

### Recommendation 6 — Monitor Strategy Effectiveness

The hotel should establish performance indicators to evaluate whether the proposed initiatives generate measurable business improvements.

| Performance Indicator | Business Purpose |
|---|---|
| Cancellation Rate | Monitor cancellation performance |
| Repeat Guest Rate | Evaluate customer retention |
| Estimated Revenue | Monitor booking value performance |
| Potential Revenue Loss | Evaluate financial exposure |
| Promotional Costs | Monitor the cost of customer incentives |
| Loyalty Program Costs | Evaluate program sustainability |
| Customer Return Rate | Measure repeat customer behavior over time |
| Return on Investment (ROI) | Evaluate financial effectiveness |

Where feasible, the hotel should compare customer groups receiving different retention initiatives and monitor changes over time.

The objective is to determine whether the financial benefits generated by these initiatives justify their implementation costs.

---

## 13. Data Limitations

Several limitations should be considered when interpreting the results.

### Limited Historical Coverage

The dataset covers only 18 months.

This period is insufficient to establish reliable annual seasonal patterns or develop robust long-term forecasts.

### Descriptive Rather Than Causal Analysis

The project identifies associations between reservation characteristics and cancellation behavior.

However, these associations do not establish causality.

Additional research would be necessary to determine the actual reasons customers cancel their reservations.

### Estimated Financial Values

Estimated revenue and potential revenue loss are calculated using average room prices and planned accommodation duration.

The dataset does not provide complete information about:

- Actual payments received.
- Refunds.
- Cancellation fees.
- Resold rooms.
- Operational costs.
- Taxes.
- Profit margins.

Consequently, potential revenue loss should not be interpreted as confirmed financial loss.

### Currency Information

The original currency associated with the financial variables has not been independently confirmed.

Financial results are therefore presented in the dataset's original monetary units.

### Customer-Level Information

The available information is insufficient to track individual customer relationships and retention performance over extended periods.

Additional customer-level historical data would support more comprehensive loyalty analysis.

### External Factors

The dataset does not provide sufficient information about:

- Weather conditions.
- Competitor prices.
- Economic conditions.
- Local events.
- Travel disruptions.
- Customer satisfaction.
- Specific cancellation reasons.

These factors may influence cancellation behavior but cannot be directly evaluated using the available information.

### Recommendation Validation

The proposed customer retention strategies have not been implemented or experimentally tested.

Additional operational and financial data would be required to evaluate their effectiveness and calculate actual ROI.

---

## 14. Future Improvements

Potential opportunities to expand this project include:

- Incorporating additional years of historical reservation data.
- Developing cancellation risk prediction models using Python.
- Applying logistic regression and other classification algorithms.
- Integrating customer satisfaction information.
- Investigating customer lifetime value.
- Developing customer segmentation models.
- Incorporating competitor pricing and external market information.
- Developing revenue forecasting models.
- Evaluating customer retention initiatives through controlled experiments.
- Integrating actual financial and operational cost data.
- Developing more comprehensive revenue management indicators.

These improvements could support the transition from descriptive analytics toward predictive and prescriptive analytics.

---

## 15. Project Files

```text
Hotel-Booking-Cancellation-and-Revenue-Analysis/
│
├── README.md
├── Hotel_Booking_Analysis.pbix
│
├── data/
│   ├── Hotel reservation data.csv
│   └── hotel_reservations_cleaned.csv
│
├── excel/
│   └── Hotel_Reservation_Analysis.xlsx
│
└── images/
    ├── executive_overview.png
    ├── cancellation_analysis.png
    ├── customer_booking_behavior.png
    └── revenue_analysis.png
```

Dataset files and files containing embedded source data are subject to the original dataset's redistribution permissions.

---

## 16. Skills Demonstrated

### Technical Skills

- Data Cleaning
- Data Validation
- Data Transformation
- Feature Engineering
- Exploratory Data Analysis
- Microsoft Excel
- Power Query
- Microsoft Power BI
- DAX
- KPI Development
- Data Visualization
- Interactive Dashboard Development

### Analytical and Business Skills

- Business Problem Solving
- Financial Impact Analysis
- Revenue Analysis
- Customer Behavior Analysis
- Customer Segmentation
- Customer Retention Analysis
- Risk Identification
- Business Intelligence
- Critical Thinking
- Hypothesis Development
- Data-Driven Decision-Making
- Strategic Business Recommendations
- Data Storytelling

---

## 17. Conclusion

This project demonstrates how business intelligence and data analytics can transform historical hotel reservation data into meaningful business insights.

The analysis identified several important patterns associated with cancellations, including longer booking lead times, lower customer loyalty, differences across market segments, and variations in room category performance.

Although approximately 33% of reservations were canceled, these cancellations represented nearly 38% of the total potential booking value, highlighting the importance of considering both cancellation volume and financial exposure.

The findings suggest that targeted customer communication, differentiated retention strategies, loyalty initiatives, and continuous performance monitoring could represent valuable opportunities for hotel management.

Rather than focusing exclusively on reducing cancellation rates, the proposed approach emphasizes protecting potential revenue, strengthening customer relationships, and evaluating the financial effectiveness of business initiatives.

This project combines technical data analysis with business-oriented problem-solving to support more informed and strategic decision-making.

---

## Author

**Yara Werneck Fulgoni**

M.S. in Data Analytics — University of the Potomac (In Progress)

Data Analytics | Business Intelligence | Data Visualization | Business Strategy

This project was developed as part of my independent data analytics portfolio.

---
