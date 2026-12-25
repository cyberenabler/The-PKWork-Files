# The-PKWork-Files

Project Description
Investigating a complex, multi-stage security breach using Microsoft Sentinel to perform log analysis, reconstruct attacker timelines, trace affected systems, and draft remediation strategies.
Repository Topics & Tags
soc-analytics, microsoft-sentinel, kql, incident-response, digital-forensics, threat-hunting
README.md
# The PKWork Files: Multi-Stage Incident Investigation

## Recruiter Focus Overview

This project demonstrates my ability to act as a SOC Analyst investigating a complex, multi-stage security breach. By leveraging Microsoft Sentinel, I performed log analysis, reconstructed attacker timelines, traced affected systems, and evaluated evidence to produce actionable remediation steps.

## Investigation Flowchart

Input: Initial Alerts & Anomalies
  │
  ▼
Process: Microsoft Sentinel Incident Queue
  │
  ▼
Investigation: Investigation Log & Tracking
  │
  ▼
Trace: Timeline Reconstruction
  │
  ▼
Analysis: Evidence, Scope & Confidence Assessment
  │
  ▼
Output: Final Incident Report & Remediation

## Student Lab Practice Guide

### Step 1: Locate the Incident
In Sentinel's Incident Queue, find the multi-stage incident titled with "Mirage." Open the alert with the highest event volume.

### Step 2: Maintain an Investigation Log
Keep a separate working document (notebook). Record every pertinent finding with:
* Time (if available)
* Source (product/table)
* Entity (user, host, IP, file)
* Finding (what you observed)
* Interpretation (why it matters)
* Evidence (KQL query or screenshot)

### Step 3: Establish the Timeline
Construct a chronological timeline of the events. Show what happened first and how the attack progressed across different systems.

### Step 4: Assess Scope and Confidence
Evaluate your conclusions and label them:
* **Confirmed** (directly supported by evidence)
* **Likely** (strongly indicated)
* **Unknown** (cannot be determined with available telemetry)

### Step 5: Draft Recommendations
Based on your findings, propose mitigation strategies to harden the infrastructure and prevent similar incidents.

