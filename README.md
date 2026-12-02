\# Delta Invoice Bot



This is the Team 5 project for Sprint 1 of Raya x Sprints. The bot is built in UiPath for Delta Trading.



Delta gets supplier invoices and someone has to check each one by hand. The bot does this check. It reads invoices.xlsx and compares every invoice with its purchase order. It then saves the result in output.xlsx, with a Status column (READY or HOLD) and a Reason column. The person in Accounts Payable only has to open the invoices on hold.



\## The rules



The bot checks each invoice in this order. The first rule that fails puts the invoice on hold.



1\. No PO number: HOLD, reason "Missing PO"

2\. Vendor is not on the approved list: HOLD, reason "Unknown Vendor"

3\. Invoice total is more than 2% away from the PO total: HOLD, reason "Amount differs from PO by more than 2%"



If none of them fails, the invoice is READY. An invoice that is exactly 2% away is still READY.



\## How to run it



1\. Open UiPath Studio and open bot/project.json

2\. Close bot/Output/output.xlsx if it is open in Excel

3\. Press Run

4\. Open bot/Output/output.xlsx and look at the result



The Output panel in Studio shows one line per invoice. The last line shows the totals. With the sample data it says: Done. READY 4 HOLD 4



\## What is in this repo



\- bot: the UiPath project, with the input file in Data and the result in Output

\- diagrams: the as-is and to-be process maps



\## What the bot does not cover



If invoices.xlsx is not there, the bot writes an error in the log and stops. If the file is there but cannot be read, the bot writes an error in the log. It does not check for missing columns or an empty file, because the sample data does not change.

