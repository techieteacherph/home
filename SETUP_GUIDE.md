# Setup Guide: make MVTS@11 EXP^2 work, step by step

Owner: Sir Neljohn #techieTeacher explainexplore
Time needed: about 60–90 minutes the first time. Do the parts **in order**.

You need three free accounts: **GitHub** (stores the files), **Cloudflare** (publishes the website on your domain) and **Google** (Sheets, Drive and Apps Script). Everything runs from your browser. No software to install.

```
Learner phone ──► your domain (Cloudflare) ◄── files from GitHub
        │
        ├──► Google Sheet  (lessons, videos, Bank, teachers list)
        └──► Apps Script web app ──► Google Drive folder (results)
```

---

## Part 1. Put the files on GitHub

1. Go to github.com and sign in. Click **+ → New repository**. Name it, for example, `mvts11-exp2`. Choose **Private** (Cloudflare can still publish it). Click **Create repository**.
2. On the new repository page click **uploading an existing file** (or **Add file → Upload files**).
3. Drag in **everything** from the folder I gave you, keeping this layout. Files must be at the top level, **not** inside an extra folder:

```
index.html             manifest.webmanifest    sw.js          logo.png
privacy.html           terms.html              README.md      PRIVACY.md    TERMS.md
icons/      (6 image files)
docs/       (USER_GUIDE.md, DOCUMENTATION.md, SETUP_GUIDE.md, CONTENT_NOTES.md)
templates/  (the CSV files)
```

4. Wait until every file shows in the list, then click **Commit changes**.
5. Check: the repository's first page lists `index.html`, `sw.js`, `manifest.webmanifest`, `logo.png` and the folders `icons`, `docs`, `templates`.

> Later updates: open a file, click the pencil, or **Add file → Upload files** to replace it. Every commit republishes the site.

---

## Part 2. Publish on Cloudflare with your domain

1. Go to dash.cloudflare.com. Open **Workers & Pages → Create → Pages → Connect to Git**.
2. Click **Connect GitHub**, allow access, choose your repository, click **Begin setup**.
3. Settings:
   - **Project name:** `mvts11` (any name)
   - **Production branch:** `main`
   - **Framework preset:** None
   - **Build command:** leave **empty**
   - **Build output directory:** `/` (or leave empty)
4. Click **Save and Deploy**. After about a minute you get a test link such as `mvts11.pages.dev`. Open it. You should see the sign-in screen.
5. Add your domain: open the project → **Custom domains → Set up a custom domain**. Type the address, for example `math.explainexplore.<your ending>`. A subdomain is best. Click **Continue** and **Activate domain**.
6. Wait until the status is **Active** (usually a few minutes). Open the address. The padlock (https) must show.

---

## Part 3. Google Sheet for lessons, videos and the question bank

The app reads this sheet directly. It must be shared so the app can read it.

1. Open your lessons Google Sheet (the one whose ID is in the app) or create a new one.
2. Click **Share → General access → Anyone with the link → Viewer → Done**.
3. Prepare the tabs:

| Tab name (exact) | Content |
|---|---|
| First tab (any name) | Video, slide and PDF links. Column A = lesson code like `T2W7`; columns B onward = links. |
| `Lessons` | Typed questions. Columns: Code, Lesson title, Intro, Question, Answer, Unit (optional), Worked solution (optional), Instructions (optional). |
| `Bank` | Multiple-choice items. Columns: Code, Kind, Question, A, B, C, D, Answer, Solution, Skill, Level. |

4. **Load the Term 2 samples.**
   1. In the sheet click **File → Import → Upload**, drag in `Lessons_Term2_W7-W10_Sample.csv`.
   2. **Import location:** *Insert new sheet(s)*. **Separator type:** *Detect automatically*. Click **Import data**.
   3. Rename the new tab to exactly **`Lessons`** (capital L, no spaces).
   4. Repeat with `Bank_Term2_Sample.csv` and rename the tab to exactly **`Bank`**.
5. **Check it works.** Replace `SHEETID` with your Sheet ID (the long text between `/d/` and `/edit` in the address) and open these in a browser. Each should show plain comma-separated text, not a sign-in page:
   - `https://docs.google.com/spreadsheets/d/SHEETID/gviz/tq?tqx=out:csv&sheet=Lessons`
   - `https://docs.google.com/spreadsheets/d/SHEETID/gviz/tq?tqx=out:csv&sheet=Bank`
