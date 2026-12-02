
**Class 08: Decision Making & Conditional Statements**

---

## Learning Objectives

এই ক্লাস শেষে শিক্ষার্থীরা শিখতে পারবে:

- Decision Making কী এবং কেন ব্যবহার করা হয়।
- Condition কীভাবে তৈরি ও যাচাই করতে হয়।
- `if` Statement কীভাবে কাজ করে।
- `if-else` Statement ব্যবহার করে সিদ্ধান্ত নিতে।
- `else if` ব্যবহার করে একাধিক Condition যাচাই করতে।
- একটি সংখ্যা Even নাকি Odd তা নির্ণয় করতে।

---

# 01. Decision Making in C

আমরা বাস্তব জীবনে প্রতিনিয়ত বিভিন্ন সিদ্ধান্ত নিয়ে থাকি।

যেমন:

- পরীক্ষায় Pass করলে Congratulations দেখানো হবে, Fail করলে Try Again দেখানো হবে।
- কোনো ব্যক্তির বয়স ১৮ বা তার বেশি হলে সে ভোট দিতে পারবে।
- একটি সংখ্যা জোড় হলে Even এবং বিজোড় হলে Odd দেখানো হবে।

Programming-এও বিভিন্ন Condition-এর উপর ভিত্তি করে Program-কে সিদ্ধান্ত নিতে হয়।

এই প্রক্রিয়াকে **Decision Making** বলে।

C Programming-এ Decision Making করার জন্য Conditional Statement ব্যবহার করা হয়।

প্রধান Conditional Statements:

- `if`
- `if-else`
- `if-else if-else`

---

# 02. Condition কী?

Condition হলো এমন একটি Expression, যার মাধ্যমে কোনো বিষয় যাচাই করা হয় এবং Result হিসেবে True অথবা False পাওয়া যায়।

C Programming-এ:

- Condition True হলে Result `1` হয়।
- Condition False হলে Result `0` হয়।

Condition তৈরির জন্য আমরা সাধারণত Relational Operator ব্যবহার করি।

### Relational Operators

| Operator | Meaning | Example |
|---|---|---|
| `>` | Greater than | `a > b` |
| `<` | Less than | `a < b` |
| `>=` | Greater than or equal | `a >= b` |
| `<=` | Less than or equal | `a <= b` |
| `==` | Equal to | `a == b` |
| `!=` | Not equal to | `a != b` |

### Example

```c
int a = 10;

printf("%d", a > 5);
```

**Output:**

```text
1
```

**ব্যাখ্যা:**

এখানে `a > 5` একটি Condition।

যেহেতু `a` এর Value 10 এবং 10, 5-এর চেয়ে বড়, তাই Condition True। এজন্য Output `1`।

আরেকটি উদাহরণ:

```c
int a = 10;

printf("%d", a < 5);
```

**Output:**

```text
0
```

এখানে 10, 5-এর চেয়ে ছোট নয়। তাই Condition False এবং Output `0`।

---

# 03. if Statement

`if` Statement ব্যবহার করে কোনো Condition যাচাই করা হয়।

যদি Condition True হয়, তাহলে `if`-এর ভিতরের Code Execute হবে। আর Condition False হলে `if`-এর ভিতরের Code Skip হবে।

### Syntax

```c
if (condition)
{
    // Code to execute if condition is true
}
```

এখানে:

- `if` হলো একটি Keyword।
- Parentheses `()`-এর মধ্যে Condition লেখা হয়।
- Curly Braces `{}`-এর মধ্যে Condition True হলে যে Code Execute হবে, তা লেখা হয়।

### Example

```c
#include <stdio.h>

int main()
{
    int age = 20;

    if (age >= 18)
    {
        printf("You are eligible.");
    }

    return 0;
}
```

**Output:**

```text
You are eligible.
```

**ব্যাখ্যা:**

1. প্রথমে `age` Variable-এর Value 20 রাখা হয়েছে।
2. এরপর `if` Statement দিয়ে Check করা হচ্ছে `age >= 18` কি না।
3. যেহেতু 20, 18-এর সমান বা বড়, তাই Condition True।
4. এজন্য `if`-এর ভিতরের `printf()` Execute হবে।

### Condition False হলে কী হবে?

```c
#include <stdio.h>

int main()
{
    int age = 15;

    if (age >= 18)
    {
        printf("You are eligible.");
    }

    return 0;
}
```

**Output:**

```text
```

এখানে `age >= 18` Condition False। তাই `if`-এর ভিতরের Code Execute হবে না।

**মনে রাখবে:** শুধু `if` ব্যবহার করলে Condition False হওয়ার ক্ষেত্রে কোনো বিকল্প Code Execute হয় না।

---

# 04. if-else Statement

`if-else` Statement ব্যবহার করে Condition True এবং False—দুই অবস্থার জন্য আলাদা Code লেখা যায়।

- Condition True হলে `if`-এর Code Execute হবে।
- Condition False হলে `else`-এর Code Execute হবে।

