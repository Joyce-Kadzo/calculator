# Simple Calculator in Python

A basic command-line calculator that performs arithmetic operations on two numbers.

## Overview

This Python program implements a simple calculator that takes two numbers and an operation as input, then performs the requested arithmetic operation (addition, subtraction, multiplication, or division) and displays the result.

## Features

- Supports four basic arithmetic operations:
  - Addition (+)
  - Subtraction (-)
  - Multiplication (*)
  - Division (/)
- Handles floating-point numbers
- User-friendly input prompts
- Formatted output showing the complete operation

## How to Use

1. Run the program
2. Enter the first number when prompted
3. Enter the second number when prompted
4. Choose an operation by entering one of the following symbols: +, -, *, /
5. View the result of the calculation

## Code Explanation

```python
# Get two numbers from user input and convert them to floats
num1 = float(input("Enter first Number:"))
num2 = float(input("Enter second number:"))

# Get the desired operation from the user
operation = input("Enter operation (+, -, *, /): ")

# Perform the requested operation and display the result
if operation == "+":  # addition
    result = num1 + num2
    print(f"{num1} + {num2} = {result}")

elif operation == "-": # subtraction
    result = num1 - num2
    print(f"{num1} - {num2} = {result}")

elif operation == "*": # multiplication
    result = num1 * num2
    print(f"{num1} * {num2} = {result}")

elif operation == "/": # division
    result = num1 / num2
    print(f"{num1} / {num2} = {result}")
```

## Example Usage

```
Enter first Number: 15
Enter second number: 3
Enter operation (+, -, *, /): *
15.0 * 3.0 = 45.0
```

## Getting Started

### Prerequisites
- Python 3.x installed on your system

### Running the Calculator
1. Save the code to a file (e.g., `calculator.py`)
2. Open a terminal or command prompt
3. Navigate to the directory containing the file
4. Run the script:
   ```bash
   python calculator.py
   ```

## Limitations

- Does not handle division by zero (will crash if user attempts to divide by zero)
- Does not validate input (will crash if non-numeric values are entered)
- Supports only two operands per calculation
- Limited to basic arithmetic operations

## Potential Enhancements

You could extend this calculator by:

1. Adding error handling for division by zero
2. Adding input validation to handle non-numeric inputs
3. Supporting additional operations (%, **, etc.)
4. Adding a loop to allow multiple calculations without restarting
5. Implementing memory functions (store/recall values)
6. Adding support for more than two operands
7. Creating a graphical user interface (GUI)

## Error Handling Note

The current implementation does not include error handling. If you enter invalid inputs (like text instead of numbers) or attempt division by zero, the program will terminate with an error message.

To make the calculator more robust, consider adding try-except blocks to handle potential errors gracefully.

## Author

This simple calculator was created as a demonstration of basic Python programming concepts including input handling, conditional statements, and arithmetic operations.
