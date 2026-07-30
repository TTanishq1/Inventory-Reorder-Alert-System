# Inventory-Reorder-Alert-System
Description: You'll be given a small stock CSV file with columns like item name, current quantity, and reorder threshold. Your job is to write a Python script that reads this file, checks each item against its threshold, and flags anything running low.
Loop through the stock data using a dictionary or list of dictionaries → compare current quantity vs. threshold using conditionals → collect every item that needs restocking → generate a clean "restock needed" report, either printed to console or written out as a text/CSV summary.
Think of this as the quiet backend job a warehouse team relies on every morning nobody notices it until it's missing, and then stock quietly runs out.

Project Flow

1. First, I loaded the inventory.csv file using pandas.
2. Then I went through each item one by one in a loop.
3. For each item, I checked if the current quantity was less than or equal to the threshold.
4. Whichever items were low, I added them to a list called restock_list, and ignored the rest.
5. Then I checked how serious it was if the stock was really low, I marked it as "Critical," otherwise "Low."
6. After that, I calculated how many units should be ordered to bring the stock back to a healthy level.
7. I printed everything out as a readable report.
8. I also saved that report into a new CSV file.
9. I printed a fake email-style message listing the items that need restocking.
10. At the end, I wrote down what I could improve with more time like making it run automatically, sending a real email, or using live data instead of a CSV.
