# SOC Level 1 Alert Triage

## Overview

This repository documents my learning and practical work from the **SOC Level 1 Alert Triage** module.

The focus of this module is understanding how Security Operations Center (SOC) analysts receive, prioritise, investigate, classify, document, and resolve security alerts.

The primary focus is the **SOC L1 analyst**, who acts as the first line of defence when suspicious activity is detected.

---

## Learning Objectives

* Understand the concept and lifecycle of SOC alerts.
* Understand how events become alerts.
* Learn common alert properties.
* Understand alert severity, status, and verdict.
* Learn how to prioritise alerts.
* Perform L1 alert triage.
* Distinguish True Positives from False Positives.
* Document investigation findings.
* Understand when alerts should be escalated to L2.

---

## 1. From Events to Alerts

The alert lifecycle can be represented as:

```text
Event
  ↓
System Log
  ↓
SIEM / EDR / Security Platform
  ↓
Detection Rule
  ↓
Alert
  ↓
SOC Analyst
  ↓
Investigation
  ↓
Verdict
  ↓
Resolution / Escalation
```

An event could be:

* User login
* Process execution
* File download
* Network connection
* Cloud activity

Security systems collect these events as logs. Detection rules analyse the logs and generate alerts when suspicious activity is identified.

---

## 2. Alert Management Platforms

| Technology | Examples                        | Role                             |
| ---------- | ------------------------------- | -------------------------------- |
| SIEM       | Splunk ES, Elastic              | Centralised security monitoring  |
| EDR/NDR    | Microsoft Defender, CrowdStrike | Endpoint/network detection       |
| SOAR       | Splunk SOAR, Cortex SOAR        | Alert aggregation and automation |
| ITSM       | Jira, TheHive                   | Ticket and workflow management   |

---

## 3. SOC L1 Responsibilities

A SOC L1 analyst:

1. Reviews incoming alerts.
2. Filters and prioritises them.
3. Takes ownership of an alert.
4. Performs initial investigation.
5. Determines whether activity is malicious.
6. Classifies the alert.
7. Documents findings.
8. Escalates genuine threats when necessary.
9. Closes resolved alerts.

### SOC Escalation Structure

```text
L1 Analyst
   ↓
Initial Investigation
   ↓
Suspicious / Confirmed Threat
   ↓
L2 Analyst
   ↓
Deep Investigation & Remediation
```

---

## 4. Alert Properties

### Alert Time

The time when the alert was created.

The alert time may differ from the actual event time.

### Alert Name

A short description based on the detection rule.

Examples:

* Unusual Login Location
* Email Marked as Phishing
* Windows RDP Bruteforce
* Potential Data Exfiltration

### Alert Severity

Indicates the urgency of the alert.

```text
Low
 ↓
Medium
 ↓
High
 ↓
Critical
```

### Alert Status

Represents the current state of the investigation.

Common statuses:

* New
* In Progress
* Closed

### Alert Verdict

Represents the analyst's classification.

* **True Positive:** Genuine malicious/suspicious activity.
* **False Positive:** Benign activity incorrectly detected.

### Alert Assignee

The analyst responsible for investigating the alert.

### Alert Description

Explains:

* Why the alert was generated.
* What behaviour is suspicious.
* Potential investigation guidance.

### Alert Fields

Contain evidence related to the detection.

Examples:

* Hostname
* Username
* Command line
* IP address
* Other relevant indicators

---

## 5. Alert Prioritisation

When multiple alerts are waiting for investigation, prioritise them systematically.

### Step 1 — Filter

Only select alerts that are:

* New
* Unassigned
* Unresolved

Avoid taking alerts already being investigated by another analyst.

### Step 2 — Sort by Severity

Recommended order:

```text
Critical
   ↓
High
   ↓
Medium
   ↓
Low
```

### Step 3 — Sort by Age

For alerts with similar severity, investigate older alerts before newer ones.

```text
Oldest → Newest
```

### Priority Rule

