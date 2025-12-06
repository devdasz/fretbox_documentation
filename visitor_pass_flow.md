# Gate Pass Flow Documentation

This document describes the API flow for Guest/Visitor Gate Pass in Fretbox.
It focuses on **actions**, **payloads**, **field changes**, and **screenshots for each step**.

Two possible creation flows exist:

* **Flow A — Resident creates the pass** (example: `id = 40`)
* **Flow B — Security creates the pass and requests resident approval** (example: `id = 41`)

Below each flow is shown separately with placeholders for screenshots.

---

## Flow A — Pass Created by Resident (Example: `id = 40`)

### 1. Resident Creates Pass

**API:** `POST /createPass`
**Payload:**

```json
{
  "visitor_id":19,
  "expected_dt":"2025-12-05",
  "expected_tm":"15:40:00",
  "visit_purpose_id":"Personal",
  "extra_pax":0,
  "visitor_ids":"19",
  "duration":60,
  "vehicle_type_id":null,
  "vehicle_no":"",
  "description":"neighbour will come"
}
```

**Field changes:**

* `status` → `NEW`
* `visitor_id`, `visitor_ids`, other visitor meta set
* `entry_dt`, `entry_tm`, `exit_dt`, `exit_tm` → empty
* `residence_actions` → empty

**Screenshot:**
<!-- ![Resident Creates Pass](screenshots/flowA_step1.png) -->
<img src="screenshots/flowA_step1.png" width="300" />

### 2. Security Approves Visitor Arrival at Gate

**API:** `POST /gatePassGroupArrival`
**Payload:**

```json
{
  "request_id":[40],
  "visitor_id":[19],
  "isRegular":0,
  "visitor_local_id_proof_type":null,
  "extra_pax":null,
  "reject_reason":"user is coming"
}
```

**Field changes:**

* `entry_dt` → set
* `entry_tm` → set
* `entry_approved_by` → `SECURITY`
* `entry_approve_user_name` → security user name
* `status` → `APPROVED`
* `updated_at` → timestamp
* `rejected_reason` → may contain approval remark

**Screenshot:**
<!-- ![Security Approves Arrival](screenshots/flowA_step2.png) -->
<img src="screenshots/flowA_step2.png" width="300" />

### 3. Security Marks Visitor Exit

**API:** `POST /gatePassExit`
**Payload:**

```json
{
  "visitor_id":[19]
}
```

**Field changes:**

* `exit_dt` → set
* `exit_tm` → set
* `exitUser` → security user name
* `status` → `EXIT`
* `updated_at` → timestamp

**Screenshot:**
<!-- ![Security Marks Exit](screenshots/flowA_step3.png) -->
<img src="screenshots/flowA_step3.png" width="300" />

---

## Flow B — Pass Created by Security (Request-to-Resident) (Example: `id = 41`)

### 1. Security Creates Pass for Resident Approval

**API:** `POST /guestPass`
**Payload:**

```json
{
  "visitor_id":"19",
  "for":"resident",
  "resident_id":"421",
  "visitor_name":"Prasun Das",
  "visitor_contact":"1234567890",
  "isEntryApproved":"0",
  "private":"0",
  "visitor_gender":"O",
  "expected_dt":"2025-12-05",
  "expected_tm":"15:51:00",
  "visit_purpose_id":"Personal",
  "extra_pax":0,
  "visitor_ids":"19",
  "duration":60,
  "vehicle_type_id":null,
  "vehicle_no":"",
  "description":"Neighbour is want to visit again"
}
```

**Field changes:**

* `status` → `APPROVAL_PENDING`
* `permit_user` → security user name
* `residence_actions` → empty

**Screenshot:**
<!-- ![Security Creates Pass](screenshots/flowB_step1.png) -->
<img src="screenshots/flowB_step1.png" width="300" />
<img src="screenshots/flowB_step1B.png" width="300" />

### 2. Resident Approves Request

**API:** `POST /residentGatePassUpdate`
**Payload:**

```json
{
  "pass_id":"41",
  "action":"approve"
}
```

**Field changes:**

* `residence_actions` → populated with resident approval
* `residence_status` → `APPROVED`
* `status` → remains `APPROVAL_PENDING`
* `updated_at` → timestamp

**Screenshot:**
<!-- ![Resident Approves Request](screenshots/flowB_step2.png) -->
<img src="screenshots/flowB_step2.png" width="300" />
<img src="screenshots/flowB_step2B.png" width="300" />

### 3. Security Approves Visitor Arrival at Gate

**API:** `POST /gatePassGroupArrival`
**Payload:**

```json
{
  "request_id":[41],
  "visitor_id":[19],
  "isRegular":0,
  "visitor_local_id_proof_type":null,
  "extra_pax":null,
  "reject_reason":"entering the visitor"
}
```

**Field changes:**

* `entry_dt`, `entry_tm` → set
* `entry_approved_by`, `entry_approve_user_name` → `SECURITY`
* `status` → `APPROVED`
* `updated_at` → timestamp
* `rejected_reason` → may contain comment

**Screenshot:**
<!-- ![Security Approves Arrival](screenshots/flowB_step3.png) -->

<img src="screenshots/flowA_step2.png" width="300" />

### 4. Security Marks Visitor Exit

**API:** `POST /gatePassExit`
**Payload:**

```json
{
  "visitor_id":[19]
}
```

**Field changes:**

* `exit_dt`, `exit_tm` → set
* `exitUser` → security user name
* `status` → `EXIT`
* `updated_at` → timestamp

**Screenshot:**
<!-- ![Security Marks Exit](screenshots/flowB_step4.png) -->
<img src="screenshots/flowA_step3.png" width="300" />

---

## Differences Between Flow A and Flow B

* **Flow A:** Resident initiates pass → initial `status = NEW`; security directly approves at gate.
* **Flow B:** Security initiates → initial `status = APPROVAL_PENDING`; resident must approve first.
* **Flow B:** `residence_actions` and `residence_status` populated after resident approval; Flow A does not require this step.
* **Gate approval fields (`entry_dt`, `entry_tm`, `entry_approved_by`)** are updated by security in both flows.

---

## Final Flow Summary (Field Changes Only)

| Step # | Flow A (Resident-created, id=40)                                                                                                                         | Flow B (Security-created, id=41)                                                                                                            |
| ------ | -------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| 1      | Resident creates pass → `status = NEW`, visitor fields set                                                                                               | Security creates pass → `status = APPROVAL_PENDING`, `permit_user` set                                                                      |
| 2      | Security approves at gate → `status = APPROVED`, `entry_dt`, `entry_tm`, `entry_approved_by`, `entry_approve_user_name`, `rejected_reason`, `updated_at` | Resident approves request → `residence_actions` populated, `residence_status = APPROVED`, `status` remains `APPROVAL_PENDING`, `updated_at` |
| 3      | Security marks exit → `status = EXIT`, `exit_dt`, `exit_tm`, `exitUser`, `updated_at`                                                                    | Security approves at gate (after resident approval) → same as Flow A gate approval                                                          |
| 4      | —                                                                                                                                                        | Security marks exit → `status = EXIT`, `exit_dt`, `exit_tm`, `exitUser`, `updated_at`                                                       |

---
