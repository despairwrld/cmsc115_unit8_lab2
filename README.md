# Reflection – AI Number Program Lab

##  Student Name:
Addison

##  GitHub Repository Link:
https://github.com/despairwrld/cmsc115_unit8_lab2

## Iteration 1

What the AI code does:
Creates Output: org.opentest4j.AssertionFailedError:
Expected :9
Actual   :26
-

Tests passed/failed:
3 failed; 1 pass
-

What surprised you:
That AI Failed so fast with only a few lines of code
-

Commit message:
Iteration 1: AI-generated implementation
-

---

## Iteration 2

What changed:
Replaced the original method with a method that searches the integer array and returns its largest value.
-

What improved:
Method now correctly identifies largest number.
-

What still failed and why:
Empty array test failed due to the method attempting to access a value that was not there
-

Commit message:
Iteration 2: largest value implementation
-

---

## Iteration 3

Final behavior:
All tests now pass and return largest integer.
-

What was fixed:
Empty array checking
-

What you learned:
I learned AI is not infalliable, as well as the benefit of taking coding slow and testing a segment at a time.
-

Commit message:
Iteration 3: final version passing all tests
-

---

## Final Reflection

- How did AI responses change across prompts?
- The AI responses became more specific as I changed the prompts. The first prompt generated a method that calculated the sum of the array. The second prompt focused on finding the largest number, and the third prompt added a way to handle empty arrays. Each prompt helped improve the method and address a different requirement.
- How did testing affect your changes?
- Testing helped me identify problems that I might not have noticed just by looking at the code. The JUnit tests showed that the largest-value implementation worked for normal arrays, single values, and negative numbers, but failed when the array was empty. This helped me understand what needed to be fixed in the final iteration.
- What did version control help you understand?
- Version control helped me understand the importance of tracking changes throughout the development process. By creating separate commits for each iteration, I could keep a record of how the program improved and go back to earlier versions if necessary. It also helped me see how small, organized changes make debugging easier.