# sheets-to-gmail-notification
A simple and efficient Make.com automation blueprint that watches a Google Sheet for new rows and instantly dispatches a customized email notification via Gmail.
# Google Sheets to Gmail Notification Automation

This repository houses a Make.com (formerly Integromat) scenario blueprint that bridges Google Sheets data inputs with instant Gmail email notifications.

## 🚀 How It Works
1. **Trigger (Google Sheets - Watch New Rows):** Monitors a selected spreadsheet on a polling schedule to detect when a new row is appended.
2. **Action (Gmail - Send an email):** Extracts the text parameters from the new spreadsheet row and maps them into an email format to automatically dispatch alert logs, data updates, or user confirmations.

## 📦 What's Included
* `/blueprints/sheets-to-gmail-notification.json`: The complete exported Make.com scenario blueprint file.

## 🔧 Setup Instructions
1. Open your **Make.com** dashboard.
2. Create a new scenario, click the three dots (`...`) located on the bottom navigation panel, and click **Import Blueprint**.
3. Upload the `.json` blueprint file from this repository.
4. Establish your connections:
   * **Google Sheets Module:** Connect your Google account and pick your targeted spreadsheet and sheet tab.
   * **Gmail Module:** Authorize your email account and map the spreadsheet variables into the dynamic fields (Recipient Email, Subject line, and Email Body text).
5. Save your progress and flip the main scheduling toggle switch to **ON**.
