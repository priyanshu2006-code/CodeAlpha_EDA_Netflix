# Netflix Titles – Exploratory Data Analysis (EDA)

## Project Overview
This project performs Exploratory Data Analysis (EDA) on the Netflix Titles dataset using Python. The main objective is to understand the content available on Netflix through data cleaning, analysis, and visualization.

## Dataset
Netflix Titles Dataset (`netflix_titles.csv`)

The dataset contains information about Netflix movies and TV shows, including:
- Title
- Type
- Director
- Cast
- Country
- Release Year
- Rating
- Duration
- Genre

## Tools and Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Key Questions
1. What is the distribution of Movies and TV Shows?
2. Which country has the highest number of Netflix titles?
3. Which genre is most common?
4. Which rating appears most frequently?
5. In which year were the most titles added?
6. What is the average duration of movies?

## Key Findings
1. Movies account for approximately 69.6% of the content, while TV Shows account for 30.4%.
2. The United States is the top country with 3,690 titles.
3. International Movies is the most common genre with 2,752 titles.
4. TV-MA is the most frequently occurring rating.
5. 2019 is the peak year for content additions.
6. The median movie duration is 98 minutes.

## How to Run the Project

1. Clone or download this repository.
2. Install the required libraries:

   `pip install -r requirements.txt`

3. Open the project folder in VS Code.
4. Open `eda.ipynb`.
5. Run all notebook cells.

## Project Files
- `eda.ipynb` – Jupyter Notebook containing data cleaning, analysis, and visualizations.
- `data/netflix_titles.csv` – Dataset.
- `requirements.txt` – Required Python libraries.
- `.gitignore` – Excludes the virtual environment.
