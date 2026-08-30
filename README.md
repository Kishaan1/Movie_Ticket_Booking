# Movie_Ticket_Booking
## Movie Ticket Booking Management Application 🎬🎟️
The Movie Ticket Booking Management Application is an end-to-end Business Process Management (BPM) solution designed to streamline and automate the entire lifecycle of cinema ticket reservations.
## Overview
This project is an end-to-end Business Process Management (BPM) application developed using the **Pega Platform**. It automates and manages the entire lifecycle of a movie ticket booking process—from the initial customer request to ticket allocation, manager approvals, and automated email confirmations.

## Key Features Implemented
* **Case Lifecycle Design:** Structured multi-stage workflow seamlessly guiding cases through *Booking Request -> Availability -> Approval -> Booking Execution*.
* **Data Modeling:** Created reusable Data Objects to manage `Movie` (Name, Genre) and `Show` (Date, Time, Capacity) details independently.
* **Dynamic UI Configurations:** Developed contextual User Interfaces, including interactive forms for data entry and read-only views for booking review and approvals.
* **Smart Routing & Approvals:** Implemented approval steps routed to specific owners and automated work queue routing (e.g., `PremiumShowQueue` vs. `StandardShowQueue`) using Business Decision Logic based on Show Type.
* **SLA Configuration (Service Level Agreements):** Enforced processing timelines with predefined Goals (1 day) and Deadlines (2 days), with automatic urgency escalation to ensure prompt service.
* **Automated Correspondence:** Integrated an automated email mechanism to dispatch structured booking confirmations (including Case ID, Total Cost, and Seat Numbers) to customers upon successful resolution.

## Technologies & Skills Used
* **Platform:** Pega Platform (App Studio)
* **Domain:** Low-Code Development, Workflow Automation, Case Management.
* **Key Pega Concepts:** Case Types, Data Records, Data References, Routing Logic, SLAs, and Automation (Email).

---
*Developed as part of the Pega Platform Internship Program.*
