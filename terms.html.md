# terms.html (Code & Documentation)

Below is the complete, standalone HTML code for `terms.html` to be placed in your website root folder:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Terms & Conditions - tech.explainexplore.com</title>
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
    <h1>eXplain & eXplore Platform</h1>
    <p>tech.explainexplore.com</p>
    <div class="badge">Terms and Conditions of Use</div>
  </header>
  <main>
    <section>
      <h2>1. About the Platform Ecosystem</h2>
      <p>The <code>tech.explainexplore.com</code> platform hosts four core educational modules:</p>
      <ul>
        <li><strong>math@11</strong>: Interactive Grade 11 General Mathematics lab & check-up engine.</li>
        <li><strong>ncpclasshub</strong>: Student portal, downloadable learning aids, and digital achievement badges.</li>
        <li><strong>classrecord</strong>: Teacher management hub for rosters, attendance, and DepEd record exports.</li>
        <li><strong>testchecker</strong>: Optical assessment grading tool and diagnostic item analytics.</li>
      </ul>
    </section>
    <section>
      <h2>2. Who May Use the Platform</h2>
      <p>Designed for Grade 11 General Mathematics learners, teachers, and school staff. Access is authorized via teacher access codes and Student Codes.</p>
    </section>
    <section>
      <h2>3. Student Codes and Access Security</h2>
      <p>Learners must use only their assigned Student Code. Admin access requires hashed teacher codes.</p>
    </section>
    <section>
      <h2>4. Acceptable Use Policy</h2>
      <p>Users agree not to cheat, modify local storage data, bypass check-up submission limits, or tamper with backend scripts.</p>
    </section>
    <section>
      <h2>5. Academic Honesty & Official Grades</h2>
      <p>App check-ups provide formative assessment. Official final grades are determined solely by the teacher under DepEd rules.</p>
    </section>
    <section>
      <h2>6. Intellectual Property</h2>
      <p>All platform design, branding assets, and mascot artwork (Star & Crescent Moon) belong to Sir Neljohn #techieTeacher explainexplore.</p>
    </section>
    <section>
      <h2>7. Privacy & Governing Law</h2>
      <p>Privacy is governed by our Data Privacy Notice under RA 10173. Disputes are governed by the laws of the Republic of the Philippines.</p>
    </section>
    <div class="footer-note">
      Contact: <code>generalmath11@explainexplore.com</code> | App Admin: Sir Neljohn #techieTeacher explainexplore
    </div>
  </main>
</body>
</html>
```