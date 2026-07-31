import json
import os

FILE_NAME = "students.json"


# Load students from file
def load_students():
    if os.path.exists(FILE_NAME):
        with open(FILE_NAME, "r") as file:
            return json.load(file)
    return []


# Save students to file
def save_students(students):
    with open(FILE_NAME, "w") as file:
        json.dump(students, file, indent=4)


# Add student
def add_student():
    students = load_students()

    student = {
        "ID": input("Enter Student ID: "),
        "Name": input("Enter Student Name: "),
        "Age": input("Enter Age: "),
        "Course": input("Enter Course: "),
        "Marks": input("Enter Marks: ")
    }

    students.append(student)
    save_students(students)
    print("\nStudent Added Successfully!\n")


# View students
def view_students():
    students = load_students()

    if not students:
        print("\nNo Student Records Found!\n")
        return

    print("\n------ Student Records ------")
    for student in students:
        print(f"ID     : {student['ID']}")
        print(f"Name   : {student['Name']}")
        print(f"Age    : {student['Age']}")
        print(f"Course : {student['Course']}")
        print(f"Marks  : {student['Marks']}")
        print("-" * 30)


# Search student
def search_student():
    students = load_students()
    sid = input("Enter Student ID to Search: ")

    for student in students:
        if student["ID"] == sid:
            print("\nStudent Found:")
            for key, value in student.items():
                print(f"{key}: {value}")
            return

    print("\nStudent Not Found!\n")


# Update student
def update_student():
    students = load_students()
    sid = input("Enter Student ID to Update: ")

    for student in students:
        if student["ID"] == sid:
            student["Name"] = input("Enter New Name: ")
            student["Age"] = input("Enter New Age: ")
            student["Course"] = input("Enter New Course: ")
            student["Marks"] = input("Enter New Marks: ")

            save_students(students)
            print("\nStudent Updated Successfully!\n")
            return

    print("\nStudent Not Found!\n")


# Delete student
def delete_student():
    students = load_students()
    sid = input("Enter Student ID to Delete: ")

    for student in students:
        if student["ID"] == sid:
            students.remove(student)
            save_students(students)
            print("\nStudent Deleted Successfully!\n")
            return

    print("\nStudent Not Found!\n")


# Main Menu
while True:
    print("\n===== STUDENT MANAGEMENT SYSTEM =====")
    print("1. Add Student")
    print("2. View Students")
    print("3. Search Student")
    print("4. Update Student")
    print("5. Delete Student")
    print("6. Exit")

    choice = input("Enter Your Choice: ")

    if choice == "1":
        add_student()
    elif choice == "2":
        view_students()
    elif choice == "3":
        search_student()
    elif choice == "4":
        update_student()
    elif choice == "5":
        delete_student()
    elif choice == "6":
        print("Thank you for using Student Management System!")
        break
    else:
        print("Invalid Choice! Please Try Again.")
