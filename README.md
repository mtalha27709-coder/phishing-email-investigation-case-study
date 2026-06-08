# ✉️ Phishing Email Investigation — SOC Level 1 Case Study

## 🎯 Objective
This project demonstrates a SOC Analyst workflow to investigate a suspected phishing email by analyzing sender spoofing, malicious links, authentication failures, and extracting Indicators of Compromise (IOCs).

---

## 📌 Scenario
A user receives a suspicious email claiming to be from PayPal asking for urgent account verification.

The email contains:
- Fake sender domain
- Suspicious URL
- Urgency-based social engineering
- Potential credential harvesting attempt

---

## 🧩 Email Sample

**From:** support-paypal@security-check.com  
**To:** employee@company.com  
**Subject:** Urgent! Verify Your PayPal Account  
Your account has been limited.
Please verify immediately:
http://paypal-login-security-check.com


---

## 🔍 Analysis Steps

### 1. Email Header Analysis
- SPF Check: ❌ Fail  
- DKIM Check: ❌ Fail  
- Return Path indicates spoofing attempt  
- Suspicious originating IP detected  

---

### 2. URL Analysis
- Domain flagged as suspicious
- Checked using VirusTotal
- Low reputation / malicious indicators detected

---

### 3. Tools Used
- MXToolbox (SPF/DKIM Lookup)
- VirusTotal (URL Reputation Analysis)
- Manual Email Header Inspection

---

## 🧠 Indicators of Compromise (IOCs)

| Type | Value |
|------|------|
| IP Address | 185.220.101.1 |
| Domain | paypal-login-security-check.com |
| Sender | spoof@paypal.com |
| URL | http://paypal-login-security-check.com |

---

## 🚨 Findings

- Email impersonates PayPal using fake domain
- SPF and DKIM authentication failed
- URL identified as malicious
- Social engineering techniques used (urgency + fear)
- Likely phishing attempt for credential theft

---

## 🛡️ Recommendations

- Block malicious domains at firewall/email gateway
- Enable SPF, DKIM, and DMARC enforcement
- Educate users on phishing awareness
- Use email filtering and sandboxing
- Enable Multi-Factor Authentication (MFA)

---

## 🧾 Conclusion
This investigation confirms the email as a phishing attempt designed to steal user credentials. Proper SOC triage and analysis helped identify malicious indicators and prevent potential compromise.

---

## 💡 Skills Demonstrated
- SOC Alert Investigation
- Phishing Analysis
- Email Header Inspection
- IOC Extraction
- Threat Intelligence Basics
- Security Reporting

---

## 🚀 Author
Cybersecurity Learner | SOC Analyst in Progress