> **Severity first, then age.**

---

## 6. Alert Triage Process

### Phase 1 — Initial Actions

```text
Assign Alert
     ↓
Set In Progress
     ↓
Review Alert Details
```

Review:

* Alert name
* Severity
* Description
* Affected entity
* Alert fields
* Relevant indicators

---

### Phase 2 — Investigation

Determine what happened and whether the activity is legitimate.

#### Identify the Target

Look for:

* Affected user
* Hostname
* Network resource
* Cloud resource
* Website

#### Understand the Activity

Determine whether the alert relates to:

* Suspicious login
* Malware
* Phishing
* Credential attacks
* Data exfiltration
* Other suspicious behaviour

#### Review Surrounding Events

Check events occurring:

* Before the alert
* During the alert
* After the alert

This provides context and can reveal a larger attack chain.

#### Validate with Threat Intelligence

Use available:

* Threat intelligence platforms
* SIEM/EDR evidence
* Internal knowledge
* Workbooks
* Playbooks
* Runbooks

---

## 7. Final Actions

After investigation, determine the verdict.

### True Positive

```text
Malicious Activity
       ↓
True Positive
       ↓
Document Evidence
       ↓
Escalate if Required
       ↓
Close
```

### False Positive

```text
Benign Activity
       ↓
False Positive
       ↓
Document Reasoning
       ↓
Close
```

---

## 8. Investigation Questions

During triage, ask:

### Who?

Who is affected?

### What?

What activity triggered the alert?

### When?

When did the activity occur?

### Where?

Which host, network, cloud resource, or application was involved?

### Why?

Why did the detection rule consider the activity suspicious?

### What happened next?

Were there related actions after the alert?

---

## 9. Practical Alert Triage Checklist

* [ ] Filter for new/unassigned alerts.
* [ ] Prioritise by severity.
* [ ] Use alert age as a secondary priority.
* [ ] Assign the alert to yourself.
* [ ] Change status to `In Progress`.
* [ ] Read the alert description.
* [ ] Identify affected users/hosts/resources.
* [ ] Review alert fields and indicators.
* [ ] Analyse surrounding events.
* [ ] Check available threat intelligence.
* [ ] Determine True Positive or False Positive.
* [ ] Document investigation findings.
* [ ] Escalate genuine threats when required.
* [ ] Change the alert to `Closed` when complete.

---

## 10. Key SOC Concepts

| Concept            | Meaning                                                     |
| ------------------ | ----------------------------------------------------------- |
| **Event**          | An activity occurring in a system                           |
| **Log**            | Recorded information about an event                         |
| **Alert**          | Notification generated when suspicious activity is detected |
| **Triage**         | Investigation and classification of an alert                |
| **True Positive**  | Alert represents genuine malicious activity                 |
| **False Positive** | Alert represents benign activity                            |
| **Severity**       | Urgency/impact level                                        |
| **Status**         | Current workflow state                                      |
| **Assignee**       | Analyst responsible for the alert                           |
| **Escalation**     | Passing an alert to a higher-level analyst                  |

---

## 11. Final Takeaways

The core SOC L1 workflow is:

```text
Prioritise
    ↓
Assign
    ↓
Investigate
    ↓
Validate
    ↓
Classify
    ↓
Document
    ↓
Escalate / Close
```

Effective alert triage requires more than simply reacting to alerts. A good analyst must gather context, analyse evidence, identify attack indicators, make a defensible classification, and communicate findings clearly.

---

## Skills Practised

* SOC Alert Triage
* Alert Prioritisation
* SIEM/EDR Investigation
* Security Event Analysis
* True Positive / False Positive Classification
* Incident Escalation
* Security Documentation
* Blue Team Operations

---

## Learning Outcome

This module strengthened my understanding of how a SOC L1 analyst handles alerts from initial detection through final resolution. It also provided a practical framework for investigating suspicious activity while maintaining proper ownership, prioritisation, documentation, and escalation procedures.
