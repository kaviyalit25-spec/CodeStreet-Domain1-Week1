# Week 1 – Day 4: Conditional Statements and Loops

## Challenge
Challenge 20 – CodeStreet

## Organizer
American Express

## Domain
AI & Data Intelligence

## Objective
To understand Python conditional statements and looping concepts by solving five programming exercises.

## Topics Covered

### 1. Even or Odd
Used if-else statements and the modulus operator to identify even and odd numbers.

```python
num = int(input("Enter a number: "))

if num % 2 == 0:
    print("Even Number")
else:
    print("Odd Number")
```

### 2. Positive, Negative or Zero
Used if, elif and else statements to identify the number type.

```python
num = int(input("Enter a number: "))

if num > 0:
    print("Positive Number")
elif num < 0:
    print("Negative Number")
else:
    print("Zero")
```

### 3. Largest of Three Numbers
Compared three numbers using conditional statements.

```python
a = int(input("Enter first number: "))
b = int(input("Enter second number: "))
c = int(input("Enter third number: "))

if a >= b and a >= c:
    print("Largest:", a)
elif b >= a and b >= c:
    print("Largest:", b)
else:
    print("Largest:", c)
```

### 4. Print Numbers from 1 to 10
Used a for loop to print numbers from 1 to 10.

```python
for i in range(1, 11):
    print(i)
```

### 5. Multiplication Table
Used a for loop to generate a multiplication table.

```python
num = int(input("Enter a number: "))

for i in range(1, 11):
    print(num, "x", i, "=", num * i)
```

## Learning Outcomes
- Understood if, elif and else statements.
- Practised comparison and logical operators.
- Learned for loops and range().
- Solved five Python programming exercises.
- Improved problem-solving skills.

## Conclusion
Day 4 provided practical experience in conditional statements and loops through five Python exercises.

## Evidence
- Python program screenshots
- Program output screenshots
- Jupyter Notebook file
