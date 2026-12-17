<img width="2319" height="1276" alt="dashboard" src="https://github.com/user-attachments/assets/c7ed5531-821d-4a23-9879-6520d60f7c0d" />


# 📱 Google Play Store App Analysis

Exploratory analysis of 9,600+ Android apps and their user reviews to understand what drives ratings, pricing, and downloads.

## 📂 Data
- `apps.csv`: app details (category, rating, size, installs, price)
- `user_reviews.csv`: user reviews with sentiment scores

Place both files in a `datasets/` folder.

## 🧹 What I Did
- Removed duplicates (9,659 unique apps)
- Cleaned `Installs` and `Price` columns and converted them to numbers
- Filtered out joke apps priced over $100 (e.g. "I am rich")
- Merged apps with reviews for sentiment analysis

## 🔍 Key Findings
- **Family** and **Game** are the biggest categories.
- Average rating is about **4.17**; most apps are rated highly.
- Top-rated apps are mostly **2–20 MB**.
- Most apps cost **under $10**; Medical and Family apps are the priciest.
- Paid apps get fewer installs than free apps, but the gap is small.
- Free apps get more harsh reviews; paid apps rarely get very negative ones.

## 🛠️ Tools
Python, Pandas, NumPy, Matplotlib, Seaborn, Plotly

## 🚀 Run It
```bash
pip install pandas numpy matplotlib seaborn plotly jupyter
jupyter notebook notebook.ipynb
```

## 👤 Author
Abdul Hannan
