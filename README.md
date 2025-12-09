---

# **StudentReportGenerator**

`StudentReportGenerator` is a Java console application that collects student academic data and generates a formatted performance report. It allows a teacher or user to input school information, student names, and subject scores, then outputs a complete summary including averages and grade distributions.

---

## **Features**

* **Interactive Input**

  * School name, teacher name, grade level, academic year
  * Number of students and subjects
  * Each student’s name and their scores across all subjects

* **Automated Calculations**

  * Per-student average score
  * Per-student letter grade (A–F)
  * Per-subject class average
  * Overall class average
  * Grade distribution counts (number of A’s, B’s, C’s, etc.)

* **Formatted Report Output**

  * Clean tabular display of:

    * Students
    * Their scores
    * Individual averages and grades
  * Summary section showing:

    * Subject averages
    * Overall class average
    * Count of each grade category

---

## **How It Works**

1. The program prompts the user for basic school metadata.
2. It then asks for the names of students and marks for each subject.
3. For each student, the program collects their name and subject scores.
4. Once all input is complete, it:

   * Computes averages
   * Assigns grades
   * Formats a detailed report using aligned columns
5. The final report is printed to the console.

---

## **Technologies Used**

* Java (Standard Edition)
* `Scanner` for user input
* String formatting via `String.format()` and `StringBuilder`

---

## **How to Run**

Compile:

```bash
javac StudentReportGenerator.java
```

Run:

```bash
java StudentReportGenerator
```

Follow the prompts to enter the required information.

---
