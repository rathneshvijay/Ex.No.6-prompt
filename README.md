# Ex.No.6 AI-Assisted Programming and Debugging

# Date:08/12/2026
# Register no: 212225050042
# Aim: Write and implement Python code that integrates with multiple AI tools to automate the task of interacting with APIs, comparing outputs, and generating actionable insights with Multiple AI Tools

#AI Tools Required:

1) ChatGPT
2) Google Gemini
3) Claude
4) Microsoft Copilot

# Explanation:
Experiment the persona pattern as a programmer for any specific applications related with your interesting area. 
Generate the outoput using more than one AI tool and based on the code generation analyse and discussing that. 
Learnerss generate

Python
C
Java
using AI.

Then

identify bugs
optimise code
explain complexity
generate unit tests
Finally compare manual coding versus AI-assisted coding. 
Deliverable

## OBJECTIVE
To learn how to design effective prompts for AI tools to assist in programming tasks related to mini and final-year projects. To understand how AI tools help in writing Python code, integrating APIs, comparing outputs, and generating actionable insights.

## 1. INTRODUCTION
AI-assisted programming uses Artificial Intelligence tools to generate, analyse, debug, and optimise computer programs. AI tools help programmers reduce development time and improve coding efficiency.

Some commonly used AI tools are:

ChatGPT
Google Gemini
Claude
Microsoft Copilot
These tools can generate programs in different programming languages, identify errors, suggest improvements, explain complexity, and generate unit test cases.
## 2. EXERCISE DESCRIPTION
In this experiment, programs are generated using AI tools in three programming languages:

Python
C
Java
The generated programs are analysed to identify bugs, optimise code, explain time and space complexity, and generate unit tests.

Finally, manual coding and AI-assisted coding are compared based on accuracy, speed, debugging, and efficiency.

## 3. PROBLEM STATEMENT
Write a program to find the smallest number in an array using Python, C, and Java.

## 4. PROMPT DESIGN

The following prompts are used with different AI tools.

Prompt 1 – Code Generation:

Write a program to find the smallest number in an array using Python, C, and Java. Provide simple and understandable code with sample output.

Prompt 2 – Bug Identification:

Analyse the generated programs and identify possible errors. Explain the bugs and provide corrected code.

Prompt 3 – Code Optimisation:

Optimise the generated programs by reducing unnecessary operations. Explain the improvements.

Prompt 4 – Complexity Analysis:

Analyse the time and space complexity of the programs using Big-O notation.

Prompt 5 – Unit Test Generation:

Generate unit test cases for normal input, negative numbers, single-element arrays, duplicate elements, and empty arrays.

## 5. IMPLEMENTATION

### A. PYTHON PROGRAM

**Program:**

```python
arr = [25, 10, 45, 5, 30]

smallest = arr[0]

for num in arr:
    if num < smallest:
        smallest = num

print("Smallest number in the array:", smallest)
```

**Output:**
```text
Smallest number in the array: 5
```

### B. C PROGRAM

**Program:**

```c
#include <stdio.h>

int main() {
    int arr[] = {25, 10, 45, 5, 30};
    int n = 5;
    int smallest = arr[0];

    for (int i = 1; i < n; i++) {
        if (arr[i] < smallest) {
            smallest = arr[i];
        }
    }

    printf("Smallest number in the array: %d", smallest);

    return 0;
}
```

**Output:**

```text
Smallest number in the array: 5
```

### C. JAVA PROGRAM

**Program:**

```java
class SmallestNumber {
    public static void main(String[] args) {

        int[] arr = {25, 10, 45, 5, 30};

        int smallest = arr[0];

        for (int i = 1; i < arr.length; i++) {
            if (arr[i] < smallest) {
                smallest = arr[i];
            }
        }

        System.out.println("Smallest number in the array: " + smallest);
    }
}
```

**Output:**

```text
Smallest number in the array: 5
```


## 6. BUG IDENTIFICATION AND DEBUGGING

Bug identification is the process of finding errors in a program. AI tools help identify errors and suggest suitable corrections.

| Possible Bug | Solution |
|---|---|
| Empty array error | Check whether the array contains elements. |
| Incorrect comparison | Use the correct less-than (`<`) operator. |
| Incorrect initial value | Initialise the smallest value with the first element. |
| Array index error | Check array boundaries before accessing elements. |

