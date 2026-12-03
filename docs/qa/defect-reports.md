# Software Defect Reports

## BUG-001 — Boolean feedback input causes unintended pump shutdown

**Status:** Open  
**Severity:** High  
**Priority:** High  
**Reported on:** 2026-12-03  
**Affected baseline:** 0fa3056  
**Related test:** MTC-003  
**Component:** REST API / Input Validation

### Description

The feedback simulation endpoint accepts a Boolean value as a valid RPM measurement. The value `true` is converted to 1 RPM, causing an unintended UNDERSPEED fault and stopping the simulated pump.

### Preconditions

- Application running locally.
- Pump configured to 150 RPM.
- Pump running without active faults.

### Steps to reproduce

1. Execute `POST /speed/150`.
2. Execute `POST /start`.
3. Submit `{"measured_rpm": true}` to `POST /simulation/feedback`.
4. Execute `GET /status`.
5. Execute `GET /events?limit=5`.

### Expected behavior

- Invalid Boolean input is rejected with HTTP 422.
- Pump remains running.
- Measured RPM remains unchanged.
- No feedback fault is triggered.

### Actual behavior

- Boolean input is processed as 1 RPM.
- UNDERSPEED fault is triggered.
- Pump stops.

### Evidence

Event ID 14:
- Timestamp: 2026-12-03T08:48:12.075Z
- Type: feedback_received
- Commanded RPM: 150
- Measured RPM: 1

Event ID 15:
- Timestamp: 2026-12-03T08:48:12.081Z
- Type: feedback_fault_detected
- Fault code: UNDERSPEED

### Impact

Invalid API input can interrupt normal simulated pump operation and generate a misleading fault indication.

### Suspected root cause

Pydantic performs implicit type conversion before the feedback value reaches the Pump class. Consequently, the existing Boolean rejection in pump.py is bypassed.

### Proposed corrective action

Implement strict numeric input validation at the API boundary and add automated API integration tests for Boolean feedback values.

### Confirmation and regression testing

Pending.

### Additional reproduction evidence

**Date:** 2026-12-03

The defect was also reproduced using the Boolean value `false`.

**Input:** `{"measured_rpm": false}`

**Expected:** Input rejected with HTTP 422; pump remains running without a new fault.

**Actual:** Boolean input converted to 0 RPM, triggering a BLOCKED fault.

**Evidence:**
- Event 20: Pump started at 150 RPM.
- Event 21: Feedback received with measured RPM = 0.
- Event 22: BLOCKED fault detected.
- Timestamp: 2026-12-03T10:25:25.251Z.

**Reproduction status:** Confirmed for both Boolean values (`true` and `false`).

**Evidence limitation:** The HTTP response code was not provided in the execution record.

Both failures are attributed to the same suspected API input-validation defect.

## Automated defect reproduction

**Date:** 2026-12-03
**Environment:** Windows, Python 3.11.0, pytest 9.2.0

Added a parameterized API integration test:
`test_boolean_feedback_is_rejected_without_state_change`

| Input | Expected HTTP | Actual HTTP | Result |
| --- | --- | --- | --- |
| true | 422 | 200 | FAIL |
| false | 422 | 200 | FAIL |

Full regression suite:
- 97 passed
- 2 failed
- Execution time: 2.82 seconds

Both new test instances reproduce BUG-001.
All existing automated tests continue to pass.

Corrective action pending.