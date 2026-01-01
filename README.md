# Date Calculator in C

## Description
A lightweight C utility that calculates future dates using pointer arithmetic. It accurately handles month transitions, leap years, and year rollovers.

## Features
- **Leap Year Logic:** Validates leap years using standard Gregorian calendar rules.
- **Pointer Arithmetic:** Updates date variables (`mm`, `dd`, `yy`) directly via memory addresses.
- **Input Flexibility:** Accepts a starting date and an integer number of days to add.

## How to Run
1. Compile the code:
   ```bash
   gcc main.c -o datecalc
2. Run the executable:
   Bash
   ./datecalc
3. Enter input in the format MM DD YY DAYS_TO_ADD.
   Example: 02 28 2024 2 -> Output: 3 1 2024
