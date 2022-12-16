Say you’re in a game of Dungeons n’ Dragons and you lost your favourite dice. Looking up a dice roll is boring, so let’s create one instead!

To do this, we’ll need to `import` a new module capable of randomly selecting a number. Python makes importing new modules/libraries easy.
```python
# Example: Importing a module in Python
import random
```
To use functions from this module, we need to preface our calls with `random.` to specify we are using that module. For this activity, we are interested in `randint()`.
```python
# Call the randint function to randomly generate an integer between 1 and 6.
random.randint(1,6)
```
- If you're following along on Micro:Bit, you have already been doing this with `basic.show_string()`
- `print()` and `input()` are imported by default and are a part of the `builtins` module. So technically, we're using `builtins.print()`.

**Why aren't these modules always available?**  
Well, if every function or feature made at the time was imported in any program regardless of its requirements, memory and storage requirements would be huge!

**Activity:** Create a program that can randomly roll a dice with a player-specified amount of sides

---
# Extension

- We can remove the need for `random.` before calling `randint` by adjusting the import statement:
  ```python
  from random import randint   # Can now use randint(1,6)
  ```
- This will import only the `randint` function from the random module.
- This is a more optimal way of importing if you only need a few functions.

**Activity:** Ask the user if they would like to roll again. If yes, repeat the dice roll using a While loop