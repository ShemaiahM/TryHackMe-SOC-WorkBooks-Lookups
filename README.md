# TryHackMe-SOC-WorkBooks-Lookups

# TryHackMe SOC Workbooks Write-up

## Objective
**SOC Workbook Practice**

## Tools Used
* TryHackMe
* Browser

---

## Task: Create SOC Workbook for Email Analysis (with Script/Binary Attachment)

<img width="407" height="442" alt="image" src="https://github.com/user-attachments/assets/6316dfbb-37e9-4017-9317-6e94cf2629ed" /><img width="422" height="442" alt="image" src="https://github.com/user-attachments/assets/628e04b0-dbdf-486e-8ac5-c3498c3f9907" />



### 1. Initial Assessment
* **Assign:** Assign the alert to myself.
* **Enrich:** Use the identity inventory to obtain context regarding the email recipients.

### 2. Email Investigation
* **Analyse:** Investigate the email using an EML analyser.
* **Evaluate:** Analyse the content and the reputation of the sender's domain.

### 3. Attachment Analysis
* **Analyse:** Use a sandbox for binaries and manual code review for scripts.
* **Determine:** Is the attachment malicious, or is the email unexpected for the recipients’ roles?

#### If NO (Safe/Expected):
* Write a short alert comment explaining the reasoning behind the verdict that the email is safe and expected.

#### If YES (Malicious):
1.  **Gather:** Collect triage evidence, including the sandbox report, EML analyser results, and other attack indicators.
2.  **Report:** Write an alert report for the L2 SOC Analyst explaining the findings and attach the triage evidence to the report. 

---

## Lessons Learnt

* Correct path to triage and escalation.
* Identify common attack vectors.
* Importance of SOC Workbooks.

### Stages of Investigation (SOC Workbook for Email, Web, and Corporate VPN Login):
1.  **Enrichment:** Use threat intelligence and Active Directory (AD) to gather information about the affected user (name, device, admin role(s), and location).
2.  **Investigation:** Garner collected data from SIEM logs and decide if the alert is a True Positive or False Positive.
3.  **Escalation:** Alert L2 of the incident and communicate the login details with the user.

* **Network Diagrams:** Used to simplify and help L1 understand the layout of the network, its subnets, and their connections.
* **Source of Identities:** AD (Active Directory), SSO (Single Sign-On) like Google Workspace and Okta (cloud alternatives to AD). HR systems like Bamboo or HiBob (in-house, i.e., employees only) to search identities of users/employees. Excel can also be used.
* **Asset Inventory:** Used to keep logs of assets such as computers, servers, and even employees. AD, SIEM, or EDR tools like CrowdStrike, Splunk, or Elastic are used to collect data on monitored hosts/systems. MDM solutions like MS Intune or Jamf are used to manage and list assets. Excel sheets are also utilised for identity inventory. 

---

## Conclusion

This module has been enlightening, providing insight into the depth and structure of an investigation for the L1 SOC Analyst. It covers the structure for the remediation and escalation of incidents, alerts, and threats.

The identity and asset inventory, AD, SSO cloud-based sources of identities, and MDM solutions (such as MS Intune) can be used so the SOC L1 can gather information on the user, service, and asset (subnets, devices, etc.) being accessed—by whom, when, and why a user or threat actor wants access to these networks, IPs, and subnets. Network diagrams are used to present existing locations, subnets, and their connections.

The logic of thoroughness is essential to rule out false positives and to further mitigate threats and alerts. Workbooks are designed to support the L1 analyst and improve the efficiency of remediation and the mitigation of threats/alerts. There are also specific routes that should be taken when investigating an alert: Enrichment, Investigation, and lastly, Escalation.
