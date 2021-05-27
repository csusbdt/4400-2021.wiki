~~~
Course              : CSE 4400 Game Design
Quarter             : Fall 2021
Prerequisites       : CSE 2020
Instructor          : "David Turner" <dturner@csusb.edu>
Office hours        : Direct message me over Discord or send me an email if you have personal questions.
~~~

## Learning Objectives

* Learn video game design principles.
* Improve ability to create video games.

## Discord

I will regularly make myself available on Discord to answer questions.

## Course Format

UNDER CONSTRUCTION

Course requirements are flexible in order to allow students to explore game design in a way that is most beneficial to them.
Students can emphasize theory or practice, depending on their learning goals.

Your grade for the course depends on completing the following assignments.

| Assignment                | Points | Deadline             |
|---------------------------|:------:|----------------------|
| Event 1                   | 12     | last progress report |
| Event 2                   | 12     | last progress report |
| Event 3                   | 12     | last progress report |
| Progress Report 1         |  8     |   Feb 4    |
| Progress Report 2         |  8     |   Feb 18   |
| Progress Report 3         |  8     |   Mar 4    |
| Progress Report 4         |  8     |   Mar 18   |
| Progress Report 5         |  8     |   Apr 1    |
| Progress Report 6         |  8     |   Apr 15   |
| Progress Report 7         |  8     |   Apr 29   |
| Progress Report 8         |  8     |   May 13   |

## Course Grade Calculation

There is a total of 100 possible points.
I will compute your final course grade by adding all points you earned
and then use the following scale to assign a letter grade. 

| Points   | Grade |
|----------|:-----:|
| 94 - 100 |   A   |
| 90 - 93  |   A-  |
| 87 - 89  |   B+  |
| 83 - 86  |   B   |
| 80 - 82  |   B-  |
| 77 - 79  |   C+  |
| 74 - 76  |   C   |
| 70 - 73  |   C-  |
| 67 - 69  |   D+  |
| 63 - 66  |   D   |
| 60 - 62  |   D-  |
|  0 - 59  |   F   |

## Readability Criteria for Source Code

Program readability is important because code is read over and over again in the process of fixing bugs and adding new functionality.  The following is a description of the criteria I use for my own development projects.

| Criterion | Description |
|-----------|-------------|
| Patterns | Does the code adhere to patterns? To what degree can you predict how functionality was implemented by remembering a pattern rather than reading code? |
| Organization | Is it easy to locate the file that contains specific implementation details?  Within a source code file is it easy to find the code implements specific functionality? |
| Expressive and clear naming | Do variables, functions and classes have names that clearly express their purpose in the program? |
| Clear responsibilities | Are responsibilities of functions, classes and other constructs clear and consistent with their names? Is the code structured to avoid reliance on side effects produced by functions? |
| Narrow scope | Are identifiers  (such as variables and function names) given as narrow a scope as possible? |
| Non-redundant | When 2 or more places inside a program need to perform the same activity, is that activity defined as a function and called as such from where it is needed? |
| Cleanliness | Have unnecessary variables and logic been removed from the code? |
| Assertions | Are assertions used to express and verify important preconditions and application state? |
| Errors | Is the code written to help determine the source of errors that may be otherwise difficult to determine? |
| Logical indentation | Does indentation show logical structure? |
| Consistent indentation | Does indentation follow a consistent policy? |
| Portable indentation | If tabs are used for indentation, are they used everywhere instead of spaces?<br><br> _Keep in mind that tabs display differently in different viewing and editing tools. This is a problem if you mix spaces with tabs to achieve indentation. If you use tabs, then make sure that you do not use spaces anywhere in your code to achieve indentation._ |
| Logical spacing | Does spacing show logical structure? |
| Consistent spacing | Does spacing follow a consistent policy? |
| Necessary comments | Are comments included when needed? |
| Unnecessary comments | Are superfluous comments omitted? Prefer assertions over comments to document your design. |
| Spelling | Are user-defined identifiers free of spelling errors? Are comments and other documentation free of spelling and grammatical errors? |
| Maximum specificity | Are there conditional expressions that can be made more specific?<br><br>example: x === -1 is more specific than x < 0<br><br>This criterion is similar to _narrow scope_ but I put it last because I prefer to violate this rule sometimes. |
| No warnings | Does your IDE and other build tools report warnings? Never ignore a warning and resist disabling warnings.  Disable only specific warnings that you are 100% sure can not be fixed reasonably in another way.  Warnings will save you a lot of time. |
| Minimal workarounds | Does your code include workarounds for errors that you couldn't fully understand? If you believe something you wrote should work but doesn't, discover the source of the error rather than coding around it. However, some errors result from bugs in the operating system, browser or other runtime system you depend on, which requires a workaround. |

## Academic Integrity

Using free open source code written by others is standard practice in software engineering.
So you can include code written from others in your work, but make sure that you label it as such.

## Students with disabilities

If you are in need of an accommodation for a disability in order to participate in this class, please let me know as soon as possible and also contact Services to Students with Disabilities at UH-183, (909) 537-5238.
