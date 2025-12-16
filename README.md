SUBJECTS = ["C", "Python", "DBMS", "Java", "HTML"]
def calculate_total(marks):
    return sum(marks)
def calculate_average(marks):
    return sum(marks) / len(marks)
def find_grade(avg):
    if avg >= 90:
        return "A"
    elif avg >= 75:
        return "B"
    elif avg >= 60:
        return "C"
    elif avg >= 50:
        return "D"
    else:
        return "F"
def print_marklist(name, marks, total, avg, grade):
    print("\n-------------------- MARKLIST --------------------")
    print(f"Student Name : {name}")
    print("---------------------------------------------------")
    print("Subject\t\tMarks")
    print("---------------------------------------------------")
    for sub, m in zip(SUBJECTS, marks):
        print(f"{sub:15} {m}")
    print("---------------------------------------------------")
    print(f"Total Marks : {total}")
    print(f"Average     : {avg:.2f}")
    print(f"Grade       : {grade}")
    print("---------------------------------------------------\n")
students_count = int(input("Enter number of students: "))
averages = []       
names = []
for i in range(students_count):
    name = input("\nEnter student name: ")
    names.append(name)
    marks = []
    print(f"Enter marks for {name}:")
    for sub in SUBJECTS:
        m = int(input(f"  {sub}: "))
        marks.append(m)
    total = calculate_total(marks)
    avg = calculate_average(marks)
    grade = find_grade(avg)
    averages.append(avg)
    print_marklist(name, marks, total, avg, grade)
print("\n============== CLASS ANALYSIS ==============")
min_avg = min(averages)
max_avg = max(averages)
min_index = averages.index(min_avg)
max_index = averages.index(max_avg)
print(f"Lowest Average  : {min_avg:.2f}  ({names[min_index]})")
print(f"Highest Average : {max_avg:.2f}  ({names[max_index]})")
print("=============================================\n")
