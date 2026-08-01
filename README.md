# teacher-management-system
# Teacher Information Program

name = input("Enter Teacher Name: ")
subject = input("Enter Subject: ")
experience = int(input("Enter Years of Experience: "))

print("\n----- Teacher Details -----")
print("Teacher Name :", name)
print("Subject      :", subject)
print("Experience   :", experience, "years")

if experience >= 10:
    print("Category     : Senior Teacher")
elif experience >= 5:
    print("Category     : Experienced Teacher")
else:
    print("Category     : New Teacher")
