## Loops in Python: Palindrome Number Checker

## 🎯 Aim
To write a Python program that checks whether a given number is a **palindrome** using loops.

## 🧠 Algorithm
1. Get input from the user and assign it to a variable `num`.
2. Assign the value of `num` to a temporary variable `temp`.
3. Initialize a variable `rev` to 0 (used to store the reversed number).
4. Use a `while` loop to reverse the digits:
   - While `temp > 0`:
     - `rev = (10 * rev) + temp % 10`
     - `temp = temp // 10`
5. After the loop, compare `rev` with `num`:
   - If equal, print that the number is a palindrome.
   - Else, print that it is not a palindrome.

## 🧾 Program
```
num = int(input("Enter a number: "))
temp = num
rev = 0
while temp > 0:
    rev = (10 * rev) + (temp % 10)
    temp = temp // 10
if rev == num and num >= 0:
    print("The number is a palindrome.")
else:
    print("The number is not a palindrome.")
```
## Output
<img width="447" height="256" alt="image" src="https://github.com/user-attachments/assets/c542e2e4-a6b9-43ec-972d-7df66788b6f7" />
<img width="303" height="42" alt="image" src="https://github.com/user-attachments/assets/83a29b01-083d-4ee6-a0a3-f3dda2503cab" />
<img width="301" height="47" alt="image" src="https://github.com/user-attachments/assets/46df3c4a-df14-4b37-80c5-b5ec39633dfc" />

## Result

Successfully wrote a Python program that checks whether a given number is a palindrome using loops.