### Syntax

```c
if (condition)
{
    // Code if condition is true
}
else
{
    // Code if condition is false
}
```

### Example: Pass or Fail

```c
#include <stdio.h>

int main()
{
    int marks = 45;

    if (marks >= 40)
    {
        printf("Congratulations! You Passed.");
    }
    else
    {
        printf("Sorry! You Failed.");
    }

    return 0;
}
```

**Output:**

```text
Congratulations! You Passed.
```

**ব্যাখ্যা:**

- `marks` এর Value 45।
- Condition হলো `marks >= 40`।
- 45, 40-এর চেয়ে বড় হওয়ায় Condition True।
- তাই `if`-এর Code Execute হবে।
- `else`-এর Code Execute হবে না।

### Condition False হলে

যদি `marks` এর Value 30 হতো, তাহলে:

**Output:**

```text
Sorry! You Failed.
```

কারণ 30, 40-এর চেয়ে ছোট। তাই Condition False এবং `else`-এর Code Execute হবে।

---

# 05. else if Statement

কখনো কখনো আমাদের Program-এ দুইটির বেশি Condition যাচাই করার প্রয়োজন হয়।

যেমন:

- Marks 80 বা তার বেশি হলে Grade A।
- Marks 60 বা তার বেশি হলে Grade B।
- Marks 40 বা তার বেশি হলে Grade C।
- অন্যথায় Fail।

এ ধরনের একাধিক Condition যাচাই করার জন্য `else if` ব্যবহার করা হয়।

### Syntax

```c
if (condition1)
{
    // Code if condition1 is true
}
else if (condition2)
{
    // Code if condition2 is true
}
else if (condition3)
{
    // Code if condition3 is true
}
else
{
    // Code if all conditions are false
}
```

### কীভাবে কাজ করে?

1. প্রথমে `if`-এর Condition Check হবে।
2. Condition False হলে পরবর্তী `else if` Check হবে।
3. কোনো একটি Condition True হলে তার Code Execute হবে।
4. এরপর বাকি Condition আর Check করা হবে না।
5. সব Condition False হলে `else`-এর Code Execute হবে।

### Example: Grade Calculation

```c
#include <stdio.h>

int main()
{
    int marks = 75;

    if (marks >= 80)
    {
        printf("Grade A");
    }
    else if (marks >= 60)
    {
        printf("Grade B");
    }
    else if (marks >= 40)
    {
        printf("Grade C");
    }
    else
    {
        printf("Fail");
    }

    return 0;
}
```

**Output:**

```text
Grade B
```

**Step-by-Step Explanation:**

এখানে `marks = 75`।

| Condition | Result |
|---|---|
| `marks >= 80` | False |
| `marks >= 60` | True |

প্রথম Condition False হওয়ায় পরবর্তী Condition Check করা হয়েছে।

দ্বিতীয় Condition True হওয়ায় `Grade B` Print হয়েছে। এরপর আর কোনো Condition Check করা হয়নি।

**গুরুত্বপূর্ণ:** `else if` ব্যবহার করার সময় Condition-গুলো সঠিক Order-এ লিখতে হবে। অন্যথায় ভুল Result আসতে পারে।

---

# 06. Practical Problem: Even or Odd Number

এবার আমরা একটি বাস্তব Problem Solve করব।

**Problem:** User-এর কাছ থেকে একটি Integer Input নিতে হবে। এরপর নির্ণয় করতে হবে সংখ্যাটি Even নাকি Odd।

### Even এবং Odd কী?

যে সংখ্যাকে 2 দিয়ে সম্পূর্ণ ভাগ করা যায়, তাকে Even Number বলে।

যেমন:

`2, 4, 6, 8, 10, 12`

আর যে সংখ্যাকে 2 দিয়ে ভাগ করলে ভাগশেষ 1 থাকে, তাকে Odd Number বলে।

যেমন:

`1, 3, 5, 7, 9, 11`

### Modulus Operator (%)

কোনো সংখ্যাকে অন্য একটি সংখ্যা দিয়ে ভাগ করার পর ভাগশেষ বের করতে `%` Operator ব্যবহার করা হয়।

উদাহরণ:

```c
10 % 2 = 0
7 % 2 = 1
```

তাই:

- কোনো সংখ্যাকে 2 দিয়ে ভাগ করলে ভাগশেষ 0 হলে সেটি Even।
- ভাগশেষ 0 না হলে সেটি Odd।

### Algorithm

1. User-এর কাছ থেকে একটি Integer Input নিতে হবে।
2. `number % 2 == 0` Condition Check করতে হবে।
3. Condition True হলে Even Print করতে হবে।
4. Condition False হলে Odd Print করতে হবে।

### C Program

```c
#include <stdio.h>

int main()
{
    int number;

    printf("Enter a number: ");
    scanf("%d", &number);

    if (number % 2 == 0)
    {
        printf("Even Number");
    }
    else
    {
        printf("Odd Number");
    }

    return 0;
}
```

