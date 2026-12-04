# Coaching Institute Lead Management & Automation System

An automated student inquiry management system built using **n8n and Google Sheets**.

The system helps coaching institutes manage student inquiries, validate submissions, detect duplicate records, classify leads, and schedule follow-ups.

## 1. Business Problem

Coaching institutes receive many student inquiries every month. Managing these inquiries manually can lead to:

- Duplicate student records
- Incorrect or incomplete information
- Missed follow-up calls
- Poor lead prioritization
- Difficulty tracking inquiry status

## 2. Project Objectives

- Automate student inquiry capture.
- Validate submitted information.
- Detect duplicate inquiries.
- Classify leads as Hot or Cold.
- Calculate follow-up dates automatically.
- Maintain organized Google Sheets records.

## 3. Key Features

| Feature | Description |
|---|---|
| Lead Capture | Collects student inquiries through an n8n form |
| Data Validation | Checks required fields and data formats |
| Duplicate Detection | Checks Mobile and DOB together |
| Lead Classification | Classifies inquiries as Hot or Cold |
| Follow-up Scheduling | Calculates follow-up dates |
| Google Sheets Integration | Maintains inquiry and follow-up records |

## 4. Business Logic

### Duplicate Detection
An inquiry is considered a duplicate when both Mobile Number and DOB match an existing record in Master_Students.

### Lead Classification
- Hot Lead: Marks >= 75, Class >= 9, and Course_ID is not NOR004.
- Cold Lead: All other inquiries.

### Follow-up Scheduling
- Hot Lead: Follow-up after 2 calendar days.
- Cold Lead: Follow-up after 4 calendar days.

## 5. Workflow Architecture

The workflow follows this process:

Student Inquiry Form → Data Validation → Rough Leads → Duplicate Detection → Lead Classification → Master Students → Follow-up Scheduling → Followup Tracker.

## 6. Technology Stack

- n8n — Workflow automation
- Google Sheets — Data storage
- JavaScript — Business logic and data processing
- JSON — Workflow export and configuration

## 7. Google Sheets Structure

The project uses the following sheets:

- Rough_Leads
- Master_Students
- Followup_Tracker
- Course_Master

### Rough Leads
Stores valid submitted inquiries, including duplicate submissions.

### Master Students
Stores unique inquiries only.

### Followup Tracker
Maintains follow-up dates, lead status, call responses, and remarks.

## 8. Project Files

- `Document 9 (1).pdf` — Technical Documentation
- `Coaching_Institute_Portfolio[1].json` — Sanitized n8n Workflow
- `Coaching_Institute_Testing_Report.docx` — Testing Report
- `Rough Sheet.png` — Rough Leads screenshot
- `master sheet.png` — Master Students screenshot
- `mermaid-diagram (1).png` — Workflow Architecture Diagram

## 9. Screenshots

### Rough Leads
![Rough Leads](Rough%20Sheet.png)

### Master Students
![Master Students](master%20sheet.png)

### Workflow Architecture
![Workflow Architecture](mermaid-diagram%20%281%29.png)

## 10. Setup Instructions

1. Download the sanitized workflow JSON file.
2. Import it into your n8n instance.
3. Connect your Google account credentials.
4. Configure your own Google Sheets document and sheet IDs.
5. Verify node mappings and workflow settings.
6. Test the workflow using sample data.
7. Activate the workflow after successful verification.

**Note:** The exported workflow requires your own credentials and configuration before execution.

## 11. Testing Status

Functional testing has been performed during development.

Some final verification items remain pending. Refer to `Coaching_Institute_Testing_Report.docx` for individual test cases, results, and outstanding checks.

## 12. Data Security

All demonstration records are dummy test data. The published workflow is a sanitized portfolio export. Never use real student personal information in public demonstrations.

## 13. Future Improvements

- Automated call reminders
- Admission status tracking
- Student fee management
- Performance dashboards
- Advanced lead analytics

## 14. Author

**Manish Kumar**

GitHub: [manishgarhi-lab](https://github.com/manishgarhi-lab)

---

*This project was developed as a practical business process automation portfolio project using n8n and Google Sheets.*