6. **Tell the app which sheet to use.** Learners' phones use the sheet written inside `index.html`, not the one typed in Admin on your device. If your Sheet ID is different from the one already in the file:
   - On GitHub open `index.html`, click the pencil, press Ctrl+F and search `const cfg=`. Change the text after `sheet:'` to your Sheet ID (and `folder`, `hook` later, see Part 5). Click **Commit changes**.
   - Easier: send me the IDs and I will give you a ready-made `index.html`.

---

## Part 4. Teacher accounts (built in for now)

Teacher sign-in no longer depends on a sheet. The app and the Apps Script carry a short list of **built-in accounts**. Only the one-way hash of each code is stored, never the code itself.

| Account | Role |
|---|---|
| Sir Neljohn | superadmin (everything) |
| Teacher 1, 2, 3, 10 | teacher (rosters, results, lesson type and open tests for all sections) |

Give each teacher their own code privately. To add, change or remove an account, send the list to the app owner, who regenerates `index.html` and `apps-script/Code.gs` (both must carry the same list). A private **Teachers sheet** can be added next school year; leave `TEACHERS_SHEET_ID` blank until then.

**Limits you should know.** The hashes sit inside `index.html`, which learners can open. A long random code cannot be worked out from its hash, but short or patterned codes can be guessed offline. Change codes each school year, do not share them in chat groups, and use longer codes when you can.

**Course files.** The Drive folder of course files is for teachers only. Learners never see the folder, its link or its file list in the app. What learners read comes from the **Google Sheet** (questions, the first-tab links for videos, slides and PDFs, and the Bank tab). Link each slide or PDF you want learners to open in the sheet, and share those individual files with "Anyone with the link".

---

## Part 5. Apps Script, starting fresh

Use this when the old script did not connect, or the first time.

