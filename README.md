# StoryMirror Scraper & Analyzer  

This project is a **Python-based scraper and analyzer** for [StoryMirror](https://storymirror.com), an online platform for publishing stories and poems.  
The goal is to **extract, structure, and analyze** publicly available data to uncover insights into:  
- Top-performing authors  
- Content trends  
- Publishing behavior  

---

## 📌 Features  

- **Reverse Engineering with Network Tab**  
  - Extracts structured data by analyzing StoryMirror’s internal API calls (instead of raw HTML scraping).  
  - Ensures a **clean, scalable, and reliable data pipeline**.  

- **Data Enrichment**  
  - **Author Bios** – Profile details such as biography, location, and language (if available).  
  - **Word Count** – Computes or estimates story lengths.  
  - **Social Links** – Publicly listed contact details (social media, email, websites).  

- **Advanced Metrics**  
  - Posting frequency per author (weekly, monthly, rare).  
  - Average story length per author.  
  - Active years on the platform.  

- **Exploratory Data Analysis (EDA)**  
  - Top authors by followers.  
  - Top authors by story count.  
  - Most-read stories.  
  - Most common genres.  
  - Stories published per year.  

---

## 🛠️ Tech Stack  

- **Python 3.x**  
- **Libraries**:  
  - `requests` – API requests  
  - `pandas` – Data wrangling  
  - `matplotlib`, `seaborn` – Data visualization  

---

## 📂 Data Collected  

- **Authors Data**  
  - Display name  
  - Profile link  
  - Followers count  
  - Profile image  
  - Upload frequency  
  - Avg story length  
  - Active years  

- **Stories Data**  
  - Title  
  - Author  
  - Genre(s)  
  - Read count  
  - Likes & comments  
  - Word count (estimated)  
  - Publish & update dates  
  - Story snippet  
  - Story link  

- **Comments Data**  
  - Comment text  
  - Commenter name  
  - Date of comment  

---

## 📊 Example Insights  

- **Top Authors by Followers**  
  - Dr. Sagar Pradhan – 743  
  - Anuradha Nazeer – 537  
  - Manoj Kumar Panda – 399  

- **Frequent Commenters**  
  - Shubhangi Kotwal (20 comments)  
  - Anisha Bhattacharya (7 comments)  

- **Visualizations**  
  - Top 10 authors by story count  
  - Top 10 stories by reads  
  - Top 10 genres  
  - Stories published per year trend 