**Input 1:**

```text
Enter a number: 10
```

**Output:**

```text
Even Number
```

**Input 2:**

```text
Enter a number: 7
```

**Output:**

```text
Odd Number
```

### Program-এর ব্যাখ্যা

```c
int number;
```

এখানে User-এর Input রাখার জন্য একটি Integer Variable Declare করা হয়েছে।

```c
scanf("%d", &number);
```

এখানে User-এর কাছ থেকে একটি Integer Input নেওয়া হচ্ছে।

```c
if (number % 2 == 0)
```

এখানে Modulus Operator ব্যবহার করে Check করা হচ্ছে সংখ্যাটিকে 2 দিয়ে ভাগ করলে ভাগশেষ 0 হয় কি না।

```c
printf("Even Number");
```

Condition True হলে Even Number Print হবে।

```c
else
{
    printf("Odd Number");
}
```

Condition False হলে Odd Number Print হবে।

---

# 07. Difference Between if, if-else & else if

| Statement | কাজ |
|---|---|
| `if` | একটি Condition যাচাই করে |
| `if-else` | True এবং False—দুই অবস্থার জন্য Code Execute করে |
| `if-else if-else` | একাধিক Condition যাচাই করে |

### কখন কোনটি ব্যবহার করবে?

- শুধুমাত্র একটি Condition True হলে কোনো কাজ করতে চাইলে `if` ব্যবহার করবে।
- Condition True বা False—দুই অবস্থার জন্য আলাদা কাজ করতে চাইলে `if-else` ব্যবহার করবে।
- একাধিক Condition থেকে একটি নির্বাচন করতে চাইলে `if-else if-else` ব্যবহার করবে।

---

# 08. Quick Revision

| Topic | মনে রাখার বিষয় |
|---|---|
| Decision Making | Condition অনুযায়ী সিদ্ধান্ত নেওয়া |
| Condition | True অথবা False Result দেয় |
| True | 1 |
| False | 0 |
| `if` | Condition True হলে Code Execute করে |
| `else` | `if` Condition False হলে Execute হয় |
| `else if` | অতিরিক্ত Condition Check করে |
| `%` | ভাগশেষ বের করে |
| Even Number | 2 দিয়ে ভাগ করলে ভাগশেষ 0 |
| Odd Number | 2 দিয়ে ভাগ করলে ভাগশেষ 0 নয় |

---

# 09. Practice Questions

### Part A: Basic Questions

1. Decision Making কী?
2. Condition কী?
3. C Programming-এ True এবং False-এর Value কত?
4. `if` Statement কীভাবে কাজ করে?
5. `if` এবং `if-else` এর মধ্যে পার্থক্য কী?
6. `else if` কখন ব্যবহার করা হয়?
7. Even এবং Odd Number কী?
8. Even বা Odd নির্ণয়ের ক্ষেত্রে `%` Operator কেন ব্যবহার করা হয়?

### Part B: Output Prediction

**Question 1**

```c
int a = 10;

if (a > 5)
{
    printf("Hello");
}
```

Output কী হবে?

**Question 2**

```c
int a = 5;

if (a > 10)
{
    printf("A");
}
else
{
    printf("B");
}
```

Output কী হবে?

**Question 3**

```c
int marks = 75;

if (marks >= 80)
{
    printf("A");
}
else if (marks >= 60)
{
    printf("B");
}
else
{
    printf("C");
}
```

Output কী হবে?

### Part C: Programming Practice

1. User-এর কাছ থেকে একটি সংখ্যা Input নিয়ে সেটি Positive নাকি Negative নির্ণয় করো।
2. User-এর কাছ থেকে একটি সংখ্যা Input নিয়ে সেটি Zero নাকি Non-zero নির্ণয় করো।
3. User-এর কাছ থেকে Age Input নিয়ে সে ভোট দেওয়ার যোগ্য কি না Check করো। (Voting Age 18 বছর ধরে নাও।)
4. User-এর কাছ থেকে Marks Input নিয়ে Pass অথবা Fail নির্ণয় করো। (Pass Mark 40 ধরে নাও।)
5. User-এর কাছ থেকে একটি সংখ্যা Input নিয়ে Even অথবা Odd নির্ণয় করো।
6. User-এর কাছ থেকে Marks Input নিয়ে Grade নির্ণয় করো:
   - 80 বা তার বেশি: Grade A
   - 60–79: Grade B
   - 40–59: Grade C
   - 40-এর কম: Fail

---

## Next Class Preparation

পরবর্তী ক্লাসে আমরা Decision Making আরও বিস্তারিতভাবে শিখব।

যেসব বিষয় নিয়ে আলোচনা করা হবে:

- Nested if-else
- Nested Conditional Statements
- আরও জটিল Condition তৈরি করা
- Practical Problem Solving

পরবর্তী ক্লাসের আগে আজকের `if`, `if-else` এবং `else if`-এর Example-গুলো নিজে Practice করবে।

