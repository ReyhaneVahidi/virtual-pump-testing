# Manual Software Verification Results

**Document ID:** MTR-VP-001  
**Baseline commit:** `0fa3056`  
**Branch:** `qa/manual-verification`  
**Execution date:** 2026-12-02  
**Environment:** Windows, Python 3.11, FastAPI, Swagger UI

## MTC-001 — Normal pump operation

**Requirements:** REQ-001, REQ-002, REQ-003, REQ-008  
**Test type:** Functional / System / Idempotency  
**Priority:** High

| Step | Expected result | Actual result | Status |
|---|---|---|---|
| 1 | Configure 150 RPM | Speed set to 150 RPM | PASS |
| 2 | Start pump | Running state enabled | PASS |
| 3 | Report correct status | Commanded and measured RPM both 150 | PASS |
| 4 | Stop pump | Running state disabled | PASS |
| 5 | Report stopped status | Measured RPM = 0, setpoint retained at 150 | PASS |
| 6 | Repeat stop command | Pump remains stopped without error | PASS |

**Overall result:** PASS (6/6 steps)

**Observations:** The commanded speed remains configured after stopping, while the measured RPM becomes zero. Repeated stop commands are handled successfully.

**Defects identified:** None.


## MTC-002 — Speed input validation and boundary value analysis

**Requirement:** REQ-001  
**Execution date:** 2026-12-03  
**Test type:** Boundary Value Analysis / Negative / Functional  
**Priority:** High  
**Test tools:** Swagger UI, curl

**Precondition:** Pump stopped, no active faults.

| Input (RPM) | Expected HTTP | Actual HTTP | Expected stored speed | Actual stored speed | Status |
|---|---|---|---|---|---|
| 1 | 200 | 200 | 1 | 1 | PASS |
| 0 | 400 | 400 | 1 | 1 | PASS |
| 2 | 200 | 200 | 2 | 2 | PASS |
| 299 | 200 | 200 | 299 | 299 | PASS |
| 300 | 200 | 200 | 300 | 300 | PASS |
| 301 | 400 | 400 | 300 | 300 | PASS |
| -1 | 400 | 400 | 300 | 300 | PASS |
| 150 | 200 | 200 | 150 | 150 | PASS |
| 1.5 | 422 | 422 | 150 | 150 | PASS |
| fast | 422 | 422 | 150 | 150 | PASS |

**Overall result:** PASS (10/10 steps)

**Observations:**
- Valid boundary values were accepted.
- Out-of-range values were rejected without overwriting the previous valid setpoint.
- Swagger UI prevented submission of a noninteger RPM value through client-side validation.
- Direct HTTP requests verified server-side rejection of invalid input types.
- Configuring a speed while stopped did not automatically activate the pump.

**Defects identified:** None.

## MTC-003 — Invalid Boolean feedback input

**Execution date:** 2026-12-03  
**Test type:** Exploratory / Negative / API Integration  
**Priority:** High  
**Related requirement:** REQ-006 (additional input validation criterion)

**Objective:** Verify that invalid Boolean feedback is rejected without modifying the operating state.

**Preconditions:**
- Commanded speed: 150 RPM
- Pump running
- No active faults

**Test input:**

```json
{"measured_rpm": true}
```

| Parameter | Expected | Actual | Result |
|---|---|---|---|
| Input validation | Boolean rejected | Converted to 1 RPM | FAIL |
| Commanded speed | 150 | 150 | PASS |
| Measured RPM | 150 | 1 | FAIL |
| Running state | true | false | FAIL |
| Feedback fault | null | UNDERSPEED | FAIL |
| New fault event | None | Event ID 15 | FAIL |

**Overall result:** FAIL

**Evidence:** Events 14 and 15, recorded on 2026-12-03 at 08:48:12 UTC.

**Observations:** The API accepts Boolean feedback and converts it to a numerical value. This causes unintended fault detection and interruption of normal pump operation.

**Linked defect:** BUG-001

**Evidence limitation:** The original POST response status code was not captured. The subsequent status response and event history confirm the unintended state change.

## MTC-003-R1 — Confirmation testing of BUG-001

**Execution date:** 2026-12-03
**Test type:** Confirmation / Negative / API Integration
**Related defect:** BUG-001
**Corrective action:** Strict Pydantic input validation

**Precondition:** Pump running at 150 RPM without active faults.

| Input | Expected HTTP | Actual HTTP | Measured RPM | Running | Fault | Result |
| --- | --- | --- | --- | --- | --- | --- |
| true | 422 | 422 | 150 | true | None | PASS |
| false | 422 | 422 | 150 | true | None | PASS |
| "150" | 422 | 422 | 150 | true | None | PASS |
| 150 | 200 | 200 | 150 | true | None | PASS |
| 145.5 | 200 | 200 | 145.5 | true | None | PASS |
| 0 | 200 | 200 | 0 | false | BLOCKED | PASS |

**Overall result:** PASS (6/6 steps)

**Observations:**
- Boolean values are rejected without changing pump status.
- Numeric strings are rejected by strict input validation.
- Integer and floating-point measurements remain supported.
- Legitimate BLOCKED fault detection remains functional.

The original MTC-003 failure is retained as historical evidence.