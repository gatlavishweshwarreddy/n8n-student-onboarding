# n8n-student-onboarding
“End-to-end student onboarding automation with Slack, Notion, and Google Drive integration.”

Student Onboarding Automation Workflow

Automates the onboarding of students in a coaching program using n8n, integrating Slack, Notion, and Google Drive. This workflow ensures that student records are created, Slack channels are prepared, and course files are shared automatically.

Workflow Overview

Trigger: Form submission (collects First Name, Last Name, Email)

Flow:

Form Trigger →
Notion Query →
Deduplication Logic →
Slack Channel Creation →
Slack Invite →
Notion Record Creation →
Google Drive Folder Creation →
File Copy (template/document to student folder)
Prerequisites

Before running the workflow, ensure you have:

Notion API: Access to the Students Table database
Slack API tokens (x2) with permissions: channels:manage, channels:write, groups:write
Google Drive OAuth2 with Drive + Docs API access
Source file: "Task 3.docx" in Drive (template to copy for students)
n8n Instance (Cloud or self-hosted)


Key Logic:


Code Node Sanitization:
Converts names to lowercase
Replaces spaces/invalid characters with hyphens
Appends numeric suffix if duplicates exist

Generated Names:


Slack Channels: firstname-lastname-private-channel[-N]
Drive Folders: firstname-lastname[-N]
Deduplication: Ensures unique Slack channels and Drive folders even if multiple students share the same name


Workflow Nodes:



Form Trigger – Collects first name, last name, and email
Notion Query – Checks if student already exists
Code Node (Deduplication) – Sanitizes and ensures unique names
Slack Channel Creation – Creates private Slack channel
Slack Invite – Adds the student to the newly created channel
Notion Record Creation – Adds student info to the database
Drive Folder Creation – Creates student-specific folder
File Copy – Copies "Task 3.docx" into the new folder



Fixed Issues:



Empty names → Corrected Code node references
Invalid Slack names → Added regex sanitization
Node reference errors → Fixed expression syntax
Duplicate names → Implemented counter suffix logic


Execution Steps:


Import workflow into n8n
Configure credentials for Notion, Slack, Google Drive, and Form Trigger
Update Slack user ID in the workflow
Ensure "Task 3.docx" exists in Drive
Test form submission
Verify Slack channel creation, Notion record, and Drive folder + file copy
Importing the Workflow

To use this workflow:

Download the JSON file: student-onboarding-workflow.json
In n8n, go to Workflows → Import
Select the JSON file and import
Configure your credentials (Slack, Notion, Drive, Form Trigger)
Test the workflow
Testing Procedure
Submit test form with sample student info

Workflow Demo

A 40-second video demonstrating the workflow execution is included. The video shows:

Form submission with student details
Automatic creation of Slack private channel
Notion database record creation
Google Drive folder creation with "Task 3.docx" copied

Usage: View the video to understand the workflow in action and verify functionality before importing the workflow JSON.


Check:


Slack private channel is created and student is invited
Notion database record is created
Google Drive folder is created with file copy
Verify workflow logs for errors
Troubleshooting
Slack errors → Ensure user ID and permissions are correct
Notion empty result → Check database ID and API token
Drive copy fails → Confirm "Task 3.docx" exists in specified folder
Duplicate names issue → Verify Code node logic for counter suffix
