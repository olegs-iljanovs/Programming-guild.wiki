# Objective:
Write a Python function generate_sales_report that takes in sales data and generates a summary report of the top N performers. The function should output a formatted string or list showing the name of each top performer and their sales.

## sales_data (list of dictionaries): Each dictionary represents an individual's sales details with the following keys:
    name (string): Name of the salesperson.
    sales (float): Total sales amount for the individual.
    Example:
    [
        {"name": "Alice", "sales": 3500.75},
        {"name": "Bob", "sales": 2000.50},
        {"name": "Charlie", "sales": 5000.00}
     ]
    top_n (integer): The number of top performers to include in the report.

Expected Result:

    Input (dynamic):
        sales_data = [
    {"name": "Alice", "sales": 3500.75},
    {"name": "Bob", "sales": 2000.50},
    {"name": "Charlie", "sales": 5000.00},
    {"name": "David", "sales": 4200.00},
    {"name": "Eva", "sales": 3000.00}
     ]
    top_n = 3

    Output:

        Top 3 Sales Performers:
        1. Charlie - $5000.00
        2. David - $4200.00
        3. Alice - $3500.75

**Estimation: 0.5MD**
