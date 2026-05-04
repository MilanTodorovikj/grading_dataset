# Repository Overview

This repository contains student solutions and instructor solution keys for a database diagram grading project. Solutions are organized into 5 groups, and a grading comparison spreadsheet is included at the root level.

---

## Repository Structure

```
/
├── README.md
├── grading_results.xlsx          # Grading comparison: instructor vs. automated tool
├── g1/                           # Group 1
│   ├── solution-key.png
│   ├── solution-key.xml
│   ├── s1.png  –  s10.png
│   └── s1.xml  –  s10.xml
├── g2/                           # Group 2
│   ├── solution-key.png
│   ├── solution-key.xml
│   ├── s1.png  –  s10.png
│   └── s1.xml  –  s10.xml
├── g3/                           # Group 3
│   ├── solution-key.png
│   ├── solution-key.xml
│   ├── s1.png  –  s10.png
│   └── s1.xml  –  s10.xml
├── g4/                           # Group 4
│   ├── solution-key.png
│   ├── solution-key.xml
│   ├── s1.png  –  s10.png
│   └── s1.xml  –  s10.xml
└── g5/                           # Group 5
    ├── solution-key.png
    ├── solution-key.xml
    ├── s1.png  –  s10.png
    └── s1.xml  –  s10.xml
```

### File Naming Convention

| Pattern | Description |
|---|---|
| `solution-key.png` / `solution-key.xml` | Instructor's reference solution (image + XML) |
| `s1.png` – `s10.png` | Student solution images (s1 through s10) |
| `s1.xml` – `s10.xml` | Student solution XML files (s1 through s10) |

Each folder contains exactly **11 images** and **11 XML files**: 10 student submissions and 1 instructor solution key.

---

## Grading Spreadsheet (`grading_results.xlsx`)

The Excel file at the root of the repository records how each student solution was scored by both the instructor (manually) and the automated grading tool. It also shows the absolute difference between the two scores.

| Column | Description |
|---|---|
| `group` | Group number (1–5) |
| `solution_number` | Student solution number within the group (1–10) |
| `points_instructor` | Score assigned by the instructor |
| `points_grader` | Score assigned by the automated grading tool |
| `absolute_difference` | Absolute difference between the two scores |

Full grading data:

