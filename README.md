📧 Email Intelligence System

AI-powered email summaries on your phone, with deadlines added to your calendar automatically.
An n8n automation (locally hosted) that reads every new Gmail email, summarizes it with an AI model, and delivers the result as a Google Calendar alert. Emails with a deadline also get a "Due" event on the right date, and every email is logged to a Google Sheet.

**Project Status:** Developed during my 1st Year of B.Tech (Engineering).
1. **Workflow in n8n** - The full workflow: Gmail Trigger → Edit Fields → Groq AI → Parse & Validate → Calendar, Google Sheet and deadline check.

<img width="1550" height="823" alt="image" src="https://github.com/user-attachments/assets/594d1ca4-f958-4f6a-9711-0f35548a0034" />

2. **Phone alert** - Each email becomes a calendar event: priority, category and subject in the title, with the summary inside.
<img width="250" alt="image" src="https://github.com/user-attachments/assets/cc7f78bd-e5a1-44e2-a5a0-5887b579827a" />

3. **Deadline event**- If an email has a deadline, a second event is added on that date, with reminders the day before and on the day.
<img width="250" alt="image" src="https://github.com/user-attachments/assets/5556c5b4-4775-420f-8e06-978dd9051632" />

4. **Google Sheet log** - all the data from email is logged to google sheets
<img width="1734" height="742" alt="image" src="https://github.com/user-attachments/assets/6596878a-b774-4765-8c4f-b4f743760d1e" />

🛠️ **Tech stack** :

n8n · Groq API · Gmail · Google Calendar · Google Sheets · JavaScript

✨ **What it does**

*Checks your Gmail inbox every minute

*Summarizes each email: a one-line TL;DR plus every key point

*Classifies it as Assignment, Action Required or Information, with High, Medium or Low priority

*Creates a Google Calendar event so an alert pops up on your phone

*Adds a 📌 Due event on the deadline date, with reminders the day before and on the day

*Logs every email to a Google Sheet for searching and filtering

*Never breaks on a bad AI answer: the reply is validated, and safe defaults are used if needed

🎨 Priority colors

🔴 High · 🟡 Medium · 🟢 Low

⚙️ **How it works**

Gmail Trigger → Edit Fields → Groq AI → Parse & Validate ─┬─► Calendar alert
                                                           ├─► Google Sheet log
                                                           └─► Deadline? → Calendar due event
                                                           
**Step	What happens** :

*Gmail Trigger	Picks up each new email in your inbox

*Edit Fields	Cleans the text: removes quoted replies and long tracking links

*Groq AI	The model openai/gpt-oss-20b returns the summary, category, priority and deadline as JSON (prompt in prompts/system-prompt.md)

*Parse & Validate	JavaScript that checks the AI's answer and falls back to safe defaults if it is wrong

*Calendar alert	Creates the short event that alerts your phone

*Google Sheet	Adds one row per email

*Deadline check	Only emails with a valid upcoming deadline continue

*Due event	Creates the event on the deadline date with reminders

🚀 **Setup** : 

*n8n (run it with npx n8n)

*A free Groq API key

*A Google account with the Gmail, Calendar and Sheets APIs enabled (see n8n's Google guide)

*The Google Calendar app on your phone, with notifications on

**Steps** :

*Create a Google Sheet with these headers in row 1:

*Received | From | Subject | Category | Priority | Why this priority | Deadline | Action item | Summary | Status

*In n8n, choose Import from File and select workflow/email-intelligence.json.

*Add your credentials: Gmail, Google Calendar, Google Sheets, and a Header Auth credential for Groq (name Authorization, value Bearer YOUR_GROQ_KEY).

*Pick your Sheet and your calendar in the Sheets and Calendar nodes.

*Set your timezone in the workflow settings.

*Publish the workflow and send yourself a test email.

⚠️ **Limitations** :

*Runs only while n8n is running (locally hosted)

*Does not read attachments such as PDFs

*Deadlines are dates only, so the due event is placed at 9:00 AM

*Alerts arrive in a few minutes, not instantly


