from datetime import datetime

birthday_str = input("Enter your birthday (YYYY-MM-DD): ")

birthday = datetime.strptime(birthday_str, "%Y-%m-%d")

today = datetime.now()

birthday_this_year = birthday.replace(year=today.year)

if birthday_this_year < today:
    birthday_this_year = birthday_this_year.replace(year=today.year + 1)

days_left = (birthday_this_year - today).days

print(f"There are {days_left} days left until your birthday!")
