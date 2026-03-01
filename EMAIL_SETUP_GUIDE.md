# Email Setup Guide for Hostel Management System

## Overview
The complaint submission feature uses EmailJS to send email notifications to the Hostel Head (manishdemoacc@gmail.com) when a student submits a complaint.

## Setting Up EmailJS

### Step 1: Create EmailJS Account
1. Go to [https://www.emailjs.com/](https://www.emailjs.com/)
2. Sign up for a free account
3. Verify your email address

### Step 2: Create Email Service
1. Go to the EmailJS Dashboard
2. Click on "Email Services"
3. Click "Add New Service"
4. Choose your email provider (Gmail, Outlook, etc.)
5. Follow the setup instructions
6. Note down your **Service ID**

### Step 3: Create Email Template
1. Go to "Email Templates"
2. Click "Create New Template"
3. Use this template structure:

```
Subject: New Complaint from {{student_name}}

Hello Hostel Head,

A new complaint has been submitted:

Student Details:
- Name: {{student_name}}
- Student ID: {{student_id}}
- Room: {{room_number}}, {{block_name}}
- Date: {{date}}

Complaint Type: {{complaint_type}}

Description:
{{description}}

Please address this issue at the earliest.

Best regards,
HostelHub Management System
```

4. Save the template and note down your **Template ID**

### Step 4: Get Your Public Key
1. Go to "Account" > "General"
2. Find your **Public Key**
3. Copy it

### Step 5: Update the Code
Open `/src/app/pages/Complaints.tsx` and update these lines:

```typescript
// Replace 'YOUR_PUBLIC_KEY' with your actual public key
emailjs.init('YOUR_PUBLIC_KEY');

// In the handleSubmit function, uncomment and update:
await emailjs.send('YOUR_SERVICE_ID', 'YOUR_TEMPLATE_ID', templateParams);
```

## Testing
1. Login to the application with demo credentials:
   - Email: student@hostel.com
   - Password: demo123

2. Navigate to the Complaints page
3. Fill in the complaint form
4. Submit and check the email at manishdemoacc@gmail.com

## Free Tier Limits
EmailJS free tier includes:
- 200 emails per month
- 2 email services
- 2 email templates

This should be sufficient for a college project demonstration.

## Alternative: Mock Implementation
For demonstration purposes, the current implementation simulates email sending. The complaint data is logged to the console. This allows you to showcase the feature without actual email setup.

## Security Note
Never commit your EmailJS credentials to a public repository. Consider using environment variables for production applications.
