# File Handling in Python: Count Lines Not Starting with 'T'

## 🎯 Aim
To write a Python program that counts the number of lines in a text file `story.txt` that do **not** start with the alphabet `'T'`.

## 🧠 Algorithm
1. Open the file `story.txt` in **read mode**.
2. Initialize a counter `count` to zero.
3. Iterate through each line of the file:
   - Check if the first character of the line is **not** `'T'`.
   - If the line does not start with `'T'`, increment the `count` by 1.
4. After processing all lines, print the `count` value, which represents the number of lines that do not start with `'T'`.

## 🧾 Program
```
# Initialize a counter count to zero
count = 0

# Open the file story.txt in read mode
with open("story.txt", "r") as file:
    # Iterate through each line of the file
    for line in file:
        # Check if the first character of the line is not 'T'
        if line and line[0] != 'T':
            count += 1

# Print the final count
print("Number of lines not starting with 'T':", count)
```

## Output
```
The sun rose over the quiet hills.
A small bird sang from the highest branch.
Clouds drifted slowly across the sky.
Today felt like the beginning of an adventure.
Everyone in the village was still asleep.
```

## Result
Thus a Python program has been created that counts the number of lines in a text file `story.txt` that do **not** start with the alphabet `'T'`.
