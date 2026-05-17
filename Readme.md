
# <-------------------------------Assignment------------------------------------------------>

## Task 1: Write Sales Records to a File

1. Create a list of sales amounts: `sales = [1200, 450, 980, 1500, 3000]`.
2. Open a file named `sales_data.txt` in write mode.
3. Write each sale on a new line in the file.
4. Close the file, then reopen it and print its contents.
5. Extra (optional): Write the data in comma-separated format instead of separate lines.

## Task 2: Read File in Different Ways

Using the same sales_data.txt file (assuming the standard newline format from Task 1):

1. Read the entire file using .read() and print it.
2. Read the first line using .readline().
3. Read all lines using .readlines() and convert them into a list of integers.
4. Ensure proper formatting and cleanup of newline characters.

## Task 3: Append New Sales

### Requirements:

Append these new sales to the same file: 5000, 2500, 1700.
After appending, reopen and print the entire updated file.
Extra (optional): Print the total number of lines after appending.

## Task 4: Generate Summary Report from File

### Requirements

Using only file reading operations and zero advanced libraries:
1. Read all sales values from `sales_data.txt`.
2. Convert them into integers.
3. Manually track, calculate, and print:
   * Total Sales
   * Highest Sale
   * Lowest Sale
   * Average Sale

## Task 5: Create Product Info File (User Input)

### Requirements

1. Query the user for 3 product names and their associated prices via inputs.
2. Store the pairs inside a text file named products.txt.
3. Format the written data exactly as: ProductName | Price
4. Read the text file back out and print each item cleanly parsed

## Task 6: Read File Safely (Error Handling via File Conditions Only)

### Requirements

1. Prompt the user for an arbitrary filename string to locate and load.
2. Confirm if the requested file is physically present using os.path.exists().
3. If it exists: read the contents and print them out.
4. If it is missing: intercept gracefully by printing "File not found. Please check the filename." rather than throwing fatal exception crashes.

## Task 7: Mini Project - Export Discounted Prices

### Requirements

1. Define a product dictionary:
   ```python
   prices = {
       "Mouse": 500,
       "Keyboard": 800,
       "Monitor": 7000,
       "Pendrive": 400,
       "Camera": 5000
   }

1. Prompt the user for a numeric discount percentage.
2. Apply the discount math across each item and export to discount_report.txt in the exact format: Product | Original Price | Discounted Price
3. Read the generated file back into the terminal workspace.

## Extra (optional): Append a summary breakdown block to the base of the file structure matching the keys:
* Total Items: X
* Average Discounted Price: Y


# Technical Implementation
Language: Python 3.14.4

Format: Jupyter Notebook (.ipynb)

#### ---------------- ####
# To get output of all tasks
The assignment logic is contained within the main script. To view the output of all tasks:

# jupyter notebook Assignment4.ipynb