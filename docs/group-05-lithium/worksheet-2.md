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

**Class Name:** Student

**Purpose:**  
Represents a student user who files an admission slip online for an absence, tardiness, or cut class and tracks its progress.

#### Attributes

| Attribute | Description |
|---|---|
|studentID |Unique identifier assigned to the student. |
|fullName | Full name of the student filing the admission slip.|
|gradeLevel |Current grade level of the student. |
|section | Class section the student belongs to.|

#### Methods

| Method Name | What does it do? |
|---|---|
|fileAdmissionSlip() |Submits a new digital admission slip with incident details and reason. |
| uploadSupportingDoc()| Attaches supporting files or documents needed for the slip.|
|viewSlipStatus() | Displays the current approval and acknowledgment status of submitted slips.|

---

### Class No. 2

**Class Name:** AdmissionSlip

**Purpose:**  
Represents the digital admission slip record moving through the online acknowledgment and approval workflow.

#### Attributes

| Attribute | Description |
|---|---|
|slipID |Unique tracking number for the submitted admission slip. |
|dateFiled | Date the student submitted the admission slip.|
|violationType | Type of incident being excused (absence, tardiness, or cut class).|
| reason|Explanation provided by the student for the absence or tardiness. |
|status|Current stage of the slip (Pending, Acknowledged, Excused, or Unexcused).|

#### Methods

| Method Name | What does it do? |
|---|---|
|notifyParticipants() | Sends immediate notifications to the next person required in the workflow.|
|addESignature() | Attaches a reviewer's electronic signature to confirm acknowledgment. |
|updateStatus() | Changes the slip's status as it moves from teachers to registrar to adviser. |
|archiveRecord() |Saves the completed admission slip in the registration system for retrieval. |

---

### Class No. 3

**Class Name:** SubjectTeacher

**Purpose:**  
Represents a teacher whose class period was affected by the student's absence, tardiness, or cut class.

#### Attributes

| Attribute | Description |
|---|---|
|teacherID |Unique identifier assigned to the subject teacher. |
|fullName | Full name of the subject teacher.|
|subject | Subject taught during the missed or tardy class period.|
| eSignature|Stored electronic signature used to acknowledge admission slips.|

#### Methods

| Method Name | What does it do? |
|---|---|
|acknowledgeSlip() | Confirms the teacher has seen the slip by attaching their e-signature.|
|addComment() | Leaves a note or requirement request on the student's admission slip. |


---
### Class No. 4

**Class Name:** Registrar

**Purpose:**  
Represents the registrar staff member who evaluates acknowledged slips and determines if the student is excused or unexcused.

#### Attributes

| Attribute | Description |
|---|---|
|registrarID |Unique identifier assigned to the registrar staff member. |
|fullName | Full name of the registrar handling the slip.|
|email | Official email address used for system access and notifications.|

#### Methods

| Method Name | What does it do? |
|---|---|
|reviewSlip() | Opens an acknowledged admission slip along with teacher notes and documents.|
|markExcused() | Approves the slip as excused and triggers recording and adviser forwarding. |
|markUnexcused()|Marks the slip as unexcused and triggers recording and adviser forwarding.|


---
### Class No. 5

**Class Name:** HomeroomAdviser

**Purpose:**  
Represents the adviser assigned to the student's section who receives the finalized slip and updates the student record.

#### Attributes

| Attribute | Description |
|---|---|
|adviserID |Unique identifier assigned to the homeroom adviser. |
|fullName | Full name of the homeroom adviser.|
|assignedSection | Class section handled by the adviser.|

#### Methods

| Method Name | What does it do? |
|---|---|
|receiveFinalSlip() | Receives the processed admission slip containing the registrar's decision.|
|logToStudentRecord() | Writes down the registrar's final decision in the student's record. |


---
### Class No. 6

**Class Name:** Comment

**Purpose:**  
Represents a note or request for additional requirements posted on a specific admission slip.

#### Attributes

| Attribute | Description |
|---|---|
|commentID |Unique identifier for each posted note.|
|authorName | Name of the teacher or staff member who wrote the comment.|
|message | Text of the note, feedback, or missing requirement request.|
|timestamp|Date and time when the comment was posted.|

#### Methods

| Method Name | What does it do? |
|---|---|
|postComment() | Saves the message to the admission slip and alerts the student.|



---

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
