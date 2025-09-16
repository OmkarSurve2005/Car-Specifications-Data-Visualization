# Car-Specifications-Data-Visualization
# Car Data Analysis and Visualization

This repository contains Python scripts and visualizations for analyzing a dataset of cars, including prices, horsepower, torque, speed, fuel type, and other attributes.

## Short Description of the Dataset

This dataset contains information about various cars, including attributes such as price (`Cars Prices`), company (`Company Names`), model name (`Cars Names`), horsepower (`HorsePower`), torque (`Torque`), fuel type (`Fuel Types`), number of seats (`Seats`), acceleration from 0–100 KM/H (`Performance(0 - 100 )KM/H`), total speed (`Total Speed`), and engine capacity (`CC/Battery Capacity`). It is used to analyze trends in car performance, pricing, and company comparisons.

## Requirements

- Python 3.x
- pandas
- matplotlib
- seaborn

Install the required packages using:

```bash
pip install pandas matplotlib seaborn
```

## Dataset

The dataset should be a CSV file named `Cars.csv`. Ensure the column names match exactly as listed above.

## Code for Visualizations

The following Python code generates all the visualizations for the dataset.

```python
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns

# Load dataset with proper encoding
data = pd.read_csv('Cars.csv', encoding='latin1')

sns.set(style="whitegrid")
plt.rcParams['figure.dpi'] = 100

# 1. Distribution of Car Prices
plt.figure(figsize=(10,6))
sns.histplot(data['Cars Prices'], bins=30, kde=True, color='blue')
plt.title("Distribution of Car Prices")
plt.xlabel("Price")
plt.ylabel("Count")
plt.show()

# 2. Count of Cars by Top 10 Companies
plt.figure(figsize=(10,6))
top_companies = data['Company Names'].value_counts().nlargest(10).index
sns.countplot(y='Company Names', data=data[data['Company Names'].isin(top_companies)], order=top_companies, palette="viridis")
plt.title("Number of Cars by Top 10 Companies")
plt.xlabel("Count")
plt.ylabel("Company")
plt.show()

# 3. Average HorsePower by Top 10 Companies
plt.figure(figsize=(10,6))
avg_hp = data.groupby('Company Names')['HorsePower'].mean().sort_values(ascending=False).head(10)
sns.barplot(x=avg_hp.values, y=avg_hp.index, palette="coolwarm")
plt.title("Average HorsePower by Top 10 Companies")
plt.xlabel("Average HorsePower")
plt.ylabel("Company")
plt.show()

# 4. HorsePower vs Car Prices (Scatter, sampled)
plt.figure(figsize=(10,6))
sampled_data = data.sample(min(len(data), 300))
sns.scatterplot(x='HorsePower', y='Cars Prices', hue='Fuel Types', size='Seats', data=sampled_data, palette="deep", alpha=0.7, sizes=(30,150))
plt.title("HorsePower vs Car Prices")
plt.xlabel("HorsePower")
plt.ylabel("Car Price")
plt.legend(bbox_to_anchor=(1.05, 1), loc='upper left')
plt.show()

# 5. Fuel Type Distribution
plt.figure(figsize=(8,6))
sns.countplot(x='Fuel Types', data=data, palette="Set2")
plt.title("Count of Cars by Fuel Type")
plt.xlabel("Fuel Type")
plt.ylabel("Count")
plt.show()

# 6. Performance (0–100 KM/H) vs Car Price (Scatter, sampled)
plt.figure(figsize=(10,6))
sampled_data = data.sample(min(len(data), 300))
sns.scatterplot(x='Performance(0 - 100 )KM/H', y='Cars Prices', hue='Company Names', data=sampled_data, alpha=0.7)
plt.title("Acceleration (0–100 KM/H) vs Price")
plt.xlabel("0–100 KM/H (seconds)")
plt.ylabel("Car Price")
plt.legend(bbox_to_anchor=(1.05, 1), loc='upper left')
plt.show()

# 7. Correlation Heatmap
plt.figure(figsize=(10,6))
sns.heatmap(data.corr(numeric_only=True), annot=True, cmap="coolwarm", fmt=".2f", linewidths=0.5)
plt.title("Correlation Heatmap")
plt.show()

# 8. HorsePower Distribution by Fuel Type
plt.figure(figsize=(10,6))
sns.boxplot(x='Fuel Types', y='HorsePower', data=data, palette="muted")
sns.stripplot(x='Fuel Types', y='HorsePower', data=data, color='black', alpha=0.3, jitter=True)
plt.title("HorsePower Distribution by Fuel Type")
plt.show()

# 9. Torque vs Car Price (Scatter, sampled)
plt.figure(figsize=(10,6))
sampled_data = data.sample(min(len(data), 300))
sns.scatterplot(x='Torque', y='Cars Prices', hue='Fuel Types', data=sampled_data, palette="Spectral", alpha=0.7)
plt.title("Torque vs Car Price")
plt.xlabel("Torque")
plt.ylabel("Price")
plt.legend(bbox_to_anchor=(1.05, 1), loc='upper left')
plt.show()

# 10. Seats Distribution
plt.figure(figsize=(8,6))
sns.countplot(x='Seats', data=data, palette="pastel")
plt.title("Distribution of Number of Seats in Cars")
plt.xlabel("Seats")
plt.ylabel("Count")
plt.show()

# 11. Average Speed by Top 10 Companies
plt.figure(figsize=(10,6))
avg_speed = data.groupby('Company Names')['Total Speed'].mean().sort_values(ascending=False).head(10)
sns.barplot(x=avg_speed.values, y=avg_speed.index, palette="Blues_r")
plt.title("Average Speed by Top 10 Companies")
plt.xlabel("Average Speed")
plt.ylabel("Company")
plt.show()

# 12. Engine Capacity vs Car Prices (Scatter, sampled)
plt.figure(figsize=(10,6))
sampled_data = data.sample(min(len(data), 300))
sns.scatterplot(x='CC/Battery Capacity', y='Cars Prices', hue='Fuel Types', data=sampled_data, palette="tab10", alpha=0.7)
plt.title("Engine Capacity vs Car Prices")
plt.xlabel("CC / Battery Capacity")
plt.ylabel("Car Price")
plt.legend(bbox_to_anchor=(1.05, 1), loc='upper left')
plt.show()

# 13. HorsePower vs Torque (Bubble Plot, sampled)
plt.figure(figsize=(10,6))
sampled_data = data.sample(min(len(data), 300))
sns.scatterplot(x='HorsePower', y='Torque', size='Seats', hue='Fuel Types', data=sampled_data, alpha=0.7, sizes=(50,200))
plt.title("HorsePower vs Torque (Bubble Plot)")
plt.xlabel("HorsePower")
plt.ylabel("Torque")
plt.legend(bbox_to_anchor=(1.05, 1), loc='upper left')
plt.show()

# 14. Cars Price Comparison by Fuel Type
plt.figure(figsize=(10,6))
sns.boxplot(x='Fuel Types', y='Cars Prices', data=data, palette="Set3")
sns.stripplot(x='Fuel Types', y='Cars Prices', data=data, color='black', alpha=0.3, jitter=True)
plt.title("Car Price Comparison by Fuel Type")
plt.show()

# 15. Top 10 Most Expensive Cars
plt.figure(figsize=(12,6))
top10 = data.nlargest(10, 'Cars Prices')
sns.barplot(x='Cars Prices', y='Cars Names', data=top10, palette="magma")
plt.title("Top 10 Most Expensive Cars")
plt.xlabel("Price")
plt.ylabel("Car Name")
plt.show()
```