| Group | Solution | Instructor | Grader | Abs. Diff |
|---|---|---|---|---|
| 1 | 1 | 87.5 | 71.0 | 16.5 |
| 1 | 2 | 77.5 | 75.0 | 2.5 |
| 1 | 3 | 87.5 | 61.0 | 26.5 |
| 1 | 4 | 77.5 | 71.0 | 6.5 |
| 1 | 5 | 85.0 | 62.0 | 23.0 |
| 1 | 6 | 100.0 | 87.0 | 13.0 |
| 1 | 7 | 80.0 | 69.0 | 11.0 |
| 1 | 8 | 100.0 | 89.0 | 11.0 |
| 1 | 9 | 95.0 | 83.0 | 12.0 |
| 1 | 10 | 92.5 | 78.0 | 14.5 |
| 2 | 1 | 95.0 | 82.6 | 12.4 |
| 2 | 2 | 87.5 | 79.3 | 8.2 |
| 2 | 3 | 80.0 | 83.0 | 3.0 |
| 2 | 4 | 85.0 | 86.9 | 1.9 |
| 2 | 5 | 82.5 | 65.2 | 17.3 |
| 2 | 6 | 85.0 | 78.3 | 6.7 |
| 2 | 7 | 82.5 | 64.1 | 18.4 |
| 2 | 8 | 87.5 | 82.6 | 4.9 |
| 2 | 9 | 65.0 | 45.7 | 19.3 |
| 2 | 10 | 97.5 | 79.3 | 18.2 |
| 3 | 1 | 77.8 | 71.4 | 6.4 |
| 3 | 2 | 96.3 | 88.6 | 7.7 |
| 3 | 3 | 96.3 | 85.7 | 10.6 |
| 3 | 4 | 74.0 | 62.9 | 11.1 |
| 3 | 5 | 88.9 | 77.1 | 11.8 |
| 3 | 6 | 85.2 | 77.1 | 8.1 |
| 3 | 7 | 85.2 | 77.1 | 8.1 |
| 3 | 8 | 77.8 | 74.3 | 3.5 |
| 3 | 9 | 96.3 | 88.6 | 7.7 |
| 3 | 10 | 81.5 | 57.1 | 24.4 |
| 4 | 1 | 100.0 | 92.9 | 7.1 |
| 4 | 2 | 95.0 | 80.4 | 14.6 |
| 4 | 3 | 95.0 | 83.0 | 12.0 |
| 4 | 4 | 95.0 | 92.9 | 2.1 |
| 4 | 5 | 92.5 | 83.9 | 8.6 |
| 4 | 6 | 87.5 | 78.6 | 8.9 |
| 4 | 7 | 82.5 | 68.8 | 13.7 |
| 4 | 8 | 82.5 | 89.3 | 6.8 |
| 4 | 9 | 80.0 | 72.3 | 7.7 |
| 4 | 10 | 95.0 | 90.2 | 4.8 |
| 5 | 1 | 95.0 | 73.2 | 21.8 |
| 5 | 2 | 95.0 | 89.3 | 5.7 |
| 5 | 3 | 95.0 | 67.9 | 27.1 |
| 5 | 4 | 90.0 | 77.7 | 12.3 |
| 5 | 5 | 90.0 | 73.2 | 16.8 |
| 5 | 6 | 87.5 | 80.4 | 7.1 |
| 5 | 7 | 87.5 | 69.6 | 17.9 |
| 5 | 8 | 82.5 | 65.2 | 17.3 |
| 5 | 9 | 77.5 | 58.9 | 18.6 |
| 5 | 10 | 77.5 | 69.6 | 7.9 |

---

## Test Point Breakdown

Each solution is evaluated across four test categories:

| Test Type | Description |
|---|---|
| **Table Inserts** | Correct table and attribute definitions |
| **Primary Key** | Correct primary key constraints |
| **Foreign Key** | Correct foreign key constraints |
| **Total Participation** | Correct total participation constraints |

---

---

# Group 1 (`g1/`)

## Instructor Solution Key

![Instructor Solution – Group 1](g1/solution-key.png)

### Points per Test (Instructor Solution Key)

| Table Inserts | Primary Key | Foreign Key | Total Participation |
|---|---|---|---|
| 6 | 1 | 1 | 6 |

---

## Student Solutions – Group 1

### Solution s1

![Student Solution s1 – Group 1](g1/s1.png)

| | Instructor Score | Grader Score | Absolute Difference |
|---|---|---|---|
| **s1** | 87.5 | 71.0 | 16.5 |

---

### Solution s2

![Student Solution s2 – Group 1](g1/s2.png)

| | Instructor Score | Grader Score | Absolute Difference |
|---|---|---|---|
| **s2** | 77.5 | 75.0 | 2.5 |

---

### Solution s3

![Student Solution s3 – Group 1](g1/s3.png)

| | Instructor Score | Grader Score | Absolute Difference |
|---|---|---|---|
| **s3** | 87.5 | 61.0 | 26.5 |

---

### Solution s4

![Student Solution s4 – Group 1](g1/s4.png)

| | Instructor Score | Grader Score | Absolute Difference |
|---|---|---|---|
| **s4** | 77.5 | 71.0 | 6.5 |

---

### Solution s5

![Student Solution s5 – Group 1](g1/s5.png)

| | Instructor Score | Grader Score | Absolute Difference |
|---|---|---|---|
| **s5** | 85.0 | 62.0 | 23.0 |

---

### Solution s6

![Student Solution s6 – Group 1](g1/s6.png)

