2026 World Cup Prediction Engine
A 4-Brain Ensemble Machine Learning Pipeline simulating 10,000 tournament multiverses.

The Project
I built a highly calibrated Monte Carlo simulation to predict the winner of the 2026 FIFA World Cup. To overcome the algorithmic bias of traditional FIFA rankings, this engine blends four distinct data methodologies:

Historical Match Constraints: A Random Forest Regressor trained on international match history.

Current Form Momentum: Dynamic Elo Ratings to track real-time team strength.

Raw Squad Efficiency: Scraped 2025/2026 player data to calculate a Starting XI vs. Bench drop-off metric.

Structural Fatigue: A custom matrix mapping the Rest Day and Travel advantages inherent in the 2026 group draw.

The Tech Stack
Python (Pandas, NumPy)

Machine Learning (Scikit-Learn Random Forest)

Data Visualization (Seaborn, Matplotlib, Plotly)

The final simulation utilizes Hash-Map Caching to process over 1 million individual matches in under 90 seconds.