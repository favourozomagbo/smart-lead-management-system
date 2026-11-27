# Smart Lead Management System

## Project Overview

The Smart Lead Management System is an automated lead capture, notification, and follow-up solution built using Make.com, Google Sheets, Gmail, and Telegram.

The system helps businesses manage customer enquiries, respond to potential customers automatically, receive instant notifications, and maintain organised lead records.

## Problem Statement

Managing customer enquiries manually can be time-consuming and may result in delayed responses, missed leads, and inconsistent follow-ups.

This project addresses these challenges by automating the lead management process, from capturing new enquiries to sending acknowledgement emails and follow-up messages.

## Project Objectives

- Automate the collection of customer enquiries.
- Send automatic acknowledgement emails to new leads.
- Notify administrators when new enquiries arrive.
- Store and organise customer information.
- Automate follow-up emails to potential customers.
- Track lead communication and follow-up status.

## Tools and Technologies

- **Make.com:** Workflow automation and integration.
- **Google Forms:** Customer enquiry collection.
- **Google Sheets:** Lead database and record management.
- **Gmail:** Automated acknowledgement and follow-up emails.
- **Telegram Bot:** Instant lead notifications.

## Key Features

- Automated lead capture.
- Instant Telegram notifications.
- Automated acknowledgement emails.
- Scheduled follow-up emails.
- Google Sheets database integration.
- Automatic lead status updates.
- Email validation using workflow filters.

## Workflow Architecture

### Workflow 1: New Lead Automation

**Trigger:** Google Sheets - Watch New Rows (Every 15 Minutes).

Process:
1. Detects new customer enquiries in Google Sheets.
2. Sends an acknowledgement email through Gmail.
3. Sends a new lead notification through Telegram.
4. Updates the corresponding lead record in Google Sheets.

### Workflow 2: Automated Lead Follow-up

**Trigger:** Scheduled execution (Daily at 9:00 AM).

Process:
1. Searches Google Sheets for lead records requiring follow-up.
2. Applies a filter to check for valid email addresses.
3. Sends automated follow-up emails through Gmail.
4. Updates the lead record after the email is sent.

## Screenshots

### 1. New Lead Automation Workflow

![New Lead Automation](screenshots/01-new-lead-workflow.png)

### 2. Automated Follow-up Workflow

![Follow-up Workflow](screenshots/02-follow-up-workflow.png)

### 3. Google Sheets Lead Database

![Lead Database](screenshots/03-google-sheets-database.png)

### 4. Telegram New Lead Notification

![Telegram Notification](screenshots/04-telegram-notification.png)

### 5. Automated Acknowledgement Email

![Acknowledgement Email](screenshots/05-acknowledgement-email.png)

### 6. Automated Follow-up Email

![Follow-up Email](screenshots/06-follow-up-email.png)

## Business Benefits

- Reduces repetitive administrative tasks.
- Improves response time to customer enquiries.
- Helps businesses maintain organised customer records.
- Reduces the likelihood of missed follow-ups.
- Improves communication with potential customers.

## Future Improvements

- AI-powered lead qualification.
- WhatsApp notification integration.
- Lead conversion analytics dashboard.
- More advanced follow-up scheduling.
- Automated lead prioritisation.

## Conclusion

This project demonstrates how workflow automation can improve customer relationship management by connecting multiple applications into a coordinated system.

Through Make.com, Google Sheets, Gmail, and Telegram, businesses can manage customer enquiries more efficiently while reducing manual administrative work.

**Project Category:** AI & Business Process Automation

**Built with:** Make.com, Google Forms, Google Sheets, Gmail, and Telegram.
