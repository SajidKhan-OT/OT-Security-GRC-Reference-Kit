# IEC 62443 — Foundational Requirements (FR1–FR7)

IEC 62443 is the leading international standard for securing Industrial Automation and 
Control Systems (IACS). It defines seven Foundational Requirements (FRs) that form the 
basis for assigning Security Levels (SL0–SL4) to zones and conduits.

## FR1 — Identification and Authentication Control (IAC)
Identify and authenticate all users (human, software processes, devices) before allowing 
access to the IACS.

## FR2 — Use Control (UC)
Enforce the assigned privileges of an authenticated user to perform the requested action 
on the IACS, and monitor the use of these privileges.

## FR3 — System Integrity (SI)
Ensure the integrity of the IACS to prevent unauthorized manipulation of data or software, 
both at rest and in transit.

## FR4 — Data Confidentiality (DC)
Ensure the confidentiality of information on communication channels and in data repositories, 
preventing unauthorized disclosure.

## FR5 — Restricted Data Flow (RDF)
Segment the control system via zones and conduits to limit unnecessary data flow, reducing 
the impact of a security breach.

## FR6 — Timely Response to Events (TRE)
Respond to security violations by notifying the proper authority, reporting needed evidence 
of the violation, and taking timely corrective action.

## FR7 — Resource Availability (RA)
Ensure the availability of the IACS against degradation or denial of essential services, 
which is the top priority in OT environments (unlike IT, where confidentiality is usually 
prioritized).

---

## Why this matters in practice
- Each FR is assigned a **target Security Level (SL-T)** per zone, based on risk assessment
- Compliance is measured against the **achieved Security Level (SL-A)** of implemented controls
- A gap between SL-T and SL-A is where compensating controls or remediation plans are required

*Reference: ISA/IEC 62443-3-3 — System security requirements and security levels*
