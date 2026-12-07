# EXNO-6-DS-DATA VISUALIZATION USING SEABORN LIBRARY

# Aim:
  To Perform Data Visualization using seaborn python library for the given datas.

# EXPLANATION:
Data visualization is the graphical representation of information and data. By using visual elements like charts, graphs, and maps, data visualization tools provide an accessible way to see and understand trends, outliers, and patterns in data.

# Algorithm:
STEP 1:Include the necessary Library.

STEP 2:Read the given Data.

STEP 3:Apply data visualization techniques to identify the patterns of the data.

STEP 4:Apply the various data visualization tools wherever necessary.

STEP 5:Include Necessary parameters in each functions.

# Coding and Output:
```

import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
from google.colab import files

uploaded = files.upload()
filename = list(uploaded.keys())[0]
df = pd.read_csv(filename)

sns.set_theme(style="whitegrid")

plt.figure(figsize=(7, 4))
sns.countplot(data=df, x='Survived', hue='Survived', palette='Set2', legend=False)
plt.title('Titanic Passenger Survival Count')
plt.xlabel('Survival Status')
plt.ylabel('Number of Passengers')
plt.xticks([0, 1], ['Not Survived', 'Survived'])
plt.show()

plt.figure(figsize=(7, 4))
sns.barplot(data=df, x='Sex', y='Survived', hue='Sex', palette='Set1', legend=False)
plt.title('Survival Rate by Gender')
plt.xlabel('Gender')
plt.ylabel('Survival Rate')
plt.show()

plt.figure(figsize=(7, 4))
sns.barplot(data=df, x='Pclass', y='Survived', hue='Pclass', palette='Set2', legend=False)
plt.title('Survival Rate by Passenger Class')
plt.xlabel('Passenger Class')
plt.ylabel('Survival Rate')
plt.show()

plt.figure(figsize=(7, 4))
sns.histplot(data=df, x='Age', bins=20, kde=True, color='skyblue')
plt.title('Age Distribution of Passengers')
plt.xlabel('Age')
plt.ylabel('Frequency')
plt.show()

plt.figure(figsize=(7, 5))
sns.heatmap(df[['Survived', 'Pclass', 'Age', 'SibSp', 'Parch', 'Fare']].corr(),
            annot=True, cmap='coolwarm', fmt='.2f')
plt.title('Correlation Heatmap')
plt.show()

print("Data Visualization Completed Successfully")
```

<img width="832" height="575" alt="image" src="https://github.com/user-attachments/assets/4fd87d99-c171-4f6a-9bf1-b298290a2013" />

<img width="780" height="502" alt="image" src="https://github.com/user-attachments/assets/d91e66d8-d83c-4d30-8c05-ed7d82a2b6e6" />

<img width="776" height="507" alt="image" src="https://github.com/user-attachments/assets/990e640b-d9a1-4102-b70e-44dcdbf4a140" />

<img width="775" height="500" alt="image" src="https://github.com/user-attachments/assets/89c993e3-557f-45d2-9e57-d5bf8a60cb27" />

<img width="722" height="578" alt="image" src="https://github.com/user-attachments/assets/05ca8ea6-8453-41d9-a4c9-358ec3a9ddac" />

# Result:
Thus, data visualization was successfully performed using the Seaborn library on the Titanic dataset. Various plots were generated to identify passenger survival patterns and relationships between different attributes.

# Summary:

I learned how to perform data visualization using Python's Seaborn library along with Pandas and Matplotlib. I imported the Titanic dataset and analyzed passenger survival patterns using different visualization techniques such as count plots, bar plots, histograms, and heatmaps. I visualized survival counts, survival rates based on gender and passenger class, and age distribution. I also used a correlation heatmap to understand the relationships between different numerical features. Through this experiment, I gained practical knowledge of visualizing and interpreting data effectively using Seaborn.
