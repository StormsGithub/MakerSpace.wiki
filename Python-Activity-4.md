### User input
The input of a user can be obtained in the terminal by using the input() function. When the interpreter reads the code, it will pause when it reaches input() until the user enters some form of response.
We can also add a string (remember the double quotes!) inside the parenthesis to print a question and prompt the correct response from the user.
- **Example:** Asking the user for their name and printing it back to the terminal.
  ```python
  name = input("What is your name?")
  print(name)
  ```
  ```markdown
  OUTPUT:
  What is your name?
  > Thomas
  Thomas
  ```

**Activity:** Have the user input two numbers. Add them together and print the result

------------------------
### Troubleshooting
Do you notice anything with the result? You may have found that `1 + 2 = 12` or a similar issue. Let’s try printing what data type our variables are with the `type()` function:
```python
print(type(var1))
print(type(var2))
print(type(result))
```
```markdown
OUTPUT:
<class> 'str'>
<class> 'str'>
<class> 'str'>
```
Here we see that the input() function returns a string rather than an integer, so doing `var1 + var2` or `1 + 2` concatenates the Strings to form `var1var2`.

The solution is to `cast` the input to the correct data type.
```python
var1 = int(input("Enter first number:"))
var2 = int(input("Enter second number:"))
```
Amend your code with the above example and try it again.

Would this work for decimal inputs too? What adjustments would you have to make?