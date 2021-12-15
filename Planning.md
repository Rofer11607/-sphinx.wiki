# Functionalities

This application allows us to automate the creation of the payroll spreadsheet.

## Manage Job Codes

###   Get info (GET request to quick-books)

Input
- None

Output
- List of job-code objects
  >  - id (job-code)
  >  - active
  >  - billable
  >  - billable_rate
  >  - name
  >  - created
  >  - last_modified

---

###   Edit time codes ( change pay )
Input
- id (job-code) ___Required___
- field(s) to change

Output
- status
- updated job-code object

---

### Add job-code
Input
- name ___Required___
- billable_rate
- billable

 Output
- status
- created job-code object

<br>
<br>

## Time-sheets

###   Create time-sheet for employees
Input
- time information
- id (job-code)
- id (user)
- type of time-sheet (regular or manual)

Output
- status (ok ok-with-errors failed)
- per team-member
    - total time added
    - status
    - total paid
    - has overtime
    - go-to link

