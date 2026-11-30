# Project Name: Personal Expense Tracker

# List to store expenses
expenses = []

# Function to add an expense
def add_expense():
    name = input("Enter expense name: ")
    amount = float(input("Enter expense amount: "))
    category = input("Enter category (Food, Travel, Shopping, etc.): ")

    expense = {
        "name": name,
        "amount": amount,
        "category": category
    }

    expenses.append(expense)
    print("Expense added successfully!\n")


# Function to view all expenses
def view_expenses():
    if len(expenses) == 0:
        print("No expenses recorded yet.\n")
    else:
        print("\n----- All Expenses -----")
        for expense in expenses:
            print("Name:", expense["name"])
            print("Amount: Rs.", expense["amount"])
            print("Category:", expense["category"])
            print("------------------------")


# Function to calculate total expenses
def total_expenses():
    total = 0

    for expense in expenses:
        total += expense["amount"]

    print("Total Expenses: Rs.", total)


# Function to show menu
def main():
    while True:
        print("\n===== EXPENSE TRACKER =====")
        print("1. Add Expense")
        print("2. View Expenses")
        print("3. Show Total Expenses")
        print("4. Exit")

        choice = input("Enter your choice: ")

        if choice == "1":
            add_expense()

        elif choice == "2":
            view_expenses()

        elif choice == "3":
            total_expenses()

        elif choice == "4":
            print("Thank you for using Expense Tracker!")
            break

        else:
            print("Invalid choice! Try again.")


# Run the program
main()
