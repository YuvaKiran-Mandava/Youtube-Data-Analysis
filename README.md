# YouTube Data Analysis

Exploratory data analysis of the **Top 1,000 Most Subscribed YouTube Channels** dataset from Kaggle using **Python**, **Pandas**, and **Plotly Express**.

## Visualizations Included
- **Histogram:** Distribution of subscriber counts
- **Pie / Donut Chart:** Share of top channels by category
- **Box Plot:** Start years of the top channels (excluding the 1970 placeholder)
- **Bonus Scatter Plot:** Video views vs. subscribers (excluding 10 zero-view placeholder channels)

## Key Insights
- **Subscribers:** Right-skewed distribution (median: 15.5M, mean: 20.5M, max: 222M).
- **Top Categories:** *Entertainment* (241), *Music* (222), *People & Blogs* (119), and *Gaming* (102) make up nearly 70% of the list.
- **Start Years:** Most top channels launched between 2011 and 2015, peaking in 2014 (119 channels).
- **Views vs. Subscribers:** Strong positive correlation (`0.828` across 990 channels with recorded views), led by *T-Series*, *Cocomelon - Nursery Rhymes*, and *SET India*.

## Previews

### 1. Distribution of Subscriber Counts
![Subscriber Counts Histogram](subscribers_histogram.png)

### 2. Share of Top Channels by Category
![Channel Categories Pie Chart](channel_categories_pie.png)

### 3. Channel Start Years (Excluding 1970 Placeholder)
![Channel Start Years Box Plot](channel_start_years_boxplot.png)

### 4. Video Views vs. Subscribers
![Video Views vs. Subscribers](video_views_vs_subscribers.png)

## How to Run
1. Open `youtube_data_analysis.ipynb` in Google Colab using the **Open in Colab** badge inside the notebook.
2. Upload `most_subscribed_youtube_channels.csv` when prompted by the first cell.
3. Run all cells (`Runtime → Run all`).
