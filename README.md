# Python Gmail API Email Automation

A Python-based email automation project built using the **Gmail API and OAuth 2.0**. This project automates personalized email delivery using recipient information maintained in CSV files.

## Project Overview

This framework allows users to send personalized emails to multiple recipients without manually composing individual messages.

It includes recipient management, dynamic name personalization, email preview, automated sending, execution logging, and duplicate-send prevention.

## Technologies Used

- Python
- Gmail API
- Google OAuth 2.0
- CSV
- REST API
- JSON

## Key Features

- **Gmail API Integration:** Sends emails through the Gmail API.
- **OAuth 2.0 Authentication:** Secure Google account authorization.
- **CSV Recipient Management:** Reads recipient email addresses and names from CSV files.
- **Dynamic Personalization:** Customizes email content using recipient names.
- **Email Preview:** Reviews messages before sending.
- **Bulk Email Automation:** Sends individual emails to multiple recipients.
- **Execution Logging:** Maintains sending status in `send_log.csv`.
- **Duplicate Prevention:** Avoids automatically resending previously handled recipients.
- **Error Handling:** Handles sending failures and retryable API errors.

## Project Structure

```text
├── send_emails.py
├── gmail.py
├── data.py
├── config.py
├── recipients.csv
├── subject.txt
├── body.txt
├── requirements.txt
└── .gitignore
```

## Setup Instructions

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/python-gmail-email-automation.git
cd python-gmail-email-automation
```

### 2. Create a Virtual Environment

```bash
python -m venv .venv
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure Gmail API

- Create a project in Google Cloud Console.
- Enable Gmail API.
- Configure OAuth consent screen.
- Create OAuth Desktop Client credentials.
- Download the credentials JSON file.
- Save it as `credentials.json` in the project root.

### 5. Configure Sender Details

Update `config.py` with your authorized Gmail account and sending configuration.

### 6. Configure Recipients

Update `recipients.csv`:

```csv
email,name
recipient1@example.com,User One
recipient2@example.com,User Two
```

### 7. Configure Email Content

Update `subject.txt` and `body.txt`.

Personalization example:

```text
Hello {{name}},

This is an automated email sent using Python Gmail API.

Regards,
Automation Team
```

## Execution

### Preview Emails

```bash
python send_emails.py
```

### Send a Test Email

```bash
python send_emails.py --test
```

### Send Emails

```bash
python send_emails.py --send
```

The sending operation requires explicit confirmation before execution.

## Execution Logging

The framework maintains a `send_log.csv` file to track recipient processing and sending statuses.

This helps prevent unintended duplicate emails during subsequent executions.

## Security Considerations

- Never commit `credentials.json`.
- Never commit `token.json`.
- Never expose OAuth tokens or personal email addresses.
- Use environment-specific configuration and secure credentials.
- Send emails only to recipients who have agreed to receive them.

## Future Enhancements

- HTML email templates.
- Email attachment support.
- Automated execution reports.
- Enhanced retry and recovery mechanisms.
- Integration with automated testing frameworks.
- Email delivery validation using a dedicated testing inbox service.

## Author

Python Automation Project

**Domain:** Test Automation | API Integration | Python Automation
