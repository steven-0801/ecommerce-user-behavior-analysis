# Data Source

This analysis uses the **User Behavior Data from Taobao** dataset.

- **Source**: Kaggle - https://www.kaggle.com/datasets/marwa80/userbehavior
- **Original size**: ~100 million rows, 3.7 GB
- **Sampled size**: 5 million rows (used for this analysis)

## How to get the data

1. Download from Kaggle: `UserBehavior.csv`
2. Place the file in this folder
3. **Note**: The file is excluded from git (.gitignore) due to size

## Data Schema

| Column | Description |
|--------|-------------|
| user_id | Anonymous user ID |
| item_id | Anonymous product ID |
| category_id | Product category ID |
| behavior_type | pv / fav / cart / buy |
| timestamp | Unix timestamp (seconds) |