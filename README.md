Here’s a **clean, professional README.md** tailored for your NLP project 👇

---

# 🧠 Mental Health Text Classification & NLP Analysis

## 📌 Project Overview

This project focuses on building a **Text Classification pipeline** to analyze mental health-related statements and categorize them into classes such as *Normal, Depression, Anxiety, Suicidal, Stress, Bipolar, and Personality Disorder*.

The project demonstrates complete **NLP preprocessing, feature extraction, and data visualization** to convert raw text into meaningful insights for machine learning applications.

---

## 📂 Dataset

* Text statements related to mental health
* Target variable: **status**

  * Normal
  * Depression
  * Anxiety
  * Suicidal
  * Stress
  * Bipolar
  * Personality Disorder

---

## 🛠️ Tools & Technologies Used

* Python 🐍
* Pandas
* NumPy
* NLTK
* Scikit-learn
* Matplotlib
* Seaborn
* WordCloud

---

## 🔍 Key Steps Performed

### 1. Data Cleaning & Preprocessing

* Removed null values
* Converted text to lowercase
* Removed punctuation using regex
* Removed stopwords using NLTK
* Tokenization using `word_tokenize`

### 2. Advanced Text Processing

* Replaced chat words/slang using custom dictionary
* Applied **stemming (Porter Stemmer)**

### 3. Feature Engineering

* Converted text into numerical format using:

  * CountVectorizer
  * TF-IDF Vectorizer

### 4. Exploratory Analysis

* Generated **WordClouds** for each mental health category
* Compared word frequency patterns across classes

---

## 📊 Key Insights

* Different mental health categories show **distinct word usage patterns**
* Depression & Suicidal classes contain more negative sentiment words
* Normal class shows neutral and positive vocabulary
* Text preprocessing significantly improves feature quality

---

## 📈 Visualizations

### 🔹 WordCloud - Normal

<img width="2366" height="1201" alt="image" src="https://github.com/user-attachments/assets/0469a38f-fd2a-43ce-9bdc-1f706a671a77" />

### 🔹 WordCloud - Depression

<img width="2366" height="1201" alt="image" src="https://github.com/user-attachments/assets/41ec7aa5-9269-4915-b8e9-b89d92b22ba5" />

### 🔹 WordCloud - Anxiety

<img width="2366" height="1201" alt="image" src="https://github.com/user-attachments/assets/1d71425b-86f2-4eca-a55b-7a7352683b6b" />

### 🔹 WordCloud - Suicidal

<img width="2366" height="1201" alt="image" src="https://github.com/user-attachments/assets/ec2815d9-1150-47b9-a468-426031f99c62" />

### 🔹 WordCloud - Stress

<img width="2366" height="1201" alt="image" src="https://github.com/user-attachments/assets/08f93ebf-9bab-457c-a9b8-81ff074ccfab" />

### 🔹 WordCloud - Bipolar

<img width="2366" height="1201" alt="image" src="https://github.com/user-attachments/assets/f08b1765-4cd5-4574-a3fd-8526359509bf" />

### 🔹 WordCloud - Personality Disorder

<img width="2366" height="1201" alt="image" src="https://github.com/user-attachments/assets/a86dc432-611f-4341-abef-5b2ad395abb7" />

---

## 📎 Project Files

* `NLP_Text_Classification.ipynb` → Main notebook
* `Combined Data.csv` → Dataset
* `slang.txt` → Chat word dictionary
* `images/` → WordCloud images

---

## 📁 Project Structure

```
Mental_Health_Text_Classification/
│
├── data/
│   └── Combined Data.csv
│
├── notebooks/
│   └── NLP_Text_Classification.ipynb
│
├── images/
│   ├── normal.png
│   ├── depression.png
│   ├── anxiety.png
│   ├── suicidal.png
│   ├── stress.png
│   ├── bipolar.png
│   └── personality.png
│
├── slang.txt
├── README.md
```

---

## 🚀 Future Scope

* Train ML/DL models for classification
* Use advanced NLP techniques (Word2Vec, BERT)
* Deploy as a web application

---

## 🔗 Connect With Me

* GitHub: [https://github.com/Adityasai1431](https://github.com/Adityasai1431)
* LinkedIn: [https://www.linkedin.com/in/aditya-kumar-lotti-136122249/](https://www.linkedin.com/in/aditya-kumar-lotti-136122249/)

---

⭐ If you like this project, give it a star!

---
