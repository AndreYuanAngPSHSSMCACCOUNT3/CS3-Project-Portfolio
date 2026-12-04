# WORKSHEET 3

## UML Class Diagram, Design Explanation, and Approval

### 1. UML Class Diagram (Upload as Separate Image File)

Create your UML Class Diagram using an appropriate diagramming tool.

Your diagram should include:

- Class names
- Attributes
- Methods
- Relationships
- Appropriate UML notation
- Multiplicity/cardinality, where appropriate

---

### 2. Explain Your Class Diagram

#### A. Explain Your Classes

| Relationship | Explanation |
|---|---|---|
|Student — AdmissionSlip (Association)  | Connects a student to the admission slips they submit online so each slip is tied to the filer and their status can be tracked. |
| SubjectTeacher — AdmissionSlip (Association) | Links affected subject teachers to the admission slip so they can review the missed period, leave notes, and add an e-signature remotely. |
| Registrar — AdmissionSlip (Association) |  Connects the registrar to acknowledged slips so they can mark the student as excused or unexcused and record the outcome in the registration system.|
|HomeroomAdviser — AdmissionSlip (Association)|Routes finalized admission slips to the student's adviser so the registrar's decision is logged in the student record to finish the process.|
|AdmissionSlip — Comment (Composition)|Models notes and document requests as part of a specific admission slip—if the slip is removed, its comments do not stand on their own.| 
|HomeroomAdviser — Student (Aggregation)|Groups the students in an adviser's section for record-keeping while allowing student records to exist independently of a specific adviser.|

#### B. Explain Your Relationships

| Relationship | Explanation |
|---|---|
|Student — AdmissionSlip (Association)  | Connects a student to the admission slips they submit online so each slip is tied to the filer and their status can be tracked. |
| SubjectTeacher — AdmissionSlip (Association) | Links affected subject teachers to the admission slip so they can review the missed period, leave notes, and add an e-signature remotely. |
| Registrar — AdmissionSlip (Association) |  Connects the registrar to acknowledged slips so they can mark the student as excused or unexcused and record the outcome in the registration system.|
|HomeroomAdviser — AdmissionSlip (Association)|Routes finalized admission slips to the student's adviser so the registrar's decision is logged in the student record to finish the process.|
|AdmissionSlip — Comment (Composition)|Models notes and document requests as part of a specific admission slip—if the slip is removed, its comments do not stand on their own.| 
|HomeroomAdviser — Student (Aggregation)|Groups the students in an adviser's section for record-keeping while allowing student records to exist independently of a specific adviser.|

#### C. Overall Design Explanation

In Project L.A.S.T., a Student begins the workflow by submitting an online AdmissionSlip, which notifies the affected SubjectTeacher objects to review the details, post any Comment notes, and add their e-signatures. Once all required teachers acknowledge the slip, the system forwards it to the Registrar, who decides whether the student is excused or unexcused and records the outcome before routing the finalized AdmissionSlip to the HomeroomAdviser overseeing that Student's section to log the decision in the student's record.
