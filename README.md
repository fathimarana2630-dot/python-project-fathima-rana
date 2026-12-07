SIU Dubai Campus Bookstore Order System

Course: DBTE7556 – Introduction to Python Programming
Assessment: CA4 Project (Phases 2 and 3)
University: Symbiosis International University, Dubai

A Python application that records a student's book purchases, calculates the discount and VAT, and produces a receipt. It was built in two phases:

Phase	File	Interface
Phase 2	Phase_2_.ipynb	Command-line (text prompts in the notebook)
Phase 3	phase_3.ipynb	Web interface built with Gradio
Author
Name	Student ID	Contribution
Fathima Rana	26030323003	Individual project: design, coding, Gradio interface, testing and report
Features
Captures the order ID, student name and student ID.
Adds multiple books to a cart, each with a title, price (AED) and quantity.
Validates input: blank titles, non-numeric or non-positive prices, and non-numeric or non-positive quantities are rejected.
Calculates the subtotal, discount, VAT and final amount.
Approves the receipt only when payment is marked as completed, the cart is not empty and the final amount is above zero.
Displays a formatted receipt.
Billing rules
Rule	Value
Discount	10% of the subtotal when the subtotal is AED 150 or more
VAT	5% of the amount after discount
Final amount	Subtotal − discount + VAT
Project structure
.
├── Phase_2_.ipynb   # Command-line version
├── phase_3.ipynb    # Gradio web version
└── README.md
The BookstoreOrder class (used in both phases)
Part	Purpose
book_store_name (class attribute)	Name of the bookstore
student_details (tuple)	Order ID, student name and student ID
cart (list of dictionaries)	Each item holds book_name, price and quantity
payment	"yes" or "no"
add_book()	Adds a book to the cart
valid_price()	Checks that the price is a positive number
calculate_subtotal()	Adds up price × quantity for every item
calculate_bill()	Returns the discount, VAT and final amount
receipt_status()	Returns whether the receipt is approved
display_receipt()	Prints the receipt (Phase 2) or returns it as text for the interface (Phase 3)
Requirements
Python 3.9 or later
Jupyter Notebook, JupyterLab or Google Colab
Gradio 6.x (Phase 3 only)
How to run
Option 1: Google Colab (recommended)
Go to colab.research.google.com and choose File → Upload notebook.
Upload Phase_2_.ipynb or phase_3.ipynb.
Choose Runtime → Run all.
Option 2: Local machine
bash
git clone <your-repository-link>
cd <repository-folder>
pip install notebook "gradio>=6,<7"
jupyter notebook

Then open the notebook you want and run all cells from top to bottom.

Phase 2: command-line version

Run both cells in order. The first cell defines the class and the second runs the program.

How to use it

Enter the order ID, student name and student ID.
For each book, enter the title, price and quantity.
Type STOP as the book title to finish adding books.
Enter yes or no when asked if payment is completed.
The receipt is printed.

Sample run

Order ID:1
Student name: aarav mehta
Student ID: bca0023
Book Title or STOP: python 1
Price: AED 75
Quantity: 1
Book Title or STOP: python 2
Price: AED 80
Quantity: 1
Book Title or STOP: webtech
Price: AED 70
Quantity: 1
Book Title or STOP: stop
Is payment completed? (yes/no): yes

Sample output

Payment completed. Receipt approved.
Order ID: 1
Student: Aarav Mehta
ID: BCA0023
Valid item entries: 3
Subtotal: AED 225.00
Discount: AED 22.50
VAT: AED 10.12
Final amount: AED 212.62
Phase 3: Gradio web version

Run all cells in order. The last cell launches the app, and Gradio prints a local link (and a public link in Colab).

How to use it

Fill in Order ID, Student name and Student ID, then click Start new order.
Enter the Book title, Price (AED) and Quantity, then click Add book. Repeat for each book. The cart table updates after each addition.
Choose Yes or No under Payment completed?.
Click Generate receipt to see the receipt.

Interface elements

Element	Type	Purpose
Order ID, Student name, Student ID	Textbox	Student details
Book title, Price (AED), Quantity	Textbox	Book entry
Payment completed?	Radio	Yes / No
Start new order, Add book, Generate receipt	Button	Actions
Active student	Textbox (read-only)	Shows the current student
Cart	Dataframe	Lists the books added
Receipt	Textbox (read-only)	Shows the final receipt

Error handling: invalid input (blank fields, a non-numeric or non-positive price, a non-whole or non-positive quantity, or adding a book before starting an order) shows an error message in the interface. Correct the value and click the button again to retry.

Test cases
#	Input	Expected result
1	Python 1 (75), Python 2 (80), Webtech (70), payment yes	Subtotal 225.00, discount 22.50, VAT 10.12, final 212.62, receipt approved
2	One book at AED 100, payment yes	No discount, VAT 5.00, final 105.00
3	Price abc	Error message, item not added
4	Quantity 0	Error message, item not added
5	Payment no	"Receipt not approved."
6	Correct the price from test 3 and retry	Book is added to the cart
Limitations and future improvements
Orders are held in memory only, so they are lost when the notebook is restarted. Saving orders to a file (for example JSON or CSV) and retrieving them by order ID would fix this.
The app handles one active order at a time.
Prices and discount thresholds are fixed in the code.
