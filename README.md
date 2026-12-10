<div align="center">

# Chitransh Mall

**Salesforce Developer · Admin & Sales Cloud Builder**  
*Lucknow, India*

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Chitransh_Mall-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/chitranshmall)
[![Trailblazer](https://img.shields.io/badge/Trailblazer-Explorer_%C2%B7_26_Badges-0176D3?style=for-the-badge&logo=salesforce&logoColor=white)](https://www.salesforce.com/trailblazer/chitransh6827)
![Status](https://img.shields.io/badge/Open_to_Work-Salesforce_Dev_%7C_Admin-2EA043?style=for-the-badge)

</div>

---

### About Me

Computer Science graduate (**B.Tech CSE, 8.16 CGPA**) building hands-on Salesforce solutions since November 2025 under the mentorship of a former Salesforce developer. I focus on **declarative-first architecture**, **private-by-default security models**, and **bulk-safe Apex & integration patterns**—turning complex business requirements into clean, maintainable org designs.

| Focus Area | Trailhead Progress | Education | Currently Learning |
| :--- | :--- | :--- | :--- |
| Sales Cloud · Flows · Apex · Security | **Explorer** · 4,000+ pts · 26 Badges | B.Tech CSE (Nov 2025 · 8.16/10) | Lightning Web Components (LWC) & REST API |

---

### Featured Projects

| Project | Status | Summary | Core Stack |
| :--- | :---: | :--- | :--- |
| **[Employee Management System (EMS)](https://github.com/Chitransh6827/salesforce-ems-leave-accounting-portfolio)** | ![Live](https://img.shields.io/badge/Public_Repo-2EA043?style=flat-square) | Permission-gated HR & leave accounting prototype with policy validation, 8 automated Flows, and an immutable ledger across 11 custom objects. | `Flows` `Security` `Custom Objects` `Data Loader` |
| **[Salesforce XML Account Importer](https://github.com/Chitransh6827/salesforce-xml-account-importer)** | ![Live](https://img.shields.io/badge/Public_Repo-2EA043?style=flat-square) | Visualforce + Apex utility implementing multiple XML parsing approaches (`DOM.Document` / `DOM.XmlNode`) to bulk-insert standard `Account` records, with sample payloads. | `Apex` `Visualforce` `XML` `Bulk DML` |
| **[Salesforce Indian Pincode Lookup](https://github.com/Chitransh6827/salesforce-indian-pincode-lookup)** | ![Live](https://img.shields.io/badge/Public_Repo-2EA043?style=flat-square) | Visualforce + Apex REST callout integration querying the India Post API (`api.postalpincode.in`) and parsing JSON responses via `System.JSONParser` to dynamically render post office locations. | `Apex` `Visualforce` `REST API` `JSON` |
| **TerraBuild Equipment — Sales Cloud Capstone** <!-- TODO: Add repo link once published --> | ![Upcoming](https://img.shields.io/badge/Upcoming_%C2%B7_In_Build-D97706?style=flat-square) | Full-lifecycle Sales Cloud & SAP integration architecture for heavy construction machinery (sales, rentals, service) mapped across 34 requirements. | `Sales Cloud` `Apex` `Platform Events` `Bulk API v2` |

#### Architecture Deep-Dives

<details>
<summary><b>TerraBuild Equipment — Sales Cloud Capstone (Upcoming · Org Build Nearly Complete)</b></summary>

<br/>

- **Requirements & Design:** Mapped all **34 business requirements** using a requirement-ID traceability matrix across a six-part solution design.
- **Data Model:** Built on **12 standard Sales Cloud objects**, kept lean with only **4 custom objects** (`Demo Request`, `Opportunity Competitor`, `Competitor Master`, `Rental Reservation`) and **3 Opportunity record types**.
- **Security & Isolation:** Protected margin data and isolated dealer records using private Org-Wide Defaults, sharing rules, permission sets, and field-level security across **9 user types**—verified via **10 "login as" test cases**.
- **Automation vs. Code:** Solved **12 of 16** automation requirements declaratively (Flows, validation rules, approval processes) and **4 in Apex** (rental overlap checks, delete protection, SAP callouts), all engineered for **2,000-record bulk loads**.
- **SAP Integration & Data Strategy:** Designed credit checks, sales orders, and nightly invoice sync using **Named Credentials**, **Platform Events**, **Queueable Apex**, **Bulk API v2**, and retry logging—intentionally keeping **52 million yearly telematics rows** off-platform.
- **Quality & Migration:** Authored a **16-case test plan** (bulk, approvals, security) and a migration strategy for **15,000 accounts** and **25,000 machines**.

</details>

<details>
<summary><b>Employee Management System (EMS) — Leave Accounting Portfolio</b></summary>

<br/>

- **Repository:** [Chitransh6827/salesforce-ems-leave-accounting-portfolio](https://github.com/Chitransh6827/salesforce-ems-leave-accounting-portfolio)
- **Data Model:** **11 custom objects** (`Employee`, `Department`, `Leave Request`, `Leave Balance`, `Attendance`, `Payroll`, and supporting objects) structured with lookup relationships.
- **Automation:** **8 Flows** handling leave balance tracking, automatic approver assignment, balance deduction on approval, and absence marking.
- **Policy & Access Control:** Validation rules blocking invalid leave requests, backed by private Org-Wide Defaults and **3 permission sets** (`HR Admin`, `Department Manager`, `Employee`).
- **Data & Reporting:** Loaded **100+ sample records** via Data Loader, built HR reports, and resolved Flow edge cases discovered during testing *(dashboard in progress)*.

</details>

---

### Technical Toolkit

<p>
  <img src="https://img.shields.io/badge/Salesforce-0176D3?style=flat-square&logo=salesforce&logoColor=white" alt="Salesforce" />
  <img src="https://img.shields.io/badge/Apex-1798C1?style=flat-square&logo=salesforce&logoColor=white" alt="Apex" />
  <img src="https://img.shields.io/badge/Visualforce-032D60?style=flat-square&logo=salesforce&logoColor=white" alt="Visualforce" />
  <img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white" alt="Java" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript" />
  <img src="https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=mysql&logoColor=white" alt="SQL" />
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white" alt="HTML5" />
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white" alt="CSS3" />
  <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" alt="Git" />
  <img src="https://img.shields.io/badge/VS_Code-007ACC?style=flat-square&logo=visualstudiocode&logoColor=white" alt="VS Code" />
</p>

| Domain | Skills & Capabilities |
| :--- | :--- |
| **Salesforce Admin** | Custom Objects & Fields, Lookup & Master-Detail Relationships, Record Types, Formula Fields, Validation Rules, Reports |
| **Sales Cloud** | Leads, Accounts, Opportunities, Products, Price Books, Quotes, Assignment Rules, Duplicate Rules, Approval Processes |
| **Automation** | Record-Triggered Flows, Screen Flows, Validation Rules, Approval Processes |
| **Security & Access** | Org-Wide Defaults (OWD), Profiles, Permission Sets, Role Hierarchy, Sharing Rules, Field-Level Security (FLS) |
| **Development** | Apex, SOQL, Triggers, Visualforce, Salesforce DX *(learning Lightning Web Components & REST API)* |
| **Integration** | JSON, XML, Named Credentials, Platform Events, Queueable Apex, Bulk API v2 |
| **Data & Tooling** | Data Loader, Developer Console, Salesforce CLI, VS Code, Git, GitHub |

---

### Training & Education

- **Trailhead — [Explorer Rank](https://www.salesforce.com/trailblazer/chitransh6827):** 4,000+ points · 26 badges · Completed *Salesforce Platform Foundations*
- **B.Tech in Computer Science & Engineering** — *Babu Banarasi Das University* (Graduated Nov 2025 · **CGPA: 8.16 / 10**)  
  *Core Coursework:* Database Systems · Object-Oriented Programming · Software Development Life Cycle (SDLC)

---

<div align="center">

Open to **Salesforce Developer**, **Salesforce Administrator**, and **Developer Trainee** opportunities.  
Let's connect on [**LinkedIn**](https://www.linkedin.com/in/chitranshmall) or check out my progress on [**Trailhead**](https://www.salesforce.com/trailblazer/chitransh6827).

</div>
