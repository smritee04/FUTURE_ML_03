FUTURE_ML_03 – Resume Screening & Candidate Ranking System

Domain: Machine Learning  
Track Code: ML  
Internship ID: FIT/JAN26/ML5123  

Task Overview

This project focuses on building an intelligent Resume Screening System that automatically analyzes candidate resumes, extracts skills, compares them with job requirements, and ranks candidates based on their suitability for a given role using Natural Language Processing (NLP) and Machine Learning.

It was completed as part of the Machine Learning Internship at Future Interns, with the goal of reducing recruiter workload and improving hiring decision efficiency.

Dataset

Name: Resume Dataset  

Source: https://www.kaggle.com/datasets/snehaanbhawal/resume-dataset 

The dataset contains multiple candidate resumes across various job categories in text format.

Tools & Libraries

Language: Python 3.x  
Environment: Jupyter Notebook / VS Code  

Libraries Used:

Pandas & NumPy → Data handling and preprocessing  

NLTK → Stopword removal and text cleaning  

spaCy → NLP processing and skill extraction  

Scikit-learn → TF-IDF Vectorization, Cosine Similarity  

Matplotlib & Seaborn → Visualization  

Regex (re) → Text preprocessing  

Methodology

🔹 Data Preprocessing

Loaded resume dataset and job description  

Converted text to lowercase  

Removed special characters using regex  

Removed stopwords using NLTK  

Created cleaned resume text column  

🔹 Skill Extraction (NLP)

Used spaCy NLP model  

Extracted nouns and proper nouns as candidate skills  

Extracted job description skills for comparison  

🔹 Feature Engineering

TF-IDF Vectorization  

max_features = 5000  

Converted resumes and job description into numerical vectors  

🔹 Similarity Calculation

Cosine Similarity was used to measure how closely each resume matches the job description.

Higher similarity score indicates better candidate suitability.

🔹 Candidate Ranking

Resumes were ranked based on similarity scores in descending order to identify the most suitable candidates.

🔹 Missing Skill Identification

Compared candidate skills with job requirements  

Identified missing skills for each candidate  

Model Evaluation

Since this project focuses on decision-support ranking rather than classification, evaluation is based on:

Similarity Score Analysis  

Top Candidate Ranking  

Skill Gap Identification  

Visual Comparison  

Visualizations

1️.Candidate Ranking Chart  

Shows similarity scores of top candidates.  

2️.Similarity Score Distribution  

Displays how candidate scores are distributed.  

3️.Candidate Skill Match Heatmap  

Visual comparison of skill presence across candidates.  

Prediction / Ranking System

A reusable ranking workflow was created that can analyze new job descriptions and rank resumes automatically based on role fit.

Business Impact

This system can:

Reduce manual resume screening workload  

Help recruiters shortlist candidates faster  

Identify skill gaps for training or hiring decisions  

Improve hiring consistency  

Support HR analytics and recruitment platforms  

Project Structure

FUTURE_ML_03/
├── data/
│   ├── Resume.csv
│   └── job_description.txt
├── category_distribution.png
├── similarity_distribution.png
├── top_candidates.png
├── task_3.ipynb
└── README.md


Conclusion

This project demonstrates the real-world application of:

Natural Language Processing (NLP)  

Text Vectorization using TF-IDF  

Similarity-Based Machine Learning Systems  

Decision-Support Analytics for Recruitment  

The developed system successfully ranks candidates based on job relevance and identifies missing skills, making it useful for automated hiring and HR-Tech solutions.