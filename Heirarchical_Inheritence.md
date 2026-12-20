# Hierarchical Inheritance in Python

This Python project demonstrates **Hierarchical Inheritance** using a base class `Details` and two derived classes `Employee` and `Patient`. The program collects and displays details for both employees and patients.

## 🎯 Aim

To write a Python program that uses **Hierarchical Inheritance** to input and display **Employee** and **Patient** details.

## 📘 Description

- **Base Class:** `Details`
  - Stores common attributes: `name`, `age`
  - Provides methods: `getName()`, `getAge()`

- **Derived Class 1:** `Employee`
  - Inherits from `Details`
  - Adds: `employee_id`, `department`
  - Method: `getEmployeeDetails()`

- **Derived Class 2:** `Patient`
  - Inherits from `Details`
  - Adds: `patient_id`, `disease`
  - Method: `getPatientDetails()`

## 🧠 Algorithm

1. Create base class `Details` with common attributes.
2. Create `Employee` class extending `Details`, adding employee-specific data.
3. Create `Patient` class extending `Details`, adding patient-specific data.
4. Get user input for employee and patient data.
5. Display collected information using class methods.

## Program
```
class Details:
    def getName(self, name):
        self.name = name

    def getAge(self, age):
        self.age = age

class Employee(Details):
    def getEmployeeDetails(self, emp_id, department):
        self.emp_id = emp_id
        self.department = department

    def display(self):
        print("Employee Name:", self.name)
        print("Age:", self.age)
        print("Employee ID:", self.emp_id)
        print("Department:", self.department)

class Patient(Details):
    def getPatientDetails(self, patient_id, disease):
        self.patient_id = patient_id
        self.disease = disease

    def display(self):
        print("Patient Name:", self.name)
        print("Age:", self.age)
        print("Patient ID:", self.patient_id)
        print("Disease:", self.disease)

e = Employee()
e.getName(input("Enter employee name: "))
e.getAge(int(input("Enter age: ")))
e.getEmployeeDetails(input("Enter employee ID: "), input("Enter department: "))
e.display()

p = Patient()
p.getName(input("Enter patient name: "))
p.getAge(int(input("Enter age: ")))
p.getPatientDetails(input("Enter patient ID: "), input("Enter disease: "))
p.display()
```
## Sample Output
```
Enter employee name: Ravi
Enter age: 25
Enter employee ID: E101
Enter department: IT
Employee Name: Ravi
Age: 25
Employee ID: E101
Department: IT

Enter patient name: Kumar
Enter age: 30
Enter patient ID: P101
Enter disease: Fever
Patient Name: Kumar
Age: 30
Patient ID: P101
Disease: Fever
```

