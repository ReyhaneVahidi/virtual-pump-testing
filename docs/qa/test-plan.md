# Software Verification Test Plan

**Document ID:** TP-VP-001  
**Project:** Virtual Laboratory Pump  
**Version:** 1.0  
**Baseline commit:** 0fa3056  
**Test environment:** Windows, Python 3.11, FastAPI, Uvicorn

## 1. Objective

Verify the functional behavior, fault detection, recovery mechanisms, input validation, and diagnostic logging of the virtual laboratory pump through its REST API.

## 2. Scope

- Pump configuration and operation
- Input validation and boundary conditions
- Sensor and motor fault simulation
- RPM feedback fault detection
- Fault recovery and restart interlocks
- Diagnostic event logging
- Regression testing

## 3. Testing methods

- Manual system testing
- Functional testing
- Negative testing
- Boundary value analysis
- Exploratory testing
- Risk-based testing
- Automated regression testing

## 4. Test environment

Manual tests are executed against a locally running FastAPI server using Swagger UI. Automated regression tests are executed using pytest.

## 5. Entry criteria

- Application starts successfully.
- API endpoints are accessible.
- Software requirements are documented.
- Baseline automated tests pass.

## 6. Exit criteria

- All planned high-priority test cases have been executed.
- All detected defects have been documented.
- No unresolved high-severity defects remain for a positive release recommendation.
- Automated regression tests pass after software changes.
- Test results and remaining limitations are documented.

## 7. Baseline results

- Commit: 0fa3056
- Automated tests: 97 passed, 0 failed
- Execution time: 2.94 seconds

## 8. Limitations

This verification applies exclusively to a software-only simulator. It does not establish physical pump safety, clinical performance, or regulatory compliance.