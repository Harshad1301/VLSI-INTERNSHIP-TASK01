VLSI Internship – Task 01 (Specify Logic)

1. Objective
   The objective of this task is to understand and specify the logic of a simple      
   digital controller using a truth table.
   The controller uses four inputs:
   - Reset
   - Enable
   - Input A
   - Input B
   It produces one output based on the input conditions.

2. Logic Description
   The output becomes HIGH (1) only when:
    - Reset = 0
    - Enable = 1
    - Input A = 1
    - Input B = 1
   For all other input combinations, the output remains LOW (0).

   Boolean Expression:
   Y = NOT(Reset) AND Enable AND Input A AND Input B

3. Tools Used
   - Microsoft Excel – Used to create the truth table and calculate the output.
   - Notepad – Used to prepare this README file.

4. Project Files
   - practice-data.csv – Original input dataset.
   - working-output.xlsx – Working output file containing the truth table,       
     assumptions, and validation sheets.
   - README.txt – Project explanation and documentation.

5. Assumptions
   1. Reset is active HIGH.
   2. When Reset = 1, output is forced to 0.
   3. Enable = 1 allows the logic to operate.
   4. Enable = 0 forces the output to 0.
   5. Input A and Input B are binary inputs (0 or 1).
   6. The circuit is treated as combinational logic.

6. Limitations
   1. No clock signal is provided in the given dataset.
   2. Synchronous or asynchronous reset timing cannot be determined from the     
      available information.
   3. Missing or invalid input handling requires separate validation.

7. Validation Summary
   Three validation scenarios are included in the validation sheet:
    1. T01 – Normal input.
    2. T02 – Missing input.
    3. T03 – Constraint violation.
   Expected and observed results should be compared to determine whether each     
   test passes or fails. Tests should only be marked PASS after actual    
   validation.

8. Conclusion
   The truth table defines the output for all 16 possible binary input    
   combinations. The logic expression and assumptions are documented to make the    
   design understandable and reproducible.
