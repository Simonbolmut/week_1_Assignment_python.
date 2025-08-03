week_1_Assignment_python.

if operation == '+':
    result = num1 + num2
    print(f"\n🎉 Easy! {num1} + {num2} = {result}")
elif operation == '-':
    result = num1 - num2
    print(f"\n📉 Alright! {num1} - {num2} = {result}")
elif operation == '*':
    result = num1 * num2
    print(f"\n💪 Boom! {num1} * {num2} = {result}")
elif operation == '/':
    if num2 != 0:
        result = num1 / num2
        print(f"\n➗ No problem! {num1} / {num2} = {result}")
    else:
        print("\n⚠️ Hold up! You can't divide by zero, my friend.")
else:
    print("\n❌ Hmm... that's not a valid operation. Try +, -, * or / next time.")
