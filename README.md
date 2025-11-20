📊 College Database Project (SQLite + Pandas)

This project demonstrates how to create a SQLite database, insert sample student records, load them using Pandas, perform basic analysis, and export the final data to a CSV file.

📂 Project Structure
📁 Project Folder
│── main.py            # Python script with SQLite + Pandas code
│── college.db         # Auto-generated SQLite database
│── output.csv         # Exported dataset
│── README.md          # Documentation

🚀 Features

Creates college.db automatically

Creates a table named students

Inserts 15 student records

Reads the table using Pandas DataFrame

Performs:

head(), tail()

shape, columns, info(), describe()

GroupBy analysis (department & gender)

Filtering (marks > 80)

Column and row selections

Exports final table to output.csv

🛠️ Technologies Used

Python 3

SQLite3

Pandas

▶️ How to Run the Project
1️⃣ Install dependencies
pip install pandas

2️⃣ Run the script
python main.py

3️⃣ Generated Files

college.db

output.csv

📘 Code Summary
🔹 Create & Insert Data

The script creates a students table with:

student_id

name

department

marks

gender

city

Then inserts 15 rows using executemany().

🔹 Read Using Pandas
df = pd.read_sql("SELECT * FROM students", conn)

🔹 Export to CSV
df.to_csv("output.csv", index=False)

📊 Sample Data Preview
ID	Name	Dept	Marks	Gender	City
1	Alice	CSE	85	F	Chennai
2	Bob	IT	90	M	Coimbatore
3	Charlie	AI	75	M	Salem
🤝 Contributing

Pull requests and improvements are welcome!