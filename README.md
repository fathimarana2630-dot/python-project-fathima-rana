SIU Dubai Campus Bookstore Order System

Course: DBTE7556 – Introduction to Python Programming
Assessment: CA4 Project (Phases 2 and 3)
University: Symbiosis International University, Dubai

This is a python programme for a bookstore which enables students to place orders and calculate a discount and VAT. It was developed in two phases:

| Phase | File | Interface |

2 Phase_2_.ipynb Command line (notebook text boxes)


 Author

| Name | Student ID | Contribution |

Fathima Rana 26030323003 Programmed, designed web interface (Gradio), tested and wrote report

Features
Students can input their order and personal details including order ID, name and student ID. Students are able to add books to their shopping basket. Books have a title, cost (in AED) and quantity. No blank or negative numbers are allowed for book titles and/or cost and/or quantity. Students’ subtotal can then be calculated by multiplying each book’s cost by its quantity. Discount, VAT and total can then be calculated.

Billing rules

| Rule | Value |

Only if a student has indicated that they have paid for their order, has added books to their shopping basket and has a non-zero subtotal will their receipt be approved. Approved receipts can then be seen. A 10% discount is given on subtotals of AED 150 or more.
| VAT | 5% of the amount after discount |
| Final amount | Subtotal − discount + VAT |


 Project structure

├── Phase_2_.ipynb   # Command-line version
├── phase_3.ipynb    # Gradio web version
└── README.md


Book store name: Class variable for the name of the book store.

| Part | Purpose |

student_details Holds student and their order details (order ID, name and student ID) in a tuple. cart Consists of a list of dictionaries. Each dictionary holds details about a book (title, cost and quantity).
|payment| "yes" or "no"|
Indicates if a student has paid for their order. add_book() Enables books to be added to a student’s shopping basket. valid_price() Checks that a cost is a positive number. calculate_subtotal() Calculates the subtotal by multiplying each book’s cost by its quantity and summing these. calculate_bill() Calculates a student’s discount, VAT and total. receipt_status() Shows if a receipt has been approved. display_receipt() (Phase 2 only) Displays a receipt. For Phase 3, this method returns text which can then be displayed on the web interface.

 Requirements
- Python 3.9 or later
- Jupyter Notebook, JupyterLab or Google Colab
- Gradio 6.x (Phase 3 only)

How to run
Option 1: Google Colab (recommended)
Go to https://colab.research.google.com. Click on File and then Upload notebook. Upload Phase_2_.ipynb or phase_3.ipynb. Click on Runtime and then Run all.

Option 2: Local machine
```bash
git clone
cd
pip install notebook "gradio>=6,<7"
jupyter notebook
```
Open the notebook and run all of its cells from the top down.
---
Phase 2: command-line version
Run the two cells. The first contains the class code and the second runs the programme. Enter a student’s order and personal details.
How to use it
For each book, enter its title, cost and quantity. Type STOP when prompted for a title to indicate that you have finished entering books. Indicate whether or not you have paid for your order (yes/no).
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
Again, run all of the cells. The final cell runs the programme. Gradio then displays a local URL (and for Colab, also a public URL).
How to use it
Enter a student’s order and personal details and click on ‘Start new order’. For each book, enter its title, cost (in AED) and quantity. Click on ‘Add book’. Repeat this for each book. As books are added, the shopping basket table is updated. Indicate if payment has been made (Yes/No). Click on ‘Generate receipt’ to see your receipt.
Interface elements
| Element | Type | Purpose |

Text boxes Order ID, Student name, Student ID – for student details. Book title, Price (AED), Quantity – for book details.
| Payment completed? | Radio | Yes / No |
Buttons Start new order, Add book, Generate receipt – to perform actions. Active student Text box (read-only) Indicates current student.
| Cart | Dataframe | Lists the books added |
Cart Dataframe Displays books in shopping basket. Receipt Text box (read-only) Shows approved receipt. Where data is entered incorrectly (for instance blank, non-numeric or negative numbers or books are added before an order has been started), the interface will notify students. Edit the data and click on the relevant button to again attempt to add books.

Test cases
| Input | Expected result |

1 Python 1 (75), Python 2 (80), Webtech (70) payment=yes Subtotal = 225.00. Discount = 22.50. VAT = 10.12. Total = 212.62. Receipt is approved. 2 One book, cost = 100 AED, payment=yes No discount. VAT = 5.00. Total = 105.00. 3 Price = abc Error message. Book not added.
| 4 | Quantity `0` | Error message, item not added |
| 5 | Payment no | "Receipt not approved." |
4 Quantity = 0 Error message. Book not added. 5 payment=no Receipt not approved. 4 Quantity = 0 Error message. Book not added. 5 payment=no Receipt not approved. 6 Edit price data from scenario 3 and again attempt to add book. Add book button clicked. Book added to shopping basket.
---

Limitations and future improvements

At present, order details are transient and so are lost when a notebook is reopened. This could be improved by enabling data to be saved (for example in JSON or CSV format) and subsequently retrieved using an order ID. Only one order can be processed at a time. Cost and discount details are currently hard-coded.

AI-use declaration

ChatGPT was used to identify errors and assist with debugging during development. 

 Author notes

CA4 project for DBTE7556 – Introduction to Python Programming module at Symbiosis International University, Dubai.

