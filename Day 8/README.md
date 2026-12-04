# Python

Python is a high-level, interpreted, general-purpose programming language known for its simple syntax and readability. It is widely used in web development, automation, data science, and artificial intelligence.

## Features of Python

1. **Easy to Learn:** Simple syntax that is easy to understand and write.
2. **Interpreted Language:** Executes code without requiring manual compilation.
3. **Platform Independent:** Python programs can run on different operating systems.
4. **Dynamically Typed:** No need to declare variable types explicitly.
5. **Object-Oriented:** Supports classes, objects, inheritance, and polymorphism.
6. **Open Source:** Freely available to use and modify.
7. **Large Library Support:** Provides built-in modules and external libraries.
8. **Extensible:** Can be integrated with other programming languages like C and C++.

## Execution of a Python Program

Python follows an interpreter-based execution process.

**Steps involved:**

1. **Write Code:** Write the Python program in a `.py` file.
2. **Lexical Analysis:** The interpreter breaks the code into tokens.
3. **Parsing:** Checks the syntax and builds an internal structure.
4. **Compilation:** Converts the code into bytecode (`.pyc`).
5. **Execution:** The Python Virtual Machine (PVM) executes the bytecode.
6. **Output:** The result is displayed.

**Execution Flow:**

`Python Source Code (.py) → Compiler → Bytecode (.pyc) → Python Virtual Machine (PVM) → Output`

**Example:**

```
print("Hello, World!")
```

**Output:**

```
Hello, World!
```

### Viewing Bytecode

Python provides the built-in `dis` module to view the bytecode generated from a Python program.

```python
import dis

def add(a, b):
    return a + b

dis.dis(add)
