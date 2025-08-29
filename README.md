# Discount Calculator

A Python application that calculates the final price of an item after applying a discount, with the condition that discounts are only applied if they are 20% or higher.

## Description

This program implements a discount calculation system with the following functionality:

- **Conditional discount application**: Discounts are only applied if they are 20% or higher
- **User-friendly interface**: Interactive prompts for price and discount input
- **Comprehensive output**: Shows original price, discount amount, final price, and savings
- **Input validation**: Handles invalid inputs and negative values
- **Test functionality**: Includes test cases to verify the calculator works correctly

## Core Function

### `calculate_discount(price, discount_percent)`

**Parameters:**
- `price` (float): The original price of the item
- `discount_percent` (float): The discount percentage

**Returns:**
- `float`: The final price after discount (if applicable) or original price

**Logic:**
- If `discount_percent >= 20`: Apply discount and return discounted price
- If `discount_percent < 20`: Return original price unchanged

## Features

### 1. Main Program
- Interactive user input for price and discount percentage
- Clear, formatted output with currency symbols
- Error handling for invalid inputs
- Detailed results showing whether discount was applied

### 2. Input Validation
- Ensures numeric input for price and discount
- Prevents negative prices and discount percentages
- Graceful error handling with informative messages

### 3. Test Function
- Pre-defined test cases to verify functionality
- Demonstrates various scenarios (discount applied/not applied)

## Sample Usage

### Example 1: Discount Applied (≥20%)
```
Enter the original price of the item: $100
Enter the discount percentage: 25

--- Results ---
Original price: $100.00
Discount percentage: 25.0%
Discount applied: $25.00
Final price after discount: $75.00
You saved: $25.00
```

### Example 2: No Discount Applied (<20%)
```
Enter the original price of the item: $50
Enter the discount percentage: 15

--- Results ---
Original price: $50.00
Discount percentage: 15.0%
No discount applied (discount must be 20% or higher)
Final price: $50.00
```

## Test Cases

The program includes built-in test cases that demonstrate:

| Price | Discount | Expected Result | Status |
|-------|----------|----------------|---------|
| $100 | 25% | $75.00 | Discount applied |
| $50 | 15% | $50.00 | No discount |
| $200 | 30% | $140.00 | Discount applied |
| $75 | 10% | $75.00 | No discount |
| $120 | 20% | $96.00 | Discount applied (exactly 20%) |

## How to Run

### Running the Main Program
1. Save the script as `discount_calculator.py`
2. Run: `python discount_calculator.py`
3. Follow the prompts to enter price and discount percentage
4. View the calculated results

### Running Tests
1. Uncomment the line `# test_function()` at the bottom of the script
2. Run the script to see test results alongside the main program

## Error Handling

The program handles various error conditions:

- **Invalid input**: Non-numeric values for price or discount
- **Negative values**: Prevents negative prices or discount percentages
- **Unexpected errors**: Catches and displays any unforeseen issues

## Requirements

- **Python Version**: Python 3.x
- **Dependencies**: None (uses only built-in Python functions)
- **Operating System**: Cross-platform (Windows, macOS, Linux)

## Code Structure

```
discount_calculator.py
├── calculate_discount()     # Core discount calculation function
├── main()                  # User interface and input handling
├── test_function()         # Test cases for verification
└── __main__ execution      # Program entry point
```

## Key Learning Points

- **Conditional logic**: Using if-else statements for decision making
- **Function design**: Creating reusable functions with clear parameters
- **User input handling**: Using `input()` and type conversion
- **Error handling**: Try-catch blocks for robust programs
- **String formatting**: Using f-strings for clean output display
- **Input validation**: Checking for valid ranges and types
