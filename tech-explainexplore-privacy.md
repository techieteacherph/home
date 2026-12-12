# Data Privacy Notice

**eXplain & eXplore Educational Platform (`tech.explainexplore.com`)**  
**Modules**: `math@11`, `ncpclasshub`, `classrecord`, `testchecker`  
**App Admin**: Sir Neljohn #techieTeacher explainexplore  
**Data Protection / Contact Email**: `generalmath11@explainexplore.com`  
**Last Updated**: December 12, 2026  

---

This notice details how personal information is collected, processed, stored, and protected across `tech.explainexplore.com` and its integrated modules (`math@11`, `ncpclasshub`, `classrecord`, `testchecker`). The platform adheres strictly to the **Data Privacy Act of 2012 (Republic Act No. 10173)**, its Implementing Rules and Regulations, and applicable Department of Education (DepEd) policies. As learners are minors, parents and guardians are encouraged to review this document.

---

## 1. Information Controllers & Responsibilities

| Role | Entity & Contact Details |
|---|---|
| **Personal Information Controller (PIC)** | The Class Teacher and participating School Administration |
| **App Admin / Developer** | Sir Neljohn #techieTeacher explainexplore (`generalmath11@explainexplore.com`) |
| **Data Protection Contact** | `generalmath11@explainexplore.com` · `tech.explainexplore.com` |

---

## 2. Categories of Data Collected

| Data Category | Collection Source | Processing Purpose |
|---|---|---|
| **Student Code** | Typed by Learner | Identifies the learner within section rosters without exposing full names |
| **Name & Section** | Teacher's Roster File | Displays identity on private teacher class records and score exports |
| **Gender** (if in roster) | Teacher's Roster File | Statistical reporting and official DepEd class record requirements |
| **Nickname** (optional) | Chosen by Learner | Appears on public gamified leaderboards instead of real names |
| **Practice Progress & XP** | Learner Activity | Calculates progress levels and gamified achievement badges |
| **Check-up & Test Results** | Learner Activity | Enables teachers to evaluate subject mastery and diagnostic performance |
| **Test Checker Scans** | Assessment Sheets | Evaluates answer sheets, item analysis, and score verification |

*Note*: We do **not** collect home addresses, phone numbers, personal email addresses, financial details, or biometric data, nor do we employ third-party advertising or commercial tracking cookies.

---

## 3. Storage Architecture & Data Flow

1. **Learner Device Storage (Browser LocalStorage)**: Name, Student Code, lesson progress, XP, check-up answers, and settings are saved locally on the device until site data is cleared.
2. **Teacher Secure Drive Storage**: When check-ups or test scans are submitted, summary files (Student Code, Name, Section, Lesson, Score, Timestamp) are encrypted and transferred asynchronously via secure Web Script to the teacher's private Google Drive folder.
3. **Public Section Directory (`roster.json`)**: If enabled by the teacher, a minimal roster containing Section, Class Number, and Last Name (excluding first names or contact info) is hosted to facilitate Student Code verification.

---

## 4. Third-Party Service Providers

Platform features rely on standard enterprise infrastructure providers operating under strict security protocols:

* **Cloudflare & GitHub Pages**: Hosts website files, domain routing, and HTTPS encryption.
* **Google Cloud & Drive API**: Handles private teacher results storage and class record exports.
* **YouTube (Privacy-Enhanced Mode)**: Embeds video lesson tutorials without behavioral tracking.

---

## 5. Retention & Data Protection Measures

* **Retention Period**: Result files and class roster records are retained for the duration of the current school year, after which they are archived or deleted according to school record policies.
* **Security Controls**: Data transmission uses HTTPS SSL encryption. Teacher administrative access requires one-way hashed access codes.
* **Student Safety**: Real names are never published on leaderboards. Learners are instructed never to use real names or contact information as nicknames.

---

## 6. Your Rights Under RA 10173

Under the Data Privacy Act of 2012, learners, parents, and guardians hold the right to:

1. **Be Informed** regarding data collection practices (this notice);
2. **Access** personal records processed by the platform;
3. **Object** to data processing or withdraw consent;
4. **Rectify** inaccurate or outdated roster information;
5. **Erase or Block** records upon school year completion;
6. **File a Complaint** with the **National Privacy Commission (NPC)** (`privacy.gov.ph`).

To exercise any of these rights, contact the App Admin or DPO at `generalmath11@explainexplore.com`.
