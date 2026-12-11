# Email Risk Analyzer

A Python rule-based phishing detection tool that scans emails for social engineering tactics, sensitive data requests, dangerous attachments, and suspicious URLs.

## Detection Rules & Scoring
Each email starts with a risk score of `0` and accumulates points based on triggered rules:
- **Urgent Language (+2 pts):** Flags high-pressure phrases like `"urgent"`, `"immediately"`, and `"account suspended"`.
- **Sensitive Data Requests (+3 pts):** Flags requests asking for passwords, OTPs, PINs, or bank/card details (while ignoring standard security reminders like *"never share your password"*).
- **Attachments (+1 to +3 pts):** Flags any attachment (`+1`) and heavily penalizes executable or archive files like `.exe` or `.zip` (`+3`).
- **URL Extraction & Inspection (+3 pts each):** Uses regular expressions (`re`) to extract all HTTP/HTTPS links and flags:
  - URL shorteners (`bit.ly`, `tinyurl.com`, etc.)
  - Links pointing directly to raw IP addresses (e.g., `http://192.168.45.12/login`)
  - Lookalike brand domains using character substitution (e.g., `paypa1`, `amaz0n`, `micr0soft`)

**Risk Classification:**
- **Low:** Score 0–1
- **Medium:** Score 2–4 (or score ≥ 5 with fewer than 2 distinct indicators)
- **High:** Score ≥ 5 with **at least 2** distinct warning reasons

## How to Run
1. Ensure Python 3 is installed and both `email_analyzer.py` and `sample_emails.csv` are in the same folder.
2. Run the script:
   ```bash
   python email_analyzer.py
