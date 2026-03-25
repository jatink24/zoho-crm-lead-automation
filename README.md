# Zoho CRM Lead Automation using n8n

## 📌 Overview

This project automates lead creation in Zoho CRM by reading data from an Excel file using n8n.

---

## ⚙️ Workflow Steps

1. Read Excel file
2. Validate required fields (First Name, Last Name, Email)
3. Filter valid and invalid records
4. Create leads in Zoho CRM
5. Log success and failure records

---

## 📁 Files Included

* Zoho CRM Automation.json → n8n workflow export
* sample_zoho_leads.xlsx → test dataset (50 rows)
* screenshots → execution proof

---

## 🚀 Setup Instructions

1. Install n8n
2. Import `Zoho CRM Automation.json`
3. Configure Zoho OAuth2 credentials:

   * Client ID
   * Client Secret
4. Upload Excel file
5. Run workflow

---

## 🔐 Authentication

OAuth2 is used for Zoho CRM API.
Access tokens expire periodically and are automatically refreshed by n8n.

---

## ⚠️ API Rate Limits

Zoho CRM allows ~100 API calls/minute depending on plan.
A delay node is added to prevent hitting limits.

---

## ✅ Error Handling

* Invalid rows are skipped
* Errors are logged
* Workflow continues on failure

---

## 📊 Sample Output

SUCCESS: [john.doe@example.com](mailto:john.doe@example.com) lead created
SUCCESS: [jane.smith@example.com](mailto:jane.smith@example.com) lead created
ERROR: Missing email in row 12
ERROR: Invalid email format

---

## 📸 Proof of Execution

Screenshots included:

* Zoho CRM leads created (5+)
* n8n workflow execution
* Logs output

---

## 🎯 Features

* Data validation
* Error handling
* Logging
* Rate limiting
* Scalable automation

---

## 📦 Tech Stack

* n8n
* Zoho CRM API
* Excel (input data)

---