| | Instructor Score | Grader Score | Absolute Difference |
|---|---|---|---|
| **s6** | 100.0 | 87.0 | 13.0 |

---

### Solution s7

![Student Solution s7 – Group 1](g1/s7.png)

| | Instructor Score | Grader Score | Absolute Difference |
|---|---|---|---|
| **s7** | 80.0 | 69.0 | 11.0 |

---

### Solution s8

![Student Solution s8 – Group 1](g1/s8.png)

| | Instructor Score | Grader Score | Absolute Difference |
|---|---|---|---|
| **s8** | 100.0 | 89.0 | 11.0 |

---

### Solution s9

![Student Solution s9 – Group 1](g1/s9.png)

| | Instructor Score | Grader Score | Absolute Difference |
|---|---|---|---|
| **s9** | 95.0 | 83.0 | 12.0 |

---

### Solution s10

![Student Solution s10 – Group 1](g1/s10.png)

| | Instructor Score | Grader Score | Absolute Difference |
|---|---|---|---|
| **s10** | 92.5 | 78.0 | 14.5 |

---

---

# Group 2 (`g2/`)

## Instructor Solution Key

![Instructor Solution – Group 2](g2/solution-key.png)

### Points per Test (Instructor Solution Key)

| Table Inserts | Primary Key | Foreign Key | Total Participation |
|---|---|---|---|
| 5 | 1 | 2 | 4 |

---

## Student Solutions – Group 2

### Solution s1

![Student Solution s1 – Group 2](g2/s1.png)

| | Instructor Score | Grader Score | Absolute Difference |
|---|---|---|---|
| **s1** | 95.0 | 82.6 | 12.4 |

---

### Solution s2

![Student Solution s2 – Group 2](g2/s2.png)

| | Instructor Score | Grader Score | Absolute Difference |
|---|---|---|---|
| **s2** | 87.5 | 79.3 | 8.2 |

---

### Solution s3

![Student Solution s3 – Group 2](g2/s3.png)

| | Instructor Score | Grader Score | Absolute Difference |
|---|---|---|---|
| **s3** | 80.0 | 83.0 | 3.0 |

---

### Solution s4

![Student Solution s4 – Group 2](g2/s4.png)

| | Instructor Score | Grader Score | Absolute Difference |
|---|---|---|---|
| **s4** | 85.0 | 86.9 | 1.9 |

---

### Solution s5

![Student Solution s5 – Group 2](g2/s5.png)

| | Instructor Score | Grader Score | Absolute Difference |
|---|---|---|---|
| **s5** | 82.5 | 65.2 | 17.3 |

---

### Solution s6

![Student Solution s6 – Group 2](g2/s6.png)

| | Instructor Score | Grader Score | Absolute Difference |
|---|---|---|---|
| **s6** | 85.0 | 78.3 | 6.7 |

---

### Solution s7

![Student Solution s7 – Group 2](g2/s7.png)

| | Instructor Score | Grader Score | Absolute Difference |
|---|---|---|---|
| **s7** | 82.5 | 64.1 | 18.4 |

---

### Solution s8

![Student Solution s8 – Group 2](g2/s8.png)

| | Instructor Score | Grader Score | Absolute Difference |
|---|---|---|---|
| **s8** | 87.5 | 82.6 | 4.9 |

---

### Solution s9

![Student Solution s9 – Group 2](g2/s9.png)

| | Instructor Score | Grader Score | Absolute Difference |
|---|---|---|---|
| **s9** | 65.0 | 45.7 | 19.3 |

---

### Solution s10

![Student Solution s10 – Group 2](g2/s10.png)

| | Instructor Score | Grader Score | Absolute Difference |
|---|---|---|---|
| **s10** | 97.5 | 79.3 | 18.2 |

---

---

# Group 3 (`g3/`)

## Instructor Solution Key

![Instructor Solution – Group 3](g3/solution-key.png)

### Points per Test (Instructor Solution Key)

| Table Inserts | Primary Key | Foreign Key | Total Participation |
|---|---|---|---|
| 1 | 1 | 1 | 1 |

---

## Student Solutions – Group 3

### Solution s1

![Student Solution s1 – Group 3](g3/s1.png)

| | Instructor Score | Grader Score | Absolute Difference |
|---|---|---|---|
| **s1** | 77.8 | 71.4 | 6.4 |

---

### Solution s2

![Student Solution s2 – Group 3](g3/s2.png)

| | Instructor Score | Grader Score | Absolute Difference |
|---|---|---|---|
| **s2** | 96.3 | 88.6 | 7.7 |

---

### Solution s3

![Student Solution s3 – Group 3](g3/s3.png)

| | Instructor Score | Grader Score | Absolute Difference |
|---|---|---|---|
| **s3** | 96.3 | 85.7 | 10.6 |

---

### Solution s4

![Student Solution s4 – Group 3](g3/s4.png)

| | Instructor Score | Grader Score | Absolute Difference |
|---|---|---|---|
| **s4** | 74.0 | 62.9 | 11.1 |

---

### Solution s5

![Student Solution s5 – Group 3](g3/s5.png)

| | Instructor Score | Grader Score | Absolute Difference |
|---|---|---|---|
| **s5** | 88.9 | 77.1 | 11.8 |

---

### Solution s6

![Student Solution s6 – Group 3](g3/s6.png)

| | Instructor Score | Grader Score | Absolute Difference |
|---|---|---|---|
| **s6** | 85.2 | 77.1 | 8.1 |

---

### Solution s7

![Student Solution s7 – Group 3](g3/s7.png)

| | Instructor Score | Grader Score | Absolute Difference |
|---|---|---|---|
| **s7** | 85.2 | 77.1 | 8.1 |

---

### Solution s8

![Student Solution s8 – Group 3](g3/s8.png)

| | Instructor Score | Grader Score | Absolute Difference |
|---|---|---|---|
| **s8** | 77.8 | 74.3 | 3.5 |

---

### Solution s9

![Student Solution s9 – Group 3](g3/s9.png)

| | Instructor Score | Grader Score | Absolute Difference |
|---|---|---|---|
| **s9** | 96.3 | 88.6 | 7.7 |

---

### Solution s10

![Student Solution s10 – Group 3](g3/s10.png)

| | Instructor Score | Grader Score | Absolute Difference |
|---|---|---|---|
| **s10** | 81.5 | 57.1 | 24.4 |

---

---

# Group 4 (`g4/`)

## Instructor Solution Key

![Instructor Solution – Group 4](g4/solution-key.png)

### Points per Test (Instructor Solution Key)

| Table Inserts | Primary Key | Foreign Key | Total Participation |
|---|---|---|---|
| 6 | 1 | 1 | 4 |

---

## Student Solutions – Group 4

### Solution s1

![Student Solution s1 – Group 4](g4/s1.png)

| | Instructor Score | Grader Score | Absolute Difference |
|---|---|---|---|
| **s1** | 100.0 | 92.9 | 7.1 |

---

### Solution s2

![Student Solution s2 – Group 4](g4/s2.png)

| | Instructor Score | Grader Score | Absolute Difference |
|---|---|---|---|
| **s2** | 95.0 | 80.4 | 14.6 |

---

### Solution s3

![Student Solution s3 – Group 4](g4/s3.png)

| | Instructor Score | Grader Score | Absolute Difference |
|---|---|---|---|
| **s3** | 95.0 | 83.0 | 12.0 |

---

### Solution s4

![Student Solution s4 – Group 4](g4/s4.png)

| | Instructor Score | Grader Score | Absolute Difference |
|---|---|---|---|
| **s4** | 95.0 | 92.9 | 2.1 |

---

### Solution s5

![Student Solution s5 – Group 4](g4/s5.png)

