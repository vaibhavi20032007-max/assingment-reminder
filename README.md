# assingment-reminder
import csv
from datetime import datetime, date
import os
import sys

# Define the data file name
DATA_FILE = 'assignments.csv'
HEADERS = ['Title', 'Course', 'DueDate', 'Completed']

def initialize_data_file():
    """Create the CSV file with headers if it doesn't exist."""
    if not os.path.exists(DATA_FILE):
        with open(DATA_FILE, mode='w', newline='') as file:
            writer = csv.writer(file)
            writer.writerow(HEADERS)

def add_assignment():
    """Prompts user for assignment details and adds to the CSV file."""
    title = input("Enter assignment title: ")
    course = input("Enter course name: ")
    due_date_str = input("Enter due date (YYYY-MM-DD): ")

    try:
        # Validate date format
        datetime.strptime(due_date_str, '%Y-%m-%d')
    except ValueError:
        print("Invalid date format. Use YYYY-MM-DD.")
        return

    with open(DATA_FILE, mode='a', newline='') as file:
        writer = csv.writer(file)
        writer.writerow([title, course, due_date_str, 'No'])
    print("Assignment added successfully.")

def view_assignments(status='all'):
    """Views assignments, filtering by status and sorting by date."""
    assignments = []
    with open(DATA_FILE, mode='r', newline='') as file:
        reader = csv.reader(file)
        next(reader) # Skip header row
        for row in reader:
            if row:
                assignments.append(row)
    
    # Sort assignments by due date (index 2)
    assignments.sort(key=lambda x: datetime.strptime(x[2], '%Y-%m-%d'))

    print("\n--- Upcoming Assignments ---")
    today = date.today()
    for i, row in enumerate(assignments):
        title, course, due_date_str, completed = row
        if status == 'completed' and completed == 'No':
            continue
        if status == 'pending' and completed == 'Yes':
            continue

        due_date = datetime.strptime(due_date_str, '%Y-%m-%d').date()
        days_left = (due_date - today).days
        
        status_text = f"Status: {completed}"
        if completed == 'No':
            if days_left < 0:
                status_text += " (OVERDUE)"
            elif days_left <= 3:
                status_text += f" ({days_left} days left - URGENT!)"
            else:
                status_text += f" ({days_left} days left)"

        print(f"{i+1}. Title: {title} | Course: {course} | Due: {due_date_str} | {status_text}")
    print("----------------------------")

def mark_complete():
    """Marks a selected assignment as complete."""
    view_assignments(status='pending')
    try:
        assignment_num = int(input("Enter the number of the assignment to mark as complete: "))
    except ValueError:
        print("Invalid input. Please enter a number.")
        return

    assignments = []
    with open(DATA_FILE, mode='r', newline='') as file:
        reader = csv.reader(file)
        headers = next(reader)
        for row in reader:
            if row:
                assignments.append(row)
    
    # Sort by date to maintain consistent indexing after viewing
    assignments.sort(key=lambda x: datetime.strptime(x[2], '%Y-%m-%d'))

    if 0 < assignment_num <= len(assignments):
        # Update the specific assignment's status
        assignments[assignment_num-1][3] = 'Yes'

        # Write all assignments back to the file
        with open(DATA_FILE, mode='w', newline='') as file:
            writer = csv.writer(file)
            writer.writerow(headers)
            writer.writerows(assignments)
        print(f"Assignment {assignment_num} marked as complete.")
    else:
        print("Assignment number out of range.")

def main_menu():
    initialize_data_file()
    while True:
        print("\n=== Smart Reminder Menu ===")
        print("1. Add new assignment")
        print("2. View all assignments")
        print("3. View pending assignments")
        print("4. Mark assignment as complete")
        print("5. Exit")
        choice = input("Enter your choice (1-5): ")

        if choice == '1':
            add_assignment()
        elif choice == '2':
            view_assignments(status='all')
        elif choice == '3':
            view_assignments(status='pending')
        elif choice == '4':
            mark_complete()
        elif choice == '5':
            print("Goodbye!")
            break
        else:
            print("Invalid choice. Please enter a number between 1 and 5.")

if __name__ == "__main__":
    main_menu()
