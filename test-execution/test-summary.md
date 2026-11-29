# Test Execution Summary

**Application:** Practice Test Automation  
**Test type:** Manual functional testing  
**Environment:** Desktop web browser  
**Execution status:** Completed

## Summary

| Area | Test Cases | Passed | Failed | Blocked |
|---|---:|---:|---:|---:|
| Login | 3 | 3 | 0 | 0 |
| Dynamic elements | 5 | 5 | 0 | 0 |
| **Total** | **8** | **8** | **0** | **0** |

## Overall documented results

The initial execution summary above covers 8 manual test cases. Six additional login-related cases were documented separately: five negative login scenarios (TC-LOGIN-004 to TC-LOGIN-008) and one logout scenario (TC-LOGIN-009).

| Test group | Executed | Passed | Failed | Blocked |
|---|---:|---:|---:|---:|
| Initial login tests | 3 | 3 | 0 | 0 |
| Dynamic-element tests | 5 | 5 | 0 | 0 |
| Additional negative login tests | 5 | 5 | 0 | 0 |
| Logout test | 1 | 1 | 0 | 0 |
| **Total** | **14** | **14** | **0** | **0** |

The additional negative login scenarios are documented in [login-edge-cases.md](../test-cases/login-edge-cases.md). The logout scenario is documented as TC-LOGIN-009 in [login-test-cases.md](../test-cases/login-test-cases.md).

These are previously recorded manual execution results, not results from a new test run.

## Login

- TC-LOGIN-001 — Successful login with valid credentials: Pass
- TC-LOGIN-002 — Login with invalid username: Pass
- TC-LOGIN-003 — Login with invalid password: Pass

## Dynamic elements

- TC-EXC-001 — Add a second input row: Pass
- TC-EXC-002 — Enter and save a value in Row 2: Pass
- TC-EXC-003 — Edit and save the value in Row 1: Pass
- TC-EXC-004 — Instructions disappear after adding Row 2: Pass
- TC-EXC-005 — Row 2 loading delay: Pass

## Defects

No reproducible defects were found in this test cycle.

The login scenarios are also covered in my Selenium practice project. Some dynamic-element scenarios are automated there as well, while two automated examples still need cleanup. Those automation issues are separate from the behavior of the application under test.
