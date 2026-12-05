# C++ programming exercises

A collection of standalone C++ examples covering object-oriented programming and language fundamentals.

## Topics

| Topic | Examples |
| --- | --- |
| Constructors | BasicConstrut.cpp, ParaConstrut.cpp |
| Inheritance | Inheritance.cpp, Inheritance2.cpp |
| Polymorphism | Polymorphism.cpp, Virtual_Function.cpp |
| Operator overloading | Operator_overloading1.cpp, Operator_overloading2.cpp |
| Exception handling | Exception_handling.cpp |
| Templates | class_template.cpp |

## Running an example

Install a C++ compiler such as GCC. Compile one source file at a time:

```sh
g++ -std=c++17 Exception_handling.cpp -o example
./example
```

On Windows, run the resulting executable from PowerShell. Prefer compiling from source instead of running committed binaries.

The repository also contains individual Java and Python arithmetic examples. These are learning exercises, not a single application. A full compilation audit has not been performed.

## Exercise index

| Topic | Source |
| --- | --- |
| Object construction | BasicConstrut.cpp, ParaConstrut.cpp |
| Friend functions | FriendFn.cpp, Friend_Function.cpp |
| Static members | Staticdata&fn.cpp |
| Inline functions | InlineSum.cpp |
| Abstraction | abstract_class.cpp |
| Operator overloading | Operator_overloading1.cpp, Operator_overloading2.cpp, Operator_overloading3.cpp |
| Combined OOP | operator_overloading_and_Function_overriding.cpp |
| Additional examples | ComplexNum.cpp, PatientInfo.cpp |

## Practice workflow

Read the selected program, identify its classes and entry point, compile it independently, and compare its output with a hand-worked example. For debugging, enable compiler warnings using `-Wall -Wextra`. The files are independent exercises and should not all be linked into a single executable.
