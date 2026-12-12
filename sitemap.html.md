# sitemap.html (Code & Documentation)

Below is the complete, standalone HTML code for `sitemap.html` to be placed in your website root folder:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Sitemap - tech.explainexplore.com</title>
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
    <h1>Ecosystem Sitemap</h1>
    <p>tech.explainexplore.com</p>
    <div class="badge">Architecture & Path Directory</div>
  </header>
  <main>
    <section>
      <h2>1. Root Web Pages</h2>
      <ul>
        <li><code>/index.html</code> - Main Landing Page & App Switcher</li>
        <li><code>/terms.html</code> - Platform Terms & Conditions</li>
        <li><code>/privacy.html</code> - Data Privacy Notice (RA 10173)</li>
        <li><code>/dataprivacysummarysheetchecklist.html</code> - Parent/Student Orientation Guide</li>
        <li><code>/sitemap.html</code> - Visual Sitemap Directory</li>
        <li><code>/readme.txt</code> - Repository Infrastructure Documentation</li>
      </ul>
    </section>
    <section>
      <h2>2. Module Directories</h2>
      <h3>math@11 (`/math11/`)</h3>
      <ul>
        <li><code>/math11/index.html</code> - Lesson Directory</li>
        <li><code>/math11/practice.html</code> - Practice Engine</li>
        <li><code>/math11/checkup.html</code> - Assessment Engine</li>
        <li><code>/math11/leaderboard.html</code> - Gamified Leaderboard</li>
      </ul>
      <h3>ncpclasshub (`/ncpclasshub/`)</h3>
      <ul>
        <li><code>/ncpclasshub/index.html</code> - Student Portal</li>
        <li><code>/ncpclasshub/rewards.html</code> - Digital Badges & Stickers</li>
        <li><code>/ncpclasshub/resources/</code> - Downloadable Study Aids</li>
      </ul>
      <h3>classrecord (`/classrecord/`)</h3>
      <ul>
        <li><code>/classrecord/index.html</code> - Teacher Dashboard</li>
        <li><code>/classrecord/roster.html</code> - Student Code Manager</li>
        <li><code>/classrecord/export.html</code> - DepEd Record Exporter</li>
      </ul>
      <h3>testchecker (`/testchecker/`)</h3>
      <ul>
        <li><code>/testchecker/index.html</code> - Optical Answer Scanner</li>
        <li><code>/testchecker/analytics.html</code> - Score Distribution</li>
      </ul>
    </section>
    <div class="footer-note">
      Contact: <code>generalmath11@explainexplore.com</code>
    </div>
  </main>
</body>
</html>
```