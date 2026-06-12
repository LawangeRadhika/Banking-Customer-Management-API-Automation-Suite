# Banking Customer Management API Automation Suite - Test Cases

## TC001 - Get Customer Details

| Field | Value |
|---------|---------|
| Test Case ID | TC001 |
| Test Scenario | Retrieve customer details |
| API | GET /users/1 |
| Objective | Verify customer details are returned successfully |
| Expected Result | Status code 200 and customer details displayed |
| Actual Result | Customer details returned |
| Status | Pass |

---

## TC002 - Create Customer

| Field | Value |
|---------|---------|
| Test Case ID | TC002 |
| Test Scenario | Create a new customer |
| API | POST /users |
| Objective | Verify customer creation |
| Expected Result | Status code 201 and customer ID generated |
| Actual Result | Customer created successfully |
| Status | Pass |

---

## TC003 - Update Customer

| Field | Value |
|---------|---------|
| Test Case ID | TC003 |
| Test Scenario | Update customer information |
| API | PUT /users/1 |
| Objective | Verify update request is accepted |
| Expected Result | Status code 200 |
| Actual Result | Update request processed successfully |
| Status | Pass |

---

## TC004 - Delete Customer

| Field | Value |
|---------|---------|
| Test Case ID | TC004 |
| Test Scenario | Delete customer |
| API | DELETE /users/1 |
| Objective | Verify customer deletion request |
| Expected Result | Status code 200 |
| Actual Result | Delete request processed successfully |
| Status | Pass |

---

## TC005 - Verify Request Chaining

| Field | Value |
|---------|---------|
| Test Case ID | TC005 |
| Test Scenario | Store customer ID from POST response and use it in subsequent requests |
| API | POST → GET |
| Objective | Verify dynamic data passing between requests |
| Expected Result | Customer ID stored and reused successfully |
| Actual Result | Customer ID passed through environment variable |
| Status | Pass |

---

## TC006 - Validate Response Time

| Field | Value |
|---------|---------|
| Test Case ID | TC006 |
| Test Scenario | Verify API response time |
| API | All APIs |
| Objective | Ensure API responds within acceptable time |
| Expected Result | Response time < 2000 ms |
| Actual Result | Response time within limit |
| Status | Pass |

---

## TC007 - Validate Response Headers

| Field | Value |
|---------|---------|
| Test Case ID | TC007 |
| Test Scenario | Verify Content-Type header |
| API | GET /users |
| Objective | Ensure JSON response format |
| Expected Result | Content-Type contains application/json |
| Actual Result | Header validated successfully |
| Status | Pass |