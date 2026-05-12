# E-Commerce User Behavior Analysis

A comprehensive analysis of Taobao user behavior data using AARRR funnel and RFM segmentation.

## 🎯 Business Questions Answered

| Question | Methodology | Business Value |
|----------|-------------|----------------|
| What is the conversion funnel? | AARRR Model | Identify drop-off points |
| When do users convert? | Temporal Analysis | Optimize marketing timing |
| How to segment users? | RFM Model | Targeted campaigns |
| Which categories perform best? | Category Analysis | Inventory & promotion focus |

## 📊 Dataset

- **Source**: Kaggle - User Behavior Data from Taobao
- **Time Period**: Nov 24 - Dec 3, 2017 (10 days)
- **Sample Size**: 5 million behavior records
- **Users**: ~500,000 sampled users

## 🛠️ Tech Stack

| Library | Purpose |
|---------|---------|
| pandas | Data manipulation |
| matplotlib + seaborn | Visualization |
| scikit-learn | Data preprocessing |

## 📈 Key Findings

### 1. AARRR Funnel Analysis
Browse (PV) → Intent (fav/cart) → Purchase
100% → 8.2% → 1.9%


- Largest drop-off: **Browse → Intent (91.8% loss)**
- Recommendation: Improve product discovery and recommendation algorithms

### 2. Temporal Patterns

Due to PV magnitude differences (100x larger than purchases), **4 visualization approaches** were implemented:

| Approach | Best for |
|----------|----------|
| Dual Axis | Formal business reports |
| Log Scale | Technical audience |
| Normalized | Pattern comparison |
| Original | Demonstrating the problem |

**Key insight**: All behaviors peak at **21:00-22:00** and show **increased activity on weekends**.

### 3. RFM User Segmentation

| Segment | % of Users | Strategy |
|---------|------------|----------|
| Champions (High Value) | 2.9% | VIP perks, early access |
| Loyal Customers | 5.1% | Loyalty points, referrals |
| Potential Loyalists | 18.3% | Engagement campaigns |
| At Risk | 12.7% | Re-engagement with discounts |
| Hibernating | 61.0% | "We miss you" emails |

### 4. Category Performance

- Top 10 categories account for 45% of all purchases
- Category 4801 has the highest conversion rate (4.2%)
- Category 256 has the highest purchase volume (78,432)

## 📁 Output Files

| File | Description |
|------|-------------|
| `behavior_distribution.png` | Distribution of PV/fav/cart/buy |
| `conversion_funnel.png` | AARRR funnel visualization |
| `temporal_patterns.png` | Original time series plots |
| `temporal_patterns_dual_axis.png` | Dual-axis (recommended for reporting) |
| `temporal_patterns_log.png` | Log scale visualization |
| `temporal_patterns_normalized.png` | Normalized trend comparison |
| `rfm_segmentation.png` | RFM heatmap + segment distribution |
| `category_analysis.png` | Top categories by volume and conversion |

## 🚀 How to Run

### Prerequisites

```bash
pip install -r requirements.txt

Download Data
Download UserBehavior.csv from Kaggle

Place it in the data/ folder

Run Analysis
jupyter notebook user_behavior_analysis.ipynb
```

Run cells in order from 1 to 9.

💡 Key Insight Statement
*"Based on 5 million user behavior records, we identified that the browse-to-intent stage has the highest drop-off rate (91.8%). By optimizing product discovery algorithms and scheduling promotions during peak hours (21:00-22:00), we project a potential 15-20% increase in conversion rate."*

📊 Visualization Challenge
Problem: PV counts are 100x larger than fav/cart/buy, making smaller behaviors invisible.

Solution: Implemented 4 visualization approaches for different audiences.

📝 License
MIT

👤 Author
Steven Xiong - GitHub Profile

🙏 Acknowledgements
Dataset provided by Kaggle (Taobao User Behavior Data)

Inspired by real-world e-commerce analytics challenges