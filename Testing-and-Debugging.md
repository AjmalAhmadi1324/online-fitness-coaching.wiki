Testing and Debugging

1. Testing Objectives

The purpose of testing is to ensure that the Online Fitness Coaching Management System operates correctly, reliably and consistently.

Testing focuses on client management, searching and sorting algorithms, coaching plans, progress tracking and input validation.

2. Test Plan

| Test ID | Feature | Expected Result | Status |
| --- | --- | --- | --- |
| T01 | Add client | Client is successfully added. | Pending |
| T02 | Delete client | Client is successfully removed. | Pending |
| T03 | Search client | Matching client records are displayed. | Pending |
| T04 | Sort clients | Clients appear in alphabetical order. | Pending |
| T05 | Assign coaching plan | Coaching plan is assigned correctly. | Pending |
| T06 | Record progress | Progress information is recorded. | Pending |
| T07 | Empty data structure | Application handles empty records without crashing. | Pending |
| T08 | Invalid input | Invalid values are handled appropriately. | Pending |
| T09 | Large dataset | Application processes large numbers of records correctly. | Pending |
| T10 | Zero and null values | Invalid or missing values are handled appropriately. | Pending |
| T11 | Large numerical values | Large values are handled appropriately. | Pending |

3. Debugging

During the development and GitHub setup process, several technical issues were encountered.

| Issue | Cause | Solution |
| --- | --- | --- |
| Repository ownership error | Project stored on a university network drive. | Used a temporary Git configuration override. |
| Branch configuration error | Local branch name did not match the GitHub branch. | Renamed the local branch to main. |
| GitHub upload failure | Incorrect branch configuration. | Corrected the branch and successfully uploaded the source code. |
| Testing module import error | Python could not locate the testing file. | Testing file location requires correction and verification. |

4. GitHub Testing Management

A GitHub issue titled Application Testing and Debugging was created to organise and monitor testing activities.

The issue contains a checklist covering functional testing, boundary testing, invalid inputs, large datasets and debugging.

5. Reliability and Code Quality

The application was organised into separate Python modules to improve readability, maintainability and debugging.

Testing is intended to identify errors and ensure that the selected data structures and algorithms operate correctly.

6. Testing Status

The testing plan has been established. Individual test results will be updated following verification.

Any identified application errors and subsequent corrections will be documented through GitHub Issues and development commits.
## 7. Initial Automated Testing Results

Automated testing was successfully executed on 1 December 2026 using Python's unittest framework.

| Measurement | Result |
| --- | --- |
| Total tests | 17 |
| Passed | 15 |
| Failed | 2 |
| Pass rate | 88.2% |
| Execution time | 0.104 seconds |

The initial testing identified two failures requiring further investigation and debugging.

One confirmed error involved missing validation for null client names.

Further corrections and retesting will be performed to improve application reliability.
## 8. Debugging and Final Retesting

Two validation errors were identified during initial automated testing.

| Error | Correction | Retest Result |
| --- | --- | --- |
| Null client names | Added validation to reject missing client names. | Pass |
| Non-finite weight values | Used math.isfinite() to reject invalid numerical weights. | Pass |

## 9. Final Testing Results

| Measurement | Before Debugging | After Debugging |
| --- | --- | --- |
| Total tests | 17 | 17 |
| Passed | 15 | 17 |
| Failed | 2 | 0 |
| Pass rate | 88.2% | 100% |
| Execution time | 0.104 seconds | 0.080 seconds |

Following the corrections, all 17 automated tests were successfully executed and passed on 1 December 2026.

The results demonstrate that the identified validation errors were successfully resolved.

The automated tests verified the underlying Python functionality. Manual graphical user interface testing is separate.