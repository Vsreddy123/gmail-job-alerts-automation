# Gmail Job Alerts Automation
## n8n Workflow Documentation

**Project:** Automated Job Alert Collection and Notification System  
**Platform:** n8n  
**Status:** Published  
**Last updated:** December 26, 2026

---

## 1. Project Overview

The Gmail Job Alerts Automation is designed to collect job opportunities received through Gmail, extract relevant job information, evaluate opportunities using Google's Gemini AI, identify duplicate listings, store new jobs in Google Sheets, and send Telegram notifications.

The primary objective is to reduce manual job searching and help identify opportunities relevant to an entry-level IT graduate.

## 2. Objectives

- Automatically monitor Gmail for incoming job alert emails.
- Extract job information from email content.
- Exclude internship opportunities.
- Use Gemini AI to evaluate job relevance and eligibility.
- Prevent duplicate job entries.
- Store relevant job information in Google Sheets.
- Send Telegram notifications when new jobs are discovered.

## 3. Technology Stack

| Technology | Purpose |
|---|---|
| n8n | Workflow automation |
| Gmail | Receive job alert emails |
| Google Gemini API | AI-powered job analysis |
| Google Sheets | Job database and duplicate checking |
| Telegram Bot API | Job notifications |
| JavaScript | Data extraction and transformation |

## 4. Workflow Architecture

The workflow follows this sequence:

**Gmail Trigger → Email Processing → Job Extraction → Internship Exclusion → Gemini Analysis → Relevance Filtering → Duplicate Detection → Google Sheets → Telegram Notification**

### Node responsibilities

**1. Gmail Alerts**
- Monitors Gmail for incoming messages.
- Event: Message Received.
- Polling interval: Every 5 minutes.
- Maximum emails per poll: 10.
- Gmail label filter: `Job Alerts`.

**2. Email Processing and Job Extraction**
- Retrieves and processes email content.
- Extracts individual job listings.
- Converts extracted information into structured job records.

**3. Internship Exclusion**
- Filters out internship opportunities.
- Passes the remaining job listings to the analysis stage.

**4. Gemini AI Analysis**
- Sends job information to the Gemini API.
- Evaluates job relevance based on the candidate's background.
- Assesses experience requirements and eligibility.
- Generates a match score and recommendation.

**5. Parse Analysis**
- Extracts the structured JSON response from Gemini.
- Converts AI-generated analysis into usable workflow fields.
- Preserves the original job information for subsequent processing.

**6. Filter Relevant Jobs**
- Checks the `relevant` field returned by Gemini.
- Only relevant job listings continue through the workflow.

**7. Check Duplicate**
- Uses Google Sheets' Get Row(s) operation.
- Searches the `Job URL` column.
- Compares the stored URL with the incoming `job_url`.
- Uses an exact URL match to identify existing listings.

**8. Merge Duplicate Check**
- Combines the job information with the duplicate-check result.
- Preserves the information needed for the next decision.

**9. Is New Job**
- Checks whether `row_number` is empty.
- True: The job is considered new.
- False: The job already exists and is not appended again.

**10. Append Row in Sheet**
- Adds new job records to Google Sheets.
- Stores job information and AI-generated evaluation results.

**11. Telegram Notification**
- Sends a notification after a new job has been successfully appended.
- Existing jobs do not trigger notifications.

## 5. Job Information Stored

The workflow uses the following job information in its Google Sheets and notification process:

| Field | Description |
|---|---|
| Job Title | Position name |
| Company | Hiring organization |
| Location | Job location |
| Salary | Published salary, if available |
| Match Score | Gemini-generated score out of 100 |
| Eligibility | AI-generated eligibility assessment |
| Recommendation | AI-generated application recommendation |
| Job URL | Job application or listing link |

## 6. Duplicate Detection Logic

Duplicate detection is implemented using Google Sheets.

The workflow searches for an existing record using:

- Search column: `Job URL`
- Search value: `{{ $json.job_url }}`
- Operation: Get Row(s)

The next IF node evaluates:

`{{ $json.row_number }}`

| Condition | Result | Action |
|---|---|---|
| Row number is empty | True | Append new job |
| Row number exists | False | Skip insertion |

This prevents the same job listing from being repeatedly added when the same email is processed again.

**Testing result:** When the same seven previously stored jobs were processed again, all seven followed the duplicate branch. No new rows were inserted.

## 7. Telegram Notification

Telegram is integrated using a Telegram bot.

The notification includes:

- Job title
- Company
- Location
- Salary
- Match score
- Eligibility
- Recommendation
- Application URL

Notifications are connected after the Google Sheets append operation. Therefore, the workflow is designed to notify only when a new job is inserted.

## 8. Testing and Validation

The following tests were performed:

| Test | Result |
|---|---|
| Gmail trigger configuration | Successful |
| Gmail label filtering | Configured |
| Job extraction | Successful |
| Internship exclusion | Successful |
| Gemini job analysis | Successful |
| Relevant-job filtering | Successful |
| Google Sheets duplicate checking | Successful |
| Duplicate detection for seven existing jobs | Successful |
| Google Sheets insertion | Configured |
| Telegram connection | Successful |
| Telegram message formatting | Tested |
| Workflow publishing | Successful |

### Telegram testing

A temporary connection from the duplicate branch was used to test Telegram notifications for existing records. Seven test notifications were received successfully.

The temporary connection was subsequently removed. The permanent Telegram connection remains after the Google Sheets append node.

## 9. Deployment and Execution

The workflow has been published in n8n.

Current configuration:
- Execution frequency: Every 5 minutes.
- Gmail label: `Job Alerts`.
- Maximum emails per polling cycle: 10.
- Workflow status: Online.

**Important deployment requirement:** n8n is running locally through Docker on a MacBook Air with Apple Silicon. The Docker container and n8n service must remain running for scheduled Gmail polling to continue.

## 10. Limitations and Pending Improvements

The following items remain to be addressed:

1. Perform a complete production test using a genuinely new incoming job alert email.
2. Verify that the complete automatic process works from Gmail reception through Telegram notification.
3. Review Gemini's eligibility and recommendation mapping for consistency.
4. Configure an error notification workflow to identify failed executions.
5. Consider enabling time-saved tracking in n8n.

These are improvements and verification tasks; they do not mean the published workflow needs to be rebuilt.

## 11. Expected Outcome

Once fully verified in production, the automation will:

1. Monitor Gmail automatically.
2. Identify incoming job alerts.
3. Extract individual job opportunities.
4. Remove internship listings.
5. Evaluate jobs using Gemini AI.
6. Filter relevant opportunities.
7. Detect previously stored jobs.
8. Save only new opportunities.
9. Notify the candidate through Telegram.

## 12. Conclusion

The Gmail Job Alerts Automation establishes an automated job discovery and filtering pipeline using n8n, Gemini AI, Google Sheets, and Telegram.

It reduces repetitive manual work, maintains a structured job database, and provides timely notifications about newly identified opportunities.

The workflow has been published, and its core components have been tested. A complete production run with a genuinely new incoming job alert remains the final validation step.
