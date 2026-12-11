# Student-Daily-Expense-Manager
## Group 5
### Estavillo, Bilgera, Cabbat, Ibe

# Annex E. Sample Wireframe 
## Part 1. Program Flow
### Main Menu
#### ====================================
####       Daily Expense Manager
#### ====================================
#### [1] Add Expense Record
#### [2] View All Records
#### [3] Search by Category
#### [4] Edit Record
#### [5] Delete Record
#### [6] View Summary and Output
#### [0] Exit
#### ------------------------------------
#### Enter your choice: _

### User Flow Diagram 
#### Start
####   |
####   v
#### Main Menu
####   |
####   +-- 1. Add Expense Record
####   |     |
####   |     +-- Enter Date
####   |     +-- Enter Category
####   |     +-- Enter Amount
####   |     +-- Enter Description
####   |     +-- Save to JSON File
####   |     |
####   |     v
####   |   Return to Main Menu
####   |
####   +-- 2. View All Records
####   |     |
####   |     +-- Display Table of All Expenses
####   |     |
####   |     v
####   |   Return to Main Menu
####   |
####   +-- 3. Search by Category
####   |     |
####   |     +-- Enter Category
####   |     +-- Display Matching Records
####   |     |
####   |     v
####   |   Return to Main Menu
####   |
####   +-- 4. Edit Record
####   |     |
####   |     +-- Enter Expense ID
####   |     +-- Enter Updated Details
####   |     +-- Update JSON File
####   |     |
####   |     v
####   |   Return to Main Menu
####   |
####   +-- 5. Delete Record
####   |     |
####   |     +-- Enter Expense ID
####   |     +-- Confirm Deletion and Update JSON File
####   |     |
####   |     v
####   |   Return to Main Menu
####   |
####   +-- 6. View Summary and Output
####   |     |
####   |     +-- Display Total Spending
####   |     +-- Display Highest Expense
####   |     +-- Display Most Spent Category
####   |     +-- Show Visual Chart of Spending by Category
####   |     |
####   |     v
####   |   Return to Main Menu
####   |
####   +-- 0. Exit
####   |
####   v
####  End

## Part 2. Expected Output 
### Text Summary (Console Output)
#### ====================================
#### Expense Summary
#### ====================================
#### Total Spending: PHP 4,250.00
#### Highest Expense: PHP 1,500.00
#### Most Spent Category: Food
#### ====================================

#### —Visual Output (/sketch)

# Annex F. Sample Project Proposal First Draft Template 
## 1. Project Title
### Student Daily Expense Manager

## 2. Brief Description 
### A console-based budgeting application that helps students record, organize, and analyze their daily spending. Users can log expenses by category, manage past entries, and view statistical summaries and charts of their spending habits.

## 3. Problem Statement 
### Problem Identified: Many students struggle to keep track of their daily allowance and small purchases, leading to overspending before the week ends. Without a structured way to log and categorize expenses, it is difficult to identify unnecessary spending patterns.

### Target Users / Beneficiaries: High school students who want to manage their daily allowances and improve their personal budgeting habits.

## 4. Outline of Features
### Feature 1: Add Expense Record Allows users to input a new expense with date, category, amount, and description. Saves new expense objects to expenses.json.

### Feature 2: View & Search Records Displays all saved expenses in a formatted table or filters them by category. Reads stored records from expenses.json

### Feature 3: Edit & Delete Records Lets users update incorrect entries or remove unwanted records using an ID. Modifies or removes records in expenses.json.

### Feature 4: View Summary & Output Calculates total spending, highest expense, and top category, with a visual bar chart. Processes numerical amounts and categories from expenses.json.

## 5. Description of Data to be Collected and stored as Persistent Data
### Expense: ID Unique identifier for each expense entry. Used to accurately select records for editing or deletion.
### Date: The date when the expense occurred. Used to track spending chronologically.
### Category: Type of expense (e.g., Food, School, Transport, Other). Used for filtering records and generating category charts
### Amount: Cost of the item in Philippine Pesos (PHP) Used for calculating totals and highest expenses.
### Description: Short note about what was purchased. Provides context when viewing past records.

## 6. Sample Wireframe of the Application 
### Wireframe / Flowchart Area: (Refer to Annex E: Sample Wireframe above for the complete Main Menu, User Flow Diagram, and Expected Output sketches.)

### Screen Description:
#### Screen 1: Main Menu displaying numbered options for CRUD operations, summary reports, and exiting the program.
#### Screen 2: Data Entry and Search Screens prompting the user for record details (date, category, amount, description) or search filters.
#### Screen 3: Summary and Output Screen displaying text statistics (Total Spending, Highest Expense, Most Spent Category) and a category bar chart.

### -----------End------------
