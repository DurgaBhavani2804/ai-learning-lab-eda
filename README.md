 # AI Learning Lab EDA
# AI Learning Lab: My First EDA

I worked as a Java developer for 3.6 years. Now I'm learning AI and ML at IIT Patna.
This is my first EDA (Exploratory Data Analysis) project. I did it on a small dataset from my own course.

## About the data
- 110 rows, 12 columns
- It has student details, topic, attendance, scores, study hours and tools used

## What I did
I used pandas in Google Colab and checked:
- shape, head, columns, info
- missing values
- duplicate rows
- value counts for `topic` and `attendance`

## What I found
- 5 rows were duplicated (students ST011 to ST015 came twice)
- 4 columns had missing values (assignment_score, quiz_score, study_hours, feedback_rating)
- The same word was written in different ways. For example, attendance had
  "Present", "PRESENT" and "present", so value_counts() showed 6 categories instead of 2.
  I did not notice this until I ran value_counts().

## What I learned
Data is never clean in real life. EDA shows these problems before we build any model.

## What's next
I will clean this data (remove duplicates, fix the text, handle missing values),
and then add more checks like describe(), a histogram and a box plot.

## File
- `AI_Learning_Lab_EDA.ipynb`: my notebook with code and output
## Author
Durga Bhavani, Java developer (3.6 years) moving into AI/ML. Course: AI & ML, IIT Patna.
