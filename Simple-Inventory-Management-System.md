# Objective:
Write a program that allows users to manage an inventory of products. The program should support adding new products, updating stock, removing products, and displaying the current inventory in a tabular format.

## Requirements:
1. Input Parameters:
Products: A list of dictionaries, where each dictionary represents a product with:
id (integer): Unique identifier for the product.
name (string): Name of the product.
quantity (integer): Number of items in stock.
2. Features to Implement:

### Add Product:
Input: id, name, quantity
Add the product to the inventory if the id is unique.
If id already exists, reject the addition.

### Update Stock:
Input: id, quantity
Find the product by id and update its quantity.
If the product does not exist, display an appropriate message.

### Remove Product:
Input: id
Remove the product from the inventory if it exists.
If the product does not exist, display an appropriate message.
Display Inventory:

Show the current inventory in a neat tabular format.
Example output:

`ID    Name         Quantity
---------------------------
1     Apples       50
2     Bananas      30
3     Oranges      20`

**Edge Cases to Handle:**
Attempting to add a product with a duplicate id.
Updating stock or removing a product for a non-existent id.
Displaying an empty inventory.

Here’s a list of sample products you can use to initialize your inventory:
`products = [`
    `{"id": 1, "name": "Apples", "quantity": 50},`
    `{"id": 2, "name": "Bananas", "quantity": 30},`
    `{"id": 3, "name": "Oranges", "quantity": 20},`
    `{"id": 4, "name": "Grapes", "quantity": 40},`
    `{"id": 5, "name": "Mangoes", "quantity": 25}`
`]`

### Rules:
1. Use OOP for the implementation
2. Write unit tests for your newly added methods