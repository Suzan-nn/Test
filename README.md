# Test
age = int(input("Enter your age: "))
if age >= 18:
    print("You can watch any movie (including adult rated  movies).")
    

elif age >= 13 and age < 18:
    print("You can watch PG-13 and lower rated  movies only.")
    
elif age >=7 and age < 13:
    print("You can watch PG and G movies only.")
    
else:
    print("You can watch only G rated (General Audience) movies ")
