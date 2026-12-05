Handoff Documentation: iBelong Self-Service Patient Portal & Intelligent Intake Engine

Prepared by: Aidan McClintock (Project Manager), Matthew Tarallo (Business Analyst), Landon Sifford (Systems Architect)
Date: December 2026

This document hands the iBelong Patient Portal project from the delivery team to the operations and clinic teams. It covers what was delivered, how the system fits together, how to run and support it, and where every project artifact lives.

1. What was delivered

All 17 user stories across 5 epics were completed over 3 two-week sprints (October 12 to November 22, 2026), for a total of 93 story points.

Epic	Delivered features	Issues
1. Patient Onboarding	Digital patient forms, medical history questionnaire, document uploads, digital consent forms, insurance pre-check	#3, #4, #5, #6, #7
2. Appointment Scheduling	Scheduling interface, text/email reminders, auto-fill waitlist	#8, #9, #10
3. Automated Patient Services	AI call system, automated billing, automated payment reminders	#11, #12, #13
4. Patient Verification	Insurance and ID verification, multi-step identity verification, document expiration alerts	#14, #15, #16
5. Patient Profile & Security	Patient management page, authentication, patient activity log	#17, #18, #19

Out of scope (see Project Scope Statement): EHR replacement, historical record migration, clinical messaging and post-visit clinical follow-up, end-to-end prior authorization, autonomous diagnosis, financial functions beyond balances/payments/reminders, and appointment cancellation/rescheduling.

2. System architecture
handoff
Patientweb browser / phone
Authentication &Multi-Step IdentityVerification
Patient Portal
Onboardingforms, history, consent,uploads
Schedulingbooking + waitlist
Billingbalances + payments
Profile &Activity Log
Secure DocumentStorage
Insurance Eligibility API
Clinic ScheduleSystem
Notification Servicetext + email
Approved Payment Provider
AI Call System
Clinic Staffauthorized employees
Verification Consoleinsurance + ID review
Audit Log

Key design rules

Every patient-facing feature sits behind authentication; sensitive actions require the additional verification step.
Only authorized employees can see verification documents and status (role-based access).
Identity verification is never treated as proof of insurance eligibility; the automated pre-check (#7) and staff review (#14) run as one coordinated workflow.
Insurance eligibility results are not shown as guaranteed payment or prior authorization.
Payments go only through an approved payment provider; the portal does not store card data.
All logins, profile changes and verification actions write to the audit log, which feeds the patient activity log (patients only see their own records).
3. Operational runbook
Daily checks
Check	What to look for	Owner
Reminder delivery	Failed text/email reminders in the delivery log	Operations
Insurance pre-check queue	Results stuck in "unresolved"; route to staff verification	Front desk / billing
Verification console	Patients with missing ID or insurance flagged before their appointment	Front desk
AI call system	Failed or transferred calls recorded for follow-up	Call center lead
Payment failures	Failed payments and any duplicate charge alerts	Billing
Common issues and responses
Symptom	Likely cause	Response
Patient can't log in	Wrong credentials or failed identity step	Direct patient to account recovery; staff never reset passwords by phone without verification
Upload rejected	Unsupported file type or file too large	Ask patient to upload a supported type (e.g., PDF/JPG/PNG) within the size limit
Slot shows as booked twice	Concurrent booking or waitlist fill	Escalate to IT; booking and waitlist logic must not double-book
Insurance shows "unable to verify"	Payer API timeout or missing data	Staff completes manual review in the verification console
Reminder not received	Wrong contact info or patient opted out	Patient updates contact preferences on the management page
Balance looks wrong	Out of sync with billing system	Billing confirms against the source system before the patient pays
Escalation path
Clinic front desk / call center
Operations lead
IT support (system and integration issues)
Privacy/HIPAA officer (any suspected unauthorized access or data exposure)
Security and compliance reminders
Treat all patient data as protected health information under HIPAA.
Review employee access permissions whenever staff change roles or leave.
Keep backups and recovery procedures tested; data is encrypted in transit and at rest.
4. User manual (quick start)
For patients
Create an account and complete identity verification.
Onboarding: fill out intake forms, the medical history questionnaire and consent forms, and upload your ID and insurance card before your visit.
Check insurance: the portal runs an automatic eligibility check and shows the result.
Book an appointment: choose an open date and time, or join the waitlist to be placed into an earlier opening.
Reminders: choose text, email or both on your profile page.
Billing: view balances and pay online; you'll get reminders before due dates.
Profile and activity: update your information and review recent account activity.
For clinic staff
Sign in with your employee account.
Open the verification console to see each patient's insurance and ID status shown separately, with missing items flagged.
Review uploaded documents and record the verification result.
Follow up on unresolved insurance checks, failed reminders and AI-call transfers.
5. Project artifact index
Artifact	Location
Project overview and team roles	README.md
Project scope statement	Project Scope Statement
Epics and user stories	epic.md
Acceptance criteria	etc
Sprint plan and milestones	Sprints
RACI matrix	RACI.md
Risk register	RiskRegister.md
Change impact assessment	ImpactAssesment.md
Metrics and EVM report	Metrics-and-EVM-Report.md
Executive status report	executive-status-report.md
Lessons learned	LESSONS-LEARNED.md
Issues and project board	GitHub Issues and Projects tabs for this repository
6. Open items for the receiving team
Confirm the release matrix (participating clinics, appointment types, forms, languages) before go-live.
Train clinic staff on the verification console and AI-call handoff before rollout.
Begin tracking actual hours/cost so future reporting uses measured data instead of estimates.
Appointment cancellation and rescheduling remain out of scope and are the most likely next enhancement