1. Open script.google.com and click **New project**. Rename it `MVTS EXP2`. (You can delete the old project from the Apps Script home page.)
2. In the file `Code.gs`: click in the code, press **Ctrl+A**, press **Delete** so the file is empty. Then paste the whole contents of **`apps-script/Code.gs`**. Paste **only** that. Never paste `sw.js` or `index.html` here.
3. Check the top lines: line 1 must read `// MVTS@11 EXP^2 | Google Apps Script web app`. In line 3 `FOLDER_ID` should be your results folder ID, and leave `TEACHERS_SHEET_ID` blank for now.
4. Click **Save**. In the function list choose **doGet** and click **Run**. Google asks for permission: **Review permissions → your account → Advanced → Go to MVTS EXP2 (unsafe) → Allow**. The log should say **Execution completed**.
5. **Deploy → New deployment → gear icon → Web app.** *Description:* v1. *Execute as:* **Me**. *Who has access:* **Anyone**. Click **Deploy** and copy the **Web app URL** (ends in `/exec`).
6. **Test:** open `YOUR-EXEC-URL?action=modes` in a browser. You must see `{"default":"A","sections":{},"open":{}}`. If you see a Google sign-in page, redo step 5 with *Anyone*. If you see "ReferenceError", the wrong code is in `Code.gs` (redo step 2).
7. **Give the new URL to the app.** Learners' phones use the `hook:` address written in `index.html`. Edit that line on GitHub (search `hook:'`) and paste your new URL, or send me the URL and I will give you a ready `index.html`.
8. **Changing the script later:** edit, save, then **Deploy → Manage deployments → pencil → Version: New version → Deploy**. The URL stays the same.

---

## Part 6. Fill in the legal pages

1. Open `PRIVACY.md` and `TERMS.md` on GitHub. Replace every `[bracketed placeholder]`: email, Data Protection Officer, school address, phone, retention period.
2. Do the same in `privacy.html` and `terms.html` (search for `[` in the file), because these are the pages learners see in the app. Or send me the details and I will regenerate all four.
3. Ask your school's Data Protection Officer to review them. Get parent or guardian consent as your school requires.

---

## Part 7. First sign-in as superadmin

1. Open your domain. Tap **Admin ▾** (top right). First tap **Test connection**: it tells you whether the web app is reachable, whether it is the latest script, and how many teachers and superadmins it finds in the private sheet. Then enter your teacher code and tap **Open**. You should see **Teacher tools** with a badge showing your name and **superadmin**.
   - "Could not reach the web app": the `hook:` address in the app is old or wrong, or the script is not deployed for **Anyone** (Part 5).
   - "Code not recognized": check the spelling and capital letters of the code. Codes are case-sensitive.
   - "Too many wrong attempts": wait about 10 minutes (the script locks sign-in after 15 wrong tries).
2. **Settings** (superadmin): check the Sheet ID, Results web-app URL and Drive folder ID. (The teachers list is not here; it stays private in the script.) Tap **Sync lessons**; the message should report your lessons and files.
3. **Class rosters** (one per section):
   1. Make a CSV: `No., Gender, Last Name, First Name` (template: `templates/roster_template.csv`).
   2. Type the **Section** (for example `ASSH`), choose the CSV. The app says how many students were added. Repeat for every section.
   3. The table lists each **Student Code** (class number + section + last name, e.g. `11ASSHLASTNAME`).
   4. Tap **Export roster.json**, then upload that file to the **top level of your GitHub repository** (Add file → Upload files). **This step is required**: it lets learners' own phones recognise their codes. It contains only section, number and last name.
4. **Lesson type:** for each section choose **Packet** (default) or **Full**. For Full sections tick the tests you want open (for example *T2 Diagnostic*). Tap **Save and publish to learners**. Wait for **Published ✔**.
   - "Saved on this device only": your Apps Script is not updated or your code is not on the teachers list (Part 5, step 3–5).
5. **Teachers** (superadmin): type the teacher's name, role, sections, tap **Generate a code**, then **Add teacher**. When you see **Added ✔**, give the code to that teacher. It is shown once.
6. Tap **Lock** when you finish.

---

## Part 8. Test as a learner (do this before announcing)

1. On a phone, open your domain. A pop-up shows how to add it to the Home Screen: follow it (iPhone: Safari → Share → Add to Home Screen; Android: Chrome → Install).
2. Sign in with a test code from your roster, such as `11ASSHLASTNAME`. Optionally type a nickname.
3. Check, in this order:
   - Lessons show only the selected term; the bottom bar shows a code like **T2W7**.
   - Practice shows **Answer format** notes; a wrong answer shows **Try again**, then **Incorrect**.
   - For a **Full** section: the multiple-choice practice panel, a 10-item check-up, and the **Tests** tab.
   - Submit one check-up. Open the results Drive folder: a file named `result_…json` should appear within a minute.
   - **Leaderboard** shows only the nickname.
4. Delete the test result files from the Drive folder, and clear the test learner's data (browser site data) if needed.

---

## Part 9. Announce to learners

Give each learner: the web address, their **Student Code**, and these rules: install the app, **never share your code**, use a nickname (not your real name) for the leaderboard, one submission per check-up and test. Learners must open the app **online once** after you publish changes.

---

## Routine

| When | What |
|---|---|
| Each week | Sync lessons; download **Class progress CSV**; check the Drive folder |
| Each term | Update `Lessons` and `Bank`; open that term's Diagnostic and Exam per section; re-publish |
| Start of school year | New rosters (re-export `roster.json`), remove old result files, review the teachers list |
| Updating the app | Replace the file on GitHub; Cloudflare republishes in about a minute; reload the page twice on phones |

---

## Quick fixes

| Problem | Fix |
|---|---|
| Logo or icons missing | `logo.png` must be at the top level; `icons/` folder uploaded. Reload twice. |
| "Code not found" for a learner | `roster.json` not on GitHub, or wrong section/spelling. |
| Lessons or Bank do not update | Tabs must be named exactly `Lessons` and `Bank`; sheet shared as *Anyone with the link – Viewer*; test the two links in Part 3, step 5. |
| Tests tab missing | The learner's section is not **Full**, or the learner has not been online since you published. |
| "Not open yet" on a test | Tick it for that section and publish again. |
| Opening the `/exec` link shows **"ReferenceError: self is not defined"** | The wrong code is in `Code.gs` (that is the app's `sw.js`). Select all, delete, paste `apps-script/Code.gs`, save, then **Deploy → Manage deployments → Edit → New version**. |
| No result files in Drive | Wrong `hook` URL, script not deployed as *Anyone*, wrong `FOLDER_ID`, or script edited without **New version**. |
| Teacher cannot sign in | Check the code (case-sensitive). Built-in codes work even offline; **publishing** needs the web app: use **Test connection**. |
| Old version still shows | Reload twice; or change the `mvts-g11-v5` text at the top of `sw.js` and commit. |

More detail: `docs/DOCUMENTATION.md` (technical), `docs/USER_GUIDE.md` (learners and teachers) and `docs/CONTENT_NOTES.md` (imported materials and corrections to check).
