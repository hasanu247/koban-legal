---
layout: default
title: Koban Privacy Policy
permalink: /privacy-policy
---

# Privacy Policy for Koban

**Effective date:** November 9, 2026

Koban ("the app") is a personal money app made by **Yugen Tech** ("we", "us", "our"). It helps you track what you spend and earn, split bills, and keep track of money you owe or are owed, by typing or by voice. This Privacy Policy explains what information Koban collects, how we use it, who we share it with, and the choices you have, including how to delete your account and data.

If you have any questions, contact us at **yugentech.kazuki@gmail.com**.

---

## 1. Information We Collect

### 1.1 Account information
To use Koban you create an account, either with an email address and password or by signing in with Google. We receive and store:

- Your email address
- Your name (the name you enter, or the name on your Google account)
- Your Google profile photo, if you sign in with Google
- A unique account ID assigned by Firebase Authentication

We do not see or store your password. Passwords are handled by Google Firebase Authentication. Your profile photo, whether from Google or one you choose, is stored **only on your device** and is not uploaded to our servers.

### 1.2 Financial records you enter
Koban stores the information **you choose to enter**, including:

- **Spending and income:** amounts, currency, categories, notes and dates
- **Debts:** money you lent or borrowed, and who it was with
- **Split bills:** shared expenses, who paid and each person's share
- **Gestures:** gifts or favors involving other people
- **Settled records:** debts and splits you have marked as settled

This data is stored on your device and backed up to your account in the cloud so you can restore it and use it across devices.

**Koban does not connect to your bank, cards or UPI apps, and does not read your SMS messages.** Everything in Koban is entered by you.

### 1.3 Information about other people
When you split bills or record debts, you may enter the **names of other people** (such as friends or family). This information is stored in your account so the app works correctly. It is only visible to you. Please only enter information about others that you have a right to share. Koban does not access your phone's contacts.

### 1.4 Voice recordings
If you use voice input, Koban asks for **microphone permission** and records audio only while you are actively speaking to the app. Then:

- The recording is sent to our server and passed to **Soniox**, a speech-to-text provider, to turn it into text. The text may also be processed by **Google's Gemini API** to understand it.
- The audio and transcript are **deleted from Soniox** as soon as transcription is finished.
- Temporary audio files on your device are deleted after use.
- **We do not keep your voice recordings.**

You can always type instead of speaking. Microphone access can be turned off at any time in your device settings.

### 1.5 AI assistant
Koban's AI assistant can log entries, answer questions about your money and write settle-up messages. To do this, our server sends the relevant information to **Google's Gemini API**. This can include:

- What you typed or said
- The relevant financial records, such as amounts, categories, dates and the names of people involved, needed to answer your question or write a message

If you use read-aloud on Koban Pro, the assistant's reply is sent to Google's Gemini API to generate speech audio.

AI-generated answers may sometimes be inaccurate. Please check important figures yourself.

### 1.6 Plan and usage information
To manage free and Pro plans, our server stores:

- Your plan status (Basic or Pro) and when Pro ends
- A daily count of assistant use and free saves, used to enforce daily limits
- A link between your account and your Google Play purchase token, so a purchase can't be used by another account

### 1.7 Purchases
Koban offers an optional **Koban Pro** subscription and may offer optional one-time tips. Payments are processed entirely by **Google Play**. We do not receive or store your card or UPI details. We receive only what's needed to confirm your purchase, such as the product, purchase status, renewal and cancellation updates from Google Play.

### 1.8 Server logs
Like most online services, our servers keep technical logs to run and fix the service. For AI features, these logs may include parts of a request, such as your question, the assistant's reply or a settle-up message's details. Logs are kept in Google Cloud Logging, are only used for debugging and preventing abuse, and are automatically deleted according to Google Cloud's log retention periods.

### 1.9 Notifications
If you allow notifications, Koban schedules reminders **locally on your device**. Reminder settings stay on your device.

### 1.10 Information we do NOT collect
- We do **not** show ads or use advertising IDs.
- We do **not** use third-party analytics or tracking tools.
- We do **not** access your bank accounts, SMS, contacts, location, camera or files.
- We do **not** sell your personal or financial information.

---

## 2. How We Use Your Information

We use your information only to:

- Create and manage your account and sign you in
- Save, back up and sync your records across your devices
- Turn your voice into entries and understand what you type
- Answer your questions and write messages with the AI assistant
- Read replies aloud (Koban Pro)
- Manage your plan, enforce daily limits and process purchases
- Send reminders you have turned on
- Respond to your support requests
- Keep the service secure, fix problems and prevent abuse

We do **not** use your financial data for advertising, and we do not use it to train AI models.