**Result:** The possible errors were identified, and suitable corrections were suggested.

## 7. CODE OPTIMISATION

Code optimisation improves program performance by reducing unnecessary operations.

The following techniques are used:

1. Use a single loop to find the smallest element.
2. Avoid unnecessary variables.
3. Initialise the smallest value with the first element.
4. Avoid sorting the entire array.
5. Use efficient comparisons with the less-than (`<`) operator.

**Result:** The programs were optimised using a simple and efficient approach.

---

## 8. TIME AND SPACE COMPLEXITY ANALYSIS

Time complexity describes how the execution time increases with input size. Space complexity describes the additional memory used by the program.

| Programming Language | Time Complexity | Space Complexity |
|---|---|---|
| Python | O(n) | O(1) |
| C | O(n) | O(1) |
| Java | O(n) | O(1) |

Where, n represents the number of elements in the array.

**Explanation:**

- Time Complexity – O(n): The program checks each array element once.
- Space Complexity – O(1): The program uses only a fixed amount of extra memory.

---

## 9. UNIT TEST CASE GENERATION

Unit testing checks whether a program produces the expected output for different inputs.

| Test Case | Input | Expected Output |
|---|---|---|
| Normal input | [25, 10, 45, 5, 30] | 5 |
| Negative numbers | [-5, -2, -8] | -8 |
| Single element | [15] | 15 |
| Duplicate elements | [10, 5, 5, 30] | 5 |
| All positive numbers | [20, 15, 25, 10] | 10 |
| Empty array | [] | No elements |

**Result:** Different test cases were generated to verify the correctness of the programs.

---

## 10. COMPARISON OF MULTIPLE AI TOOLS

The following AI tools can be used to generate and analyse programs.

| AI Tool | Main Features |
|---|---|
| ChatGPT | Code generation, debugging, and explanation |
| Google Gemini | Code generation and problem-solving |
| Claude | Code analysis and optimisation |
| Microsoft Copilot | Code suggestions and debugging |

These AI tools help programmers generate code, identify errors, and improve program quality.

---

## 11. MANUAL CODING VS AI-ASSISTED CODING

| Manual Coding | AI-Assisted Coding |
|---|---|
| Code is written manually. | Code is generated using AI tools. |
| Requires more development time. | Saves development time. |
| Errors are identified manually. | AI helps identify errors. |
| Testing is performed manually. | AI can generate test cases. |
| Requires programming knowledge. | Provides code explanations and suggestions. |

**Observation:**

Manual coding improves programming knowledge and logical thinking. AI-assisted coding reduces development time and helps with debugging, optimisation, and testing.

---

## 12. ADVANTAGES OF AI-ASSISTED PROGRAMMING

1. Reduces coding time.
2. Helps identify programming errors.
3. Improves code quality.
4. Generates test cases automatically.
5. Supports multiple programming languages.
6. Helps beginners understand programming concepts.

---

## 13. LIMITATIONS OF AI-ASSISTED PROGRAMMING

1. AI may generate incorrect code.
2. Generated code requires verification.
3. AI may not understand all project requirements.
4. Overdependence on AI can reduce independent problem-solving skills.
5. Security and performance issues must be checked.

---

## 14. CODE QUALITY ANALYSIS

The programs were evaluated based on different code quality factors.

| Evaluation Criteria | Python | C | Java |
|---|---|---|---|
| Readability | Excellent | Good | Good |
| Simplicity | Excellent | Good | Good |
| Code Reusability | Good | Moderate | Good |
| Execution Efficiency | Good | Very Good | Good |
| Maintainability | Good | Good | Good |

**Observation:**

All three programs successfully find the smallest number in an array. Python provides simple syntax, C offers efficient execution, and Java provides structured programming.

---

## 15. CONCLUSION

AI-assisted programming is useful for developing software applications efficiently. In this experiment, programs to find the smallest number in an array were successfully generated using Python, C, and Java with the support of multiple AI tools. The programs were analysed for bugs, optimised, and tested using different test cases. Time and space complexity were also evaluated. This experiment demonstrates how AI tools support programming, debugging, optimisation, and code quality analysis.


# Result: The corresponding Prompt is executed successfully.
