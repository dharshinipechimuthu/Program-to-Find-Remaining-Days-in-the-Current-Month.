# Program-to-Find-Remaining-Days-in-the-Current-Month.
import datetime
import calendar

# Read date from user
date_str = input("Enter today's date (DD-MM-YYYY): ")
day, month, year = map(int, date_str.split('-'))

# Get total days in the month
total_days = calendar.monthrange(year, month)[1]

remaining_days = total_days - day

print("Total remaining days in the current month are:", remaining_days)

Output:
Enter today's date (DD-MM-YYYY): 10-02-2026
Total remaining days in the current month are: 18
