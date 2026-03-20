🌦️ Weather Data Analysis with Python

This project focuses on extracting various insights from a historical weather dataset using Python and the Pandas library. The analysis demonstrates data cleaning, filtering, and the use of 'group-by' operations to understand weather patterns.

📊 Project Objectives

Through this analysis, we aimed to answer some of these following questions:

- How many times was the weather recorded as completely "Clear"?

- At what specific times was the Wind Speed exactly 20 km/h?

- What are the mean value of each column against each 'Weather Condition?

-find all instance when 'snow' is recorded.

🛠️ Tools and Libraries Used

Language: Python 3.x

Library: Pandas

Environment: Jupyter Notebook / Google Colab / VS Code

📂 Dataset Overview

The dataset contains the following columns:

Date/Time: Recorded timestamp of the observation.

Temp_C: Temperature in Celsius.

Dew Point Temp_C: Dew point temperature.

Rel Hum_%: Relative humidity percentage.

Wind Speed_km/h: Wind speed in kilometers per hour.

Visibility_km: Distance of visibility in kilometers.

Press_kPa: Atmospheric pressure in kilopascals.

Condition: A brief description of the weather (e.g., Clear, Fog, Snow).

🚀 Key Code Snippet (Example)

To find the mean values based on weather conditions:
import pandas as pd

# Load the dataset
data = pd.read_csv('1. Weather Data.csv')

# Calculate the mean for each Weather Condition
 data.groupby('Condition').mean(numeric_only=True)
