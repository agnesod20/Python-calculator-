# Python-calculator-
print ("          HELLO,welcome to my easy peasy use calculator")
print ("How to use;")
print ("1. Put in the operation sign;")
print ("           • To add; +")
print ("           • To subtract; -")
print ("           • To mutiply,input; *")
print ("           • To divide; /")
print("2. ENTER KEY")
print ("3. Put in your first number")
print ("4. Put in your second number")
print("5. ENTER KEY")
print ("LET'S GOOOOO!!!!")
print(" ")
print(" ")
while True:
    op = input("Enter operator (+, -, *, /) or 'q' to quit: ")
    if op == 'q': break
    a, b = float(input("First number: ")), float(input("Second number: "))
    if op == '+': print(a + b)
    elif op == '-': print(a - b)
    elif op == '*': print(a * b)
    elif op == '/': print(a / b if b != 0 else "Cannot divide by zero")
done 