---

## 3. How Your Information Is Shared

We share information only with service providers needed to run Koban:

| Provider | Purpose | Data involved |
|---|---|---|
| **Google Firebase** (Authentication, Cloud Firestore, Cloud Functions, Cloud Logging) | Sign-in, cloud backup, server features, logs | Account info, financial records, plan and usage data |
| **Google Gemini API** | AI assistant, settle-up messages, read-aloud voice, understanding voice input | Your requests and the related records |
| **Soniox** | Speech-to-text for voice input | Your voice recordings (deleted after transcription) |
| **Google Play Billing** | Subscriptions and tips | Purchase information |

These providers process data under their own privacy policies, including the [Google Privacy Policy](https://policies.google.com/privacy), [Firebase privacy information](https://firebase.google.com/support/privacy) and the [Soniox Privacy Policy](https://soniox.com/privacy).

**Sharing settle-up messages:** if you share a settle-up message with someone (for example, through WhatsApp), you choose what to send and who to send it to. That message is then handled by the app you share it with.

We may also disclose information if required by law, or to protect the rights, safety or property of Yugen Tech, our users or others.

We do **not** sell, rent or trade your personal information.

---

## 4. Data Storage and Security

- Your records are stored on your device and in Google Cloud Firestore. Our server functions run in Google Cloud, including in India (Mumbai).
- Data is sent over encrypted connections (HTTPS).
- Security rules ensure that **only you** can read and write your own cloud records. Plan and usage data can only be changed by our server.
- Koban turns off Android's automatic app backup, so your data is backed up only to your own Koban account.

No method of storage or transmission is 100% secure, but we take reasonable steps to protect your information.

---

## 5. Data Retention

- **Account and records:** kept as long as your account exists.
- **Voice recordings:** not kept. They are deleted from Soniox after transcription.
- **Daily usage counts:** used only to enforce limits.
- **Server logs:** deleted automatically according to Google Cloud's retention periods.

When you delete your account (see Section 6), we delete your data as described there.

---

## 6. Deleting Your Account and Data

You can ask us to delete your Koban account and all associated data at any time.

### How to request deletion
Step-by-step instructions are also on our [Delete your account and data]({{ "/delete-account" | relative_url }}) page.

Send an email to **yugentech.kazuki@gmail.com** with:

- **Subject:** `Account Deletion Request - Koban`
- **The email address** linked to your Koban account
- *(Optional)* Whether you want to delete your **entire account**, or only **certain data** (for example, only your split bills or debts) while keeping your account

Please send the request from the email address linked to your account, so we can confirm it is you. If you use a different address, we may ask you to verify your identity.

### What gets deleted
When we process a full account deletion, we permanently delete:

- Your account (email, name and account ID) from Firebase Authentication
- All of your cloud records: spending and income, debts, split bills, gestures, people and settled records
- Your plan, usage and purchase-link records

### Timeline
We will confirm we received your request and complete the deletion within **30 days**. Deleted data cannot be recovered.

### Things to know
- **Export first if you want a copy.** Koban can export your entries as a CSV file. Do this before requesting deletion if you want to keep your records.
- **Data on your device:** data stored on your phone, including profile photos, is removed when you uninstall Koban or clear its data in your device settings.
- **Subscriptions:** deleting your account does **not** cancel a Koban Pro subscription. Please cancel it in the **Google Play Store** (Profile → Payments & subscriptions → Subscriptions) to avoid further charges.
- **Legal records:** we may keep limited information if required by law (for example, purchase records kept by Google Play).

---

## 7. Your Rights

Depending on where you live (including under India's Digital Personal Data Protection Act, 2023, or the GDPR), you may have the right to:

- Access the personal data we hold about you
- Correct inaccurate data (you can edit your name and records in the app)
- Delete your data (see Section 6)
- Get a copy of your data (you can also use the CSV export in the app)
- Withdraw consent or object to certain processing
- Raise a complaint with your local data protection authority

To exercise any of these rights, email **yugentech.kazuki@gmail.com**.

---

## 8. Children's Privacy

Koban is not directed at children under 13 (or the minimum age required in your country). We do not knowingly collect personal information from children. If you believe a child has given us personal information, contact us and we will delete it.

---

## 9. International Data Transfers

Our service providers may process and store your data on servers outside your country. By using Koban, you understand that your information may be transferred to and processed in other countries, which may have different data protection laws.

---

## 10. Changes to This Policy

We may update this Privacy Policy from time to time. When we do, we will update the "Effective date" at the top. If the changes are significant, we will let you know in the app or by email.

---

## 11. Contact Us

**Yugen Tech**
Email: **yugentech.kazuki@gmail.com**
