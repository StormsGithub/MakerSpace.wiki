### Simple Calculator
An `if` statement is a type of conditional statement, capable of comparing multiple criteria.
- If this comparison evaluates as True, the indented code underneath will be executed.
- If it is False, the code is ignored and the interpreter skips that to the next piece of code that is inline.
  ```python
  # Evaluates as False, the indented code is skipped
  if 1 == 2:
      print("1 is equal to 2! (apparently)")
  
  # Evaluates as True, the indented code is executed
  if 1 < 5:
      print("1 is less than 5!")
  ```

### Assignment vs Comparison
Notice the double equal signs in the first example?

While `=` is the sign for assignment, `==` is the sign for comparison. When making a conditional statement comparing two items and checking if they are equal, you must use double equal signs to denote that it is a comparison rather than an assignment (you are asking if x equals y, not setting x equal to y).

- The colon at the end of each statement is so the interpreter knows the following indented code belongs to that statement.
- There’s a variety of operators you can use in conditional statements.

  | Definition | Operator | Example |
  |------------|----------|---------|
  | Equal to | == | if name == "Bob": |
  | Not equal to | != | if x != 21: |
  | Greater than | > | if age > 21 |
  | Greater than or equal to | >= | if 5 >= 5: | 
  | Less than | < | if numPotatoes < 2: |
  | Less than or equal to | <= | if 10 <= 12 |

**Activity:** Create a calculator that takes in two numbers from the user. Add or subtract them depending on user input

Pseudo-Code to begin the problem:
```
USER Selects ADD or SUBTRACT

USER ENTERS TWO NUMBERS

IF USER entered ADD
    ADD NUMBERS

ELSE IF USER entered SUBTRACT
    SUBTRACT NUMBERS

PRINT(result)
```

---------
### Troubleshooting

- Take care when operating with Integers and Floats together, as your results could be truncated!
- Here's an example of truncating
```python
myInt = 1
myFloat = 1.5

result = myInt * myFloat
print(int(result))
```