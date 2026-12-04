# WORKSHEET 2
## Identify Objects, Classes, and Relationships

**Instructions:** Use the process and proposed system from Worksheet 1 to complete this worksheet.

---

## Part 1. Identify the Objects

Identify the important people, things, records, transactions, or concepts that your proposed system needs to represent.

**Guide Question:**

If you were going to create a program for this process, what things would the program need to represent?

| No. | Object | Description |
|:---:|---|---|
| 1 |student  |An individual who files for an admission slip. |
| 2 |admission_slip |An official document a student files to be excused from their school violations. |
| 3 |registrar_office |The individual who will determine if the student is excused or not. |
| 4 |subject_teacher |The individual whose class the student missed, tardied, or absent in. |
| 5 |homeroom_adviser |The individual who will receive the student’s processed admission slip. |
| 6| comment | Feedback given by the officials (adviser, teacher, registrar)

### Object Evaluation

For each identified object, ask:

- Does it play an important role in the process?
- Does it contain information?
- Does it perform an action?
- Does it interact with another object?
- Does the proposed system need to keep track of it?

**Reminder:** Remove objects that are not necessary for your proposed system.

---

## Part 2. Analyze Object Interactions

Determine how your identified objects interact with one another.

**Example:** `Student → submits → Request`

| No. | Object 1 | Interacts | Object 2 |
|:---:|---|---|---|
| 1 |student |requests |admission_slip|
| 2 |registrar_office|gives  |admission_slip |
| 3 | student | fills out | admission_slip |
| 4 |subject_teacher|aknowledges|admission_slip
| 5 |registrar_office|reviews/approves |admission_slip |
| 6 | registar_office|updates/notifies | homeroom_adviser|
| 7 |homeroom_adviser |receives |admission_slip |

---

## Part 3. Identify Possible Classes

Determine which objects can become classes in your proposed system.

Not every object needs to become a class. Choose only the objects that are important to your proposed system.

| No. | Class | What does it represent? |
|:---:|---|---|
| 1 | Registrar| The office that will give and receive/approve the admission slip that has to be filed.|
| 2 | SubjectTeacher||The individual whose class the student missed, tardied, or absent in.  |
| 3 |Student | The person who requests or presents an admission slip when returning to class.|
| 4 | AdmissionSlip|An official document a student files to be excused from their school violations.  |
| 5 | Comment| |Feedback from registrar, teacher, or adviser.|
|6| HomeroomAdviser|The teacher assigned to oversee a specific class section and verify their students' attendance or slips.

---

## Part 4. Class Analysis

Analyze the attributes and methods of each identified class.

### Class No. 1

**Class Name:** __________________________________

**Purpose:**  
__________________________________________________

#### Attributes

| Attribute | Description |
|---|---|
| | |
| | |
| | |
| | |

#### Methods

| Method Name | What does it do? |
|---|---|
| | |
| | |
| | |
| | |

---

### Class No. 2

**Class Name:** __________________________________

**Purpose:**  
__________________________________________________

#### Attributes

| Attribute | Description |
|---|---|
| | |
| | |
| | |
| | |

#### Methods

| Method Name | What does it do? |
|---|---|
| | |
| | |
| | |
| | |

---

**Additional Classes:** Add another copy of the Class Analysis section for each additional class you identify.

**Reminder:** Keep your project simple. Avoid creating unnecessary classes.

---

## Part 5. Identify Class Relationships

Determine how your identified classes are related to one another.

| No. | Class 1 | Relationship | Class 2 | Why are they related? |
|:---:|---|---|---|---|
| 1 | HomeroomAdviser|Aggregation |Student | The homeroom adviser supervises the students but they still exist independently.|
| 2 |HomeroomAdviser |Association |AdmissionSlip | The homeroom adviser receives the admission slip and records its data.|
| 3 | Student| Association|AdmissionSlip | A student files and fills out admission slip when absent/tardy/cutting class.|
| 4 | SubjectTeacher|Association | AdmissionSlip| Subject teachers aknowledge and add comments to admission slip.|
| 5 |Registrar | Association| AdmissionSlip|Registrar reviews and evaluates admission slip. |
| 6 | AdmissionSlip|Composition |Comment |Comments are part of an admission slip and only exist because there is one. |

### Relationship Types

| Relationship | Description |
|---|---|
| **Association** | Two classes interact with one another. |
| **Aggregation** | One class groups or contains objects that can exist independently. |
| **Composition** | One class strongly owns another object. |
| **Inheritance** | One class is a specialized version of another class. |

**Reminder:** Use only the relationship types that make sense for your proposed system. Not all relationship types are required.
