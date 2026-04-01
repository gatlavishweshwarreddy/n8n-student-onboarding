# n8n-student-onboarding
“End-to-end student onboarding automation with Slack, Notion, and Google Drive integration.”

Technical README (README.md)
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
Key Logic
Code Node Sanitization:
Converts names to lowercase
Replaces spaces/invalid characters with hyphens
Appends numeric suffix if duplicates exist
Generated Names:
Slack Channels: firstname-lastname-private-channel[-N]
Drive Folders: firstname-lastname[-N]
Deduplication: Ensures unique Slack channels and Drive folders even if multiple students share the same name
Workflow Nodes
Form Trigger – Collects first name, last name, and email
Notion Query – Checks if student already exists
Code Node (Deduplication) – Sanitizes and ensures unique names
Slack Channel Creation – Creates private Slack channel
Slack Invite – Adds the student to the newly created channel
Notion Record Creation – Adds student info to the database
Drive Folder Creation – Creates student-specific folder
File Copy – Copies "Task 3.docx" into the new folder
Fixed Issues
Empty names → Corrected Code node references
Invalid Slack names → Added regex sanitization
Node reference errors → Fixed expression syntax
Duplicate names → Implemented counter suffix logic
Execution Steps
Import workflow into n8n
Configure credentials for Notion, Slack, Google Drive, and Form Trigger
Update Slack user ID in the workflow
Ensure "Task 3.docx" exists in Drive
Test form submission
Verify Slack channel creation, Notion record, and Drive folder + file copy
Additional Notes
You can add additional Slack notifications for success/failure logs
Optional: Add email notifications to students once onboarding is complete
Supports multiple simultaneous student submissions
HOW_TO_RUN.md
Student Onboarding Automation – How to Run
Prerequisites Checklist
 Notion API token and Students Table ID
 Slack API tokens (x2) with proper permissions
 Google Drive OAuth2 credentials (Drive + Docs API)
 "Task 3.docx" template in Google Drive
 n8n instance ready to import workflow
Step-by-Step Setup
1. Form Trigger
Configure n8n form trigger node
Collect: First Name, Last Name, Email
2. Notion Integration
Add Notion API credentials
Set up database query to check for existing students
3. Deduplication / Code Node
Copy code node from workflow
Ensure it correctly sanitizes names and handles duplicates
4. Slack Integration
Add Slack API credentials
Configure channel creation node
Configure invite node with student email or Slack user ID
5. Notion Record Creation
Create a new record in Students Table with first name, last name, email, and folder info
6. Google Drive Integration
Configure folder creation node
Copy "Task 3.docx" to new folder for student
Testing Procedure
Submit test form with sample student info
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
✅ Tips
Version your workflow in n8n before making major changes
Keep a copy of "Task 3.docx" as a template in a master folder
Use Slack test workspace to avoid cluttering production channels

I can also create a GitHub-ready folder structure with these two files and optional screenshots/diagram for workflow visualization if you want—it will make your project very professional and easy for recruiters or collaborators to understand.

Do you want me to do that next?

what should i name in git respository and its description

For your GitHub repository, you want the name to be concise, clear, and searchable, and the description to quickly convey what the project does. Since this is an n8n onboarding automation for a coaching program, here are some professional suggestions:

Repository Name Ideas
n8n-student-onboarding ✅ (clean, simple, professional)
coaching-onboarding-automation
student-onboarding-workflow
n8n-coaching-workflow
automated-onboarding-slack-notion-drive (more descriptive but long)

My recommendation: n8n-student-onboarding – short, searchable, and clear that it’s an n8n workflow.

Repository Description Ideas
“Automated student onboarding workflow using n8n, Slack, Notion, and Google Drive.” ✅
“n8n workflow to create Slack channels, Notion records, and Drive folders for student onboarding.”
“Coaching program automation: form submission → Notion → Slack → Google Drive workflow.”
“End-to-end student onboarding automation with Slack, Notion, and Google Drive integration.”

