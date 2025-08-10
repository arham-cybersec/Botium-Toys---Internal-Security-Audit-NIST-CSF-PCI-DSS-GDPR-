# Botium-Toys---Internal-Security-Audit-NIST-CSF-PCI-DSS-GDPR-
Google Certification Security Audit Project

## 📌 Project Overview
This project is a **fictional internal IT security audit** conducted for Botium Toys, a U.S.-based toy retailer with expanding e-commerce operations.  
The goal was to assess the organization’s **security posture** against the **NIST Cybersecurity Framework**, **PCI DSS**, and **GDPR** requirements.

The audit included:
- Evaluating technical, administrative, and physical controls.
- Mapping controls to compliance best practices.
- Assessing risk levels for missing or insufficient controls.
- Providing actionable recommendations to close security gaps.

---

## 🎯 Scenario
Botium Toys operates a single physical location (office, storefront, warehouse) and an online store serving U.S. and EU customers.  
The IT manager initiated this audit due to:
- Increasing online traffic and global customers.
- Regulatory concerns (PCI DSS for payments, GDPR for EU data).
- Lack of documented controls and procedures.

---

## 🛠 Methodology
1. **Review Documentation**
   - Scope, goals, and risk assessment report from IT.
   - Asset inventory and current control descriptions.
   - Compliance requirements for PCI DSS and GDPR.

2. **Controls Assessment**
   - Evaluated administrative, technical, and physical controls using the NIST CSF Identify, Protect, Detect, Respond, and Recover functions.
   - Rated each control as **Yes/No** based on implementation evidence.

3. **Compliance Assessment**
   - Mapped practices to PCI DSS, GDPR, and SOC 2 controls.
   - Verified presence of required policies, procedures, and technical safeguards.

4. **Risk Scoring**
   - Assigned **Low, Medium, High** based on potential business impact.

5. **Recommendations**
   - Provided prioritized remediation steps with owners and timelines.

---

## 📊 Key Findings

### Controls Implemented vs Missing

<img width="1000" height="1000" alt="controls_status_pie png (COURSERA)" src="https://github.com/user-attachments/assets/246aa4da-50cd-4133-b4f6-4f919a0d5ed8" />

- **Yes:** Implemented controls (26.7%)
- **No:** Missing or insufficient controls (73.3%)

### Risk Levels of Gaps

<img width="1200" height="800" alt="risk_levels_bar png(COURSERA)" src="https://github.com/user-attachments/assets/9d64eff6-ae48-4422-9b52-5136e819436f" />

- **High:** 8  
- **Medium:** 17  
- **Low:** 5  

---

## 🚨 Top High-Risk Gaps
1. No **least privilege** or **separation of duties** controls.
2. No **encryption** for stored payment or PII data.
3. No **disaster recovery plan** or **backups**.
4. No **IDS/SIEM** for monitoring and alerts.
5. All employees have broad access to sensitive data.

---

## 🛡 Recommendations
- Implement **least privilege** access controls and separation of duties.
- Encrypt all payment and customer PII data (AES-256).
- Create and test a **disaster recovery plan** with regular backups.
- Deploy an **IDS** and a centralized **SIEM** solution.
- Restrict cardholder data access to **authorized personnel only**.
- Establish a **centralized password management system** and enforce NIST password standards.

---

## 📂 Repository Contents
- `Botium_Toys_Audit.xlsx` – Working audit checklist (controls & compliance).
- `Botium_Toys_Audit.pdf` – Polished final report for portfolio.
- `controls_status_pie.png` – Visual of implemented vs missing controls.
- `risk_levels_bar.png` – Visual of risk levels by gap count.

---

## 💡 Skills Demonstrated
- Risk Assessment & Gap Analysis
- NIST Cybersecurity Framework Mapping
- Compliance Evaluation (PCI DSS, GDPR, SOC 2)
- Security Controls Review (Administrative, Technical, Physical)
- Recommendations & Remediation Planning
- Report Writing & Data Visualization

---

## 📜 Disclaimer
This is a fictional project based on a provided case study.  
It is intended solely for **educational and portfolio purposes**.
