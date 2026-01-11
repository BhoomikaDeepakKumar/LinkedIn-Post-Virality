# LinkedIn Post Virality Analysis

## Project Overview
Ever wondered why some LinkedIn posts go viral while others don’t?  
This project explores the factors that contribute to post virality using **Python, pandas, seaborn, and logistic regression**.  

I analyzed a dataset of LinkedIn posts (including text, images, and carousels) to understand engagement patterns and built a small model to predict whether a post is likely to go viral.

---

## Dataset
- `linkedin_posts.csv` contains sample LinkedIn posts with the following columns:
  - `post_text` → text content of the post
  - `likes` → number of likes
  - `comments` → number of comments
  - `follower_count` → number of followers of the author
  - `post_type` → text, image, carousel, or video
  - `date_time` → post timestamp
- Dataset includes **sample posts for experimentation**, can be scaled for larger analyses.

---

## Features Engineered
- `engagement_rate` → (likes + comments) / follower_count
- `viral` → top 10% posts by engagement rate
- `post_length` → number of characters in post
- `num_lines` → number of lines in post
- `has_question` → whether post contains a question
- `emoji_count` → number of emojis in the post
- `post_type_num` → numeric encoding for post type

---

## Analysis & Insights
- Viral posts tend to **ask questions** and include **images/carousels**.  
- Moderate-length posts perform better than very short or very long posts.  
- Emojis can slightly improve engagement, but storytelling and structure matter more.  
- Logistic regression confirmed which features most influence virality.

---

## Tools & Libraries
- **Python**  
- **pandas** → data manipulation  
- **seaborn / matplotlib** → visualization  
- **scikit-learn** → modeling (Logistic Regression)  
- **re** → text/emoji processing

---

## How to Run
1. Clone the repository.
2. Open LinkedIn_Virality.ipynb in Jupyter Notebook or VS Code.
3. Install dependencies if needed: pip install pandas seaborn matplotlib scikit-learn
4. Run the notebook step by step to see analysis, plots, and model results.