My recommendation:
“Automated student onboarding workflow using n8n, Slack, Notion, and Google Drive.” – clear, concise, and professional.

If you want, I can also draft the perfect first GitHub commit structure with README.md, HOW_TO_RUN.md, and maybe a workflow.json export of your n8n workflow so it’s immediately usable. This will make your repo recruiter-ready.

Do you want me to do that next?

should i download workflow and upload it or no

Yes – you should definitely download/export your n8n workflow and upload it to GitHub. This makes your repo fully usable and reproducible by anyone who clones it. Here’s why and how:

Why You Should Export the Workflow
Portability: Others can import your workflow into their n8n instance directly.
Versioning: You can track changes in the workflow over time.
Professionalism: Shows a complete, working project, not just docs.
Collaboration: Team members can fork or contribute easily.
How to Do It
In n8n, go to your workflow.
Click Workflow → Export.
Choose JSON format.
Save as: student-onboarding-workflow.json (matches your repo).
Upload this JSON file to your GitHub repository.
GitHub Repo Structure Suggestion
n8n-student-onboarding/
│
├── README.md
├── HOW_TO_RUN.md
├── student-onboarding-workflow.json
└── assets/             # Optional: screenshots or diagrams

This way, your README explains everything, your HOW_TO_RUN guides setup, and your JSON file is the actual workflow ready to import.

If you want, I can write the final polished README with links to the workflow JSON and maybe add optional workflow diagram instructions, so your repo looks fully professional on GitHub.

Do you want me to do that?

it has only download share move import

Ah! That makes sense — in n8n, the workflow export options are a bit limited depending on whether you’re on Cloud or self-hosted. Let me clarify the correct approach:

Options in n8n Cloud / Desktop
Download JSON – This is exactly what you want for GitHub.
Click Workflow → Download
It saves your workflow as a .json file
This file can be imported back into any n8n instance
✅ This is the standard way to share workflows
Share / Move – These are for sharing within n8n or moving between folders/workspaces.
Not suitable for GitHub
These don’t give a portable JSON file
Import – Only used when bringing a workflow into n8n from a JSON file
What to do for GitHub
Click Download → JSON → Save as student-onboarding-workflow.json
Upload that JSON file to your repository
Then in your README, add a note like:
## Importing the Workflow
To use this workflow:

1. Download the JSON file: `student-onboarding-workflow.json`
2. In n8n, go to **Workflows → Import**
3. Select the JSON file and import
4. Configure your credentials (Slack, Notion, Drive, Form Trigger)
5. Test the workflow

This is the recommended and standard way.

If you want, I can update your README and HOW_TO_RUN to explicitly include this JSON import instruction, making it fully GitHub-ready. Do you want me to do that?

now the total readme is show me

Perfect! Here’s a complete, polished, GitHub-ready README for your Student Onboarding Automation Workflow. I’ve merged all the technical info, execution steps, fixed issues, and workflow JSON instructions in one professional document:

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
Key Logic
Code Node Sanitization:
Converts names to lowercase
Replaces spaces/invalid characters with hyphens
Appends numeric suffix if duplicates exist
Generated Names:
Slack Channels: firstname-lastname-private-channel[-N]
Drive Folders: firstname-lastname[-N]
Deduplication: Ensures unique Slack channels and Drive folders even if multiple students share the same name
Workflow Nodes
Form Trigger – Collects first name, last name, and email
Notion Query – Checks if student already exists
Code Node (Deduplication) – Sanitizes and ensures unique names
Slack Channel Creation – Creates private Slack channel
Slack Invite – Adds the student to the newly created channel
Notion Record Creation – Adds student info to the database
Drive Folder Creation – Creates student-specific folder
File Copy – Copies "Task 3.docx" into the new folder
Fixed Issues
Empty names → Corrected Code node references
Invalid Slack names → Added regex sanitization
Node reference errors → Fixed expression syntax
Duplicate names → Implemented counter suffix logic
Execution Steps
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
