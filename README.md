# College Fees and Marks Management System

A demo website for managing college fees and student marks, with separate logins for the **Principal, HOD, Staff and Student**. The college name, people and figures are sample data.

![Login page](screenshots/login.png)

## Open the website

**Online:** [https://ranjithcr7.github.io/management/](https://ranjithcr7.github.io/management/)

The workflow in `.github/workflows/pages.yml` publishes the site on every push to `main`. In **Settings → Pages**, **Source** must be set to *GitHub Actions*.

**On your computer**

Download the repository (**Code → Download ZIP**), extract it, and double-click `index.html`. No installation or build step is needed.

## Demo logins

Select a role, then enter its username and password. The students' register numbers are 1001 to 1500 and each student's password is their own name (1234 also works).

| Role | Name | Username | Password |
| --- | --- | --- | --- |
| Principal | Dr. S. Meena | `principal` | Shared privately by the project owner |
| HOD (CSE) | Dr. R. Karthik | `hod.cse` | Shared privately by the project owner |
| Staff (CSE) | Ms. Priya Sharma | `staff.priya` | Shared privately by the project owner |
| Student | Any sample student | Register number, e.g. `1001` | Student name, e.g. `Rahul Kumar` (or `1234`) |

> Passwords are checked in the browser only, which is not real security.

## Features

| Feature | Principal | HOD | Staff | Student |
| --- | :---: | :---: | :---: | :---: |
| Dashboard | ✔ | ✔ | ✔ | ✔ |
| Student list and profiles | ✔ | ✔ | ✔ | Own profile |
| Add, delete and bulk actions | ✔ | | | |
| Fees and reminders | ✔ | View and remind | | View and pay |
| Record payments | ✔ | | | Own (demo) |
| Enter and update marks | | | ✔ | |
| Approve or return marks | | ✔ | | |
| Publish results | ✔ | | | |
| Mark sheet | From profile | From profile | From profile | ✔ |
| Attendance | View | View | Update | View |
| Performance analysis | ✔ | ✔ | ✔ | Prediction |
| Fee risk analysis | ✔ | ✔ | | |
| Reports and department report | ✔ | ✔ | | |
| Export (CSV and PDF) | ✔ | ✔ | | Receipt and mark sheet |
| Library, hostel, transport (students linked to each) | ✔ | | | Own details |
| Settings and backup | ✔ | | | |
| Notifications | ✔ | ✔ | ✔ | ✔ |
| CampusAI chatbot | ✔ | ✔ | ✔ | ✔ |

## CampusAI chatbot

Every login has a chat button at the bottom right. CampusAI answers from the portal's own data and shows each role only what it may see: a student sees their own fees, marks, attendance, hostel, transport and library details; the HOD and Staff see CSE; the Principal sees all departments. It also explains how to use the pages. Staff cannot ask for fee details, and nobody can ask for passwords.

The answers come from built-in rules, so the chatbot works offline on GitHub Pages. When the page is opened inside Claude, questions the rules cannot answer are passed to Claude with a summary of the data that role may see.

## Screenshots

### Principal dashboard
![Principal dashboard](screenshots/principal.png)

### CampusAI chatbot
![CampusAI chatbot](screenshots/chatbot.png)

### Student dashboard
![Student dashboard](screenshots/student.png)

## Marks approval flow

```mermaid
flowchart LR
  A[Staff enters marks] --> B[Staff submits]
  B --> C{HOD review}
  C -- Return --> A
  C -- Approve --> D[Principal publishes]
  D --> E[Student sees mark sheet]
```

Try it: as **Staff**, open Marks and submit Chemistry. As **HOD**, approve it. As **Principal**, publish it. As **Student**, open Mark Sheet. Physics starts out waiting for HOD approval, so approve and publish it too for a complete mark sheet.

## Rules used

| Item | Rule |
| --- | --- |
| Marks | Internal out of 20, external out of 80 |
| Pass | Total at least 50 (changeable in Settings) and external at least 28 |
| Grades | O 91+, A+ 81+, A 71+, B+ 61+, B 56+, C below 56, RA for a fail |
| Fee per student | ₹45,000 (tuition ₹30,000, college transport ₹7,000, mess ₹8,000) |
| Attendance | 75% minimum |
| Fee risk score | Pending share × 60, plus 12 per late payment, capped at 95. High 50+, Medium 30+ |
| Performance prediction | 80% published marks plus 20% attendance |

Fee risk and prediction are simple formulas, not machine learning.

## Technology

- One file, `index.html`, written in plain HTML, CSS and JavaScript
- Charts drawn with SVG and CSS
- PDF and CSV files generated in the browser
- Data saved in the browser's `localStorage`
- Font: Poppins from Google Fonts, with a system font fallback

## Project structure

```
.
├── index.html       The whole website
├── .github/         Workflow that publishes the site on GitHub Pages
├── screenshots/     Images used in this README
├── .nojekyll        Tells GitHub Pages to serve files as they are
└── README.md
```

## Changing the sample data

Open `index.html` and edit the `seed()` function for students, marks, payments, books, rooms and routes. The college name can also be changed in the website under **Settings → General Settings**.

After editing the data, use **Settings → Backup Database → Reset to sample data** to load it. This erases changes saved in that browser.

## Limitations

This is a front-end demo. **Do not enter real student or payment data.**

- No real authentication or access control
- No server or database: data stays in one browser
- No real payments
- Attendance history and performance trend values are generated samples

## Possible next steps

- A backend API and database
- Secure login with hashed passwords and role checks on the server
- A payment gateway
- Email or SMS reminders

## Install it as an app (free)

This website is also a Progressive Web App, so it installs like a normal app and works offline after the first visit.

- **Android (Chrome):** open the live site, tap the menu, then **Install app** (or **Add to Home screen**).
- **iPhone (Safari):** open the live site, tap **Share**, then **Add to Home Screen**.
- **Windows, Mac or Linux (Chrome or Edge):** click the install icon at the right of the address bar.

Want an Android APK file? Paste the live link into the free [PWABuilder](https://www.pwabuilder.com) site and download the Android package.

## Open source

Free to use, copy and change under the [MIT License](LICENSE). Everything is in this repository: `index.html` (the whole app), `manifest.webmanifest` and `sw.js` (the app install and offline files) and `icons/`. This is a student demo project with sample data and is not an official college website.