## Screenshots of Graphs

Include the images of your graphs in this section. For example:

```markdown
![Distribution of Car Prices](screenshots/plot1_distribution_car_prices.png)
![Count of Cars by Top 10 Companies](screenshots/plot2_top10_companies.png)
```

## Insights from Visualizations

- **Distribution of Car Prices:** Most cars are priced under X, with a few very expensive models.
- **Top Companies by Number of Cars:** Company A has the highest number of cars in the dataset.
- **Average HorsePower by Company:** Companies B and C have the most powerful cars on average.
- **HorsePower vs Price:** Higher horsepower generally correlates with higher prices.
- **Fuel Type Distribution:** Majority of cars use petrol, followed by diesel and electric.
- **Performance vs Price:** Faster cars tend to be more expensive.
- **Correlation Heatmap:** Price is strongly correlated with HorsePower and Torque.
- **Seats Distribution:** Most cars have 4–5 seats.
- **Top 10 Most Expensive Cars:** Luxury brands dominate the premium car segment.

## Usage

1. Place your dataset as `Cars.csv` in the same directory.
2. Run the Python scripts provided for each visualization.
3. Modify `Top N` values or sample size in scatter plots if needed.

## Notes

- Scatterplots with large datasets are sampled (max 300 points) to reduce crowding.
- Top 10 companies are used in plots to maintain readability.
- Boxplots combined with stripplots help visualize distributions clearly.

## License

This project is open-source and free to use for educational purposes.

## Screenshots of the Graph for the Reference
![alt text](<Screenshot 2025-09-17 023607-1.png>) ![alt text](<Screenshot 2025-09-17 023434-1.png>) ![alt text](<Screenshot 2025-09-17 023445-1.png>) ![alt text](<Screenshot 2025-09-17 023505-1.png>) ![alt text](<Screenshot 2025-09-17 023511-1.png>) ![alt text](<Screenshot 2025-09-17 023523-1.png>) ![alt text](<Screenshot 2025-09-17 023528-1.png>) ![alt text](<Screenshot 2025-09-17 023532-1.png>) ![alt text](<Screenshot 2025-09-17 023541-1.png>) ![alt text](<Screenshot 2025-09-17 023546-1.png>) ![alt text](<Screenshot 2025-09-17 023551-1.png>) ![alt text](<Screenshot 2025-09-17 023556-1.png>)
