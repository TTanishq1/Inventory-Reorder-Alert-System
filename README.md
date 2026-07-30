# Inventory-Reorder-Alert-System
Description: You'll be given a small stock CSV file with columns like item name, current quantity, and reorder threshold. Your job is to write a Python script that reads this file, checks each item against its threshold, and flags anything running low.
Loop through the stock data using a dictionary or list of dictionaries → compare current quantity vs. threshold using conditionals → collect every item that needs restocking → generate a clean "restock needed" report, either printed to console or written out as a text/CSV summary.
Think of this as the quiet backend job a warehouse team relies on every morning nobody notices it until it's missing, and then stock quietly runs out.

Project Flow

1. First, I loaded the inventory.csv file using pandas.
<img width="752" height="303" alt="image" src="https://github.com/user-attachments/assets/4a1b06d8-2df2-49fc-ae21-9e5a4cd4c026" />

2. Then I went through each item one by one in a loop.
<img width="474" height="87" alt="image" src="https://github.com/user-attachments/assets/7d928e63-7230-40fe-88bd-938195a852c8" />

3. For each item, I checked if the current quantity was less than or equal to the threshold.
<img width="358" height="328" alt="image" src="https://github.com/user-attachments/assets/52a70a90-4978-43d0-8978-ce5bcc62bc9a" />

4. Whichever items were low, I added them to a list called restock_list, and ignored the rest.
<img width="342" height="140" alt="image" src="https://github.com/user-attachments/assets/706a4ab2-da5b-4a90-97fd-d2a0b47c5670" />

5. Then I checked how serious it was if the stock was really low, I marked it as "Critical," otherwise "Low."
<img width="439" height="76" alt="image" src="https://github.com/user-attachments/assets/e7b69f91-bebc-4a7b-b8e3-74771bfdffc9" />

6. After that, I calculated how many units should be ordered to bring the stock back to a healthy level.
<img width="804" height="151" alt="image" src="https://github.com/user-attachments/assets/9c43c5ad-b374-44a5-9f29-7b730ff91bc9" />


7. I printed everything out as a readable report.

8. I also saved that report into a new CSV file.
<img width="804" height="151" alt="image" src="https://github.com/user-attachments/assets/db3a148e-5057-4fab-9e93-0e8bc1f1edba" />

9. I printed a fake email-style message listing the items that need restocking.


<img width="471" height="173" alt="image" src="https://github.com/user-attachments/assets/5941c168-1dc5-4597-9ede-ff34c98cd8f8" />


10. At the end, I wrote down what I could improve with more time like making it run automatically, sending a real email, or using live data instead of a CSV.



