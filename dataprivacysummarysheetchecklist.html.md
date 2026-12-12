# dataprivacysummarysheetchecklist.html (Code & Documentation)

Below is the complete, standalone HTML code for `dataprivacysummarysheetchecklist.html` to be placed in your website root folder:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Data Privacy Summary & Orientation Checklist</title>
  <style>
    :root {
      --navy-dark: #0A192F;
      --navy-card: #112240;
      --cyan-electric: #00E5FF;
      --cyan-dim: #00B4D8;
      --white-pure: #FFFFFF;
      --slate-light: #8892B0;
      --slate-text: #CCD6F6;
      --gold-accent: #FFD700;
      --green-pass: #00E676;
    }
    body {
      font-family: 'Segoe UI', system-ui, -apple-system, sans-serif;
      background-color: var(--navy-dark);
      color: var(--slate-text);
      line-height: 1.6;
      margin: 0;
      padding: 0;
    }
    header {
      background: linear-gradient(135deg, #0A192F 0%, #112240 100%);
      border-bottom: 2px solid var(--cyan-electric);
      padding: 2rem 1rem;
      text-align: center;
    }
    header h1 {
      color: var(--white-pure);
      margin: 0 0 0.5rem 0;
      font-size: 2.2rem;
      letter-spacing: 1px;
    }
    header p {
      color: var(--cyan-electric);
      margin: 0;
      font-weight: 600;
    }
    .badge {
      display: inline-block;
      background: rgba(0, 229, 255, 0.1);
      color: var(--cyan-electric);
      border: 1px solid var(--cyan-electric);
      padding: 0.25rem 0.75rem;
      border-radius: 20px;
      font-size: 0.85rem;
      margin-top: 1rem;
    }
    main {
      max-width: 900px;
      margin: 2rem auto;
      padding: 0 1.5rem;
    }
    section {
      background: var(--navy-card);
      border: 1px solid rgba(0, 229, 255, 0.2);
      border-radius: 8px;
      padding: 1.5rem;
      margin-bottom: 1.5rem;
    }
    h2 {
      color: var(--cyan-electric);
      border-bottom: 1px solid rgba(0, 229, 255, 0.2);
      padding-bottom: 0.5rem;
      margin-top: 0;
    }
    h3 {
      color: var(--white-pure);
      margin-top: 1rem;
    }
    ul, ol {
      padding-left: 1.2rem;
    }
    li {
      margin-bottom: 0.5rem;
    }
    code {
      background: rgba(0, 229, 255, 0.1);
      color: var(--cyan-electric);
      padding: 0.2rem 0.4rem;
      border-radius: 4px;
      font-family: monospace;
    }
    table {
      width: 100%;
      border-collapse: collapse;
      margin: 1rem 0;
    }
    th, td {
      border: 1px solid rgba(0, 229, 255, 0.2);
      padding: 0.75rem;
      text-align: left;
    }
    th {
      background: rgba(0, 229, 255, 0.1);
      color: var(--cyan-electric);
    }
    .footer-note {
      text-align: center;
      padding: 2rem 0;
      color: var(--slate-light);
      font-size: 0.9rem;
      border-top: 1px solid rgba(0, 229, 255, 0.1);
    }
    a {
      color: var(--cyan-electric);
      text-decoration: none;
    }
    a:hover {
      text-decoration: underline;
    }
</style>
</head>
<body>
  <header>
    <h1>Data Privacy Summary Sheet & Orientation Checklist</h1>
    <p>tech.explainexplore.com • RA 10173 & DepEd Compliance</p>
    <div class="badge">Student & Parent Orientation Guide</div>
  </header>
  <main>
    <section>
      <h2>1. Privacy Governance Summary</h2>
      <p>Complies with the Philippine Data Privacy Act of 2012 (RA 10173). Personal Information Controller: Teacher & School. App Admin: Sir Neljohn #techieTeacher explainexplore.</p>
    </section>
    <section>
      <h2>2. Data Collection Boundaries</h2>
      <table>
        <tr><th>Collected</th><th>NOT Collected</th></tr>
        <tr>
          <td>Student Code, Section, Name (private roster), Pseudonym (leaderboard), Check-up Scores, XP</td>
          <td>Home address, Phone number, Personal Email, Financial/Biometric data, Social media profiles</td>
        </tr>
      </table>
    </section>
    <section>
      <h2>3. Dual Storage Architecture</h2>
      <ul>
        <li><strong>On Learner's Device</strong>: Detailed check-up choices, practice history, and settings stay strictly in browser LocalStorage.</li>
        <li><strong>On Teacher's Google Drive</strong>: Summary check-up results (Score, Time, Code) are sent asynchronously to the teacher's private Drive folder.</li>
      </ul>
    </section>
    <section>
      <h2>4. Orientation Checklists</h2>
      <h3>Teacher Checklist</h3>
      <ul>
        <li>[ ] Explain Student Code privacy during orientation.</li>
        <li>[ ] Secure teacher access codes with strong passwords.</li>
        <li>[ ] Ensure parents receive and review this privacy summary sheet.</li>
      </ul>
      <h3>Parent & Student Checklist</h3>
      <ul>
        <li>[ ] Use pseudonyms/nicknames on leaderboards—never real names.</li>
        <li>[ ] Keep Student Code confidential.</li>
        <li>[ ] Understand rights to access, rectify, or request data deletion under RA 10173.</li>
      </ul>
    </section>
    <div class="footer-note">
      DPO & Support Contact: <code>generalmath11@explainexplore.com</code>
    </div>
  </main>
</body>
</html>
```