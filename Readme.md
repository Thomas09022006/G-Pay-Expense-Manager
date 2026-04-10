📊 Expense Sharing System (Google Pay Inspired)

A data science-based expense sharing system that allows users to split expenses fairly, track spending, and calculate optimized settlements — inspired by real-world applications like Google Pay Split.

🚀 Project Overview

Managing shared expenses among friends can be complex, especially when contributions are uneven. This project provides a smart and fair solution by:

Splitting expenses equally or based on custom weights
Calculating who owes whom
Minimizing the number of transactions
Providing data insights and visualizations

🧠 Key Features

✅ Equal and weighted expense splitting
✅ Optimized settlement algorithm
✅ Tracks balances for each user
✅ Expense history and category tracking
✅ Data analysis using Pandas
✅ Visualization using Matplotlib
✅ Handles real-world edge cases

⚙️ Tech Stack

Language: Python
Libraries:
Pandas
NumPy
Matplotlib

📂 Project Structure

expense-sharing/
│── main.py
│── requirements.txt
│── README.md
│── report.pdf

▶️ How to Run

Clone the repository:

git clone https://github.com/Thomas09022006/G-Pay-Expense-Manager.git

Install dependencies:

pip install -r requirements.txt

Run the project:

python main.py

📊 Sample Output

Final Balances:
Alice: Rs.400
Bob: Rs.-100
Carol: Rs.-300

Settlement:
Bob pays Alice Rs.100
Carol pays Alice Rs.300

📈 Data Science Implementation

This project applies data science concepts to a real-world problem:

Data preprocessing and structuring
Aggregation using Pandas
Analytical insights (user-wise & category-wise spending)
Visualization of spending patterns

⚖️ Fairness Logic

Each user’s balance = Paid − Share
Positive balance → should receive money
Negative balance → should pay
Algorithm ensures minimum transactions

⚠️ Edge Case Handling

🔹 Uneven contributions → handled via weighted splitting
🔹 Missing payments → treated as zero
🔹 Partial participation → only selected users included
🔹 Refunds → supported using negative values

📊 Insights Generated

Total spending per user
Category-wise expense trends
Identification of highest spender
Detection of users with outstanding balances

🚧 Challenges Faced

Handling unequal participation dynamically
Designing an optimized settlement algorithm
Managing floating-point precision

🚀 Future Improvements

Web application using Flask/Django
Mobile app integration
Database support (MySQL)
Real-time notifications
Advanced analytics and fraud detection

🙌 Conclusion

This project demonstrates how data science techniques can be applied to solve real-world financial problems, ensuring fairness, efficiency, and transparency in expense sharing.

🔗 Author

Sanjay Thomas
Aspiring Data Scientist | Python Developer

⭐ Support

If you like this project, feel free to ⭐ the repository and share your feedback!