| | Instructor Score | Grader Score | Absolute Difference |
|---|---|---|---|
| **s5** | 92.5 | 83.9 | 8.6 |

---

### Solution s6

![Student Solution s6 – Group 4](g4/s6.png)

| | Instructor Score | Grader Score | Absolute Difference |
|---|---|---|---|
| **s6** | 87.5 | 78.6 | 8.9 |

---

### Solution s7

![Student Solution s7 – Group 4](g4/s7.png)

| | Instructor Score | Grader Score | Absolute Difference |
|---|---|---|---|
| **s7** | 82.5 | 68.8 | 13.7 |

---

### Solution s8

![Student Solution s8 – Group 4](g4/s8.png)

| | Instructor Score | Grader Score | Absolute Difference |
|---|---|---|---|
| **s8** | 82.5 | 89.3 | 6.8 |

---

### Solution s9

![Student Solution s9 – Group 4](g4/s9.png)

| | Instructor Score | Grader Score | Absolute Difference |
|---|---|---|---|
| **s9** | 80.0 | 72.3 | 7.7 |

---

### Solution s10

![Student Solution s10 – Group 4](g4/s10.png)

| | Instructor Score | Grader Score | Absolute Difference |
|---|---|---|---|
| **s10** | 95.0 | 90.2 | 4.8 |

---

---

# Group 5 (`g5/`)

## Instructor Solution Key

![Instructor Solution – Group 5](g5/solution-key.png)

### Points per Test (Instructor Solution Key)

| Table Inserts | Primary Key | Foreign Key | Total Participation |
|---|---|---|---|
| 6 | 1 | 1 | 4 |

---

## Student Solutions – Group 5

### Solution s1

![Student Solution s1 – Group 5](g5/s1.png)

| | Instructor Score | Grader Score | Absolute Difference |
|---|---|---|---|
| **s1** | 95.0 | 73.2 | 21.8 |

---

### Solution s2

![Student Solution s2 – Group 5](g5/s2.png)

| | Instructor Score | Grader Score | Absolute Difference |
|---|---|---|---|
| **s2** | 95.0 | 89.3 | 5.7 |

---

### Solution s3

![Student Solution s3 – Group 5](g5/s3.png)

| | Instructor Score | Grader Score | Absolute Difference |
|---|---|---|---|
| **s3** | 95.0 | 67.9 | 27.1 |

---

### Solution s4

![Student Solution s4 – Group 5](g5/s4.png)

| | Instructor Score | Grader Score | Absolute Difference |
|---|---|---|---|
| **s4** | 90.0 | 77.7 | 12.3 |

---

### Solution s5

![Student Solution s5 – Group 5](g5/s5.png)

| | Instructor Score | Grader Score | Absolute Difference |
|---|---|---|---|
| **s5** | 90.0 | 73.2 | 16.8 |

---

### Solution s6

![Student Solution s6 – Group 5](g5/s6.png)

| | Instructor Score | Grader Score | Absolute Difference |
|---|---|---|---|
| **s6** | 87.5 | 80.4 | 7.1 |

---

### Solution s7

![Student Solution s7 – Group 5](g5/s7.png)

| | Instructor Score | Grader Score | Absolute Difference |
|---|---|---|---|
| **s7** | 87.5 | 69.6 | 17.9 |

---

### Solution s8

![Student Solution s8 – Group 5](g5/s8.png)

| | Instructor Score | Grader Score | Absolute Difference |
|---|---|---|---|
| **s8** | 82.5 | 65.2 | 17.3 |

---

### Solution s9

![Student Solution s9 – Group 5](g5/s9.png)

| | Instructor Score | Grader Score | Absolute Difference |
|---|---|---|---|
| **s9** | 77.5 | 58.9 | 18.6 |

---

### Solution s10

![Student Solution s10 – Group 5](g5/s10.png)

| | Instructor Score | Grader Score | Absolute Difference |
|---|---|---|---|
| **s10** | 77.5 | 69.6 | 7.9 |