# Campus Portal

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=700&size=28&duration=2500&pause=900&color=60A5FA&center=true&vCenter=true&width=620&lines=Lost+%26+Found%2C+organized.;Reports+that+move+from+found+to+resolved.;Campus+custody+with+clear+handover+records." />
  <img alt="Campus Portal - Lost and Found" src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=700&size=28&duration=2500&pause=900&color=2563EB&center=true&vCenter=true&width=620&lines=Lost+%26+Found%2C+organized.;Reports+that+move+from+found+to+resolved.;Campus+custody+with+clear+handover+records." />
</picture>

**A modern campus lost-and-found workspace for students and staff**

[![React](https://img.shields.io/badge/React-19-087ea4?style=for-the-badge&logo=react&logoColor=white)](https://react.dev/)
[![Vite](https://img.shields.io/badge/Vite-7-646cff?style=for-the-badge&logo=vite&logoColor=white)](https://vite.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3-38bdf8?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![GitHub Pages](https://img.shields.io/badge/GitHub_Pages-Deployed-181717?style=for-the-badge&logo=github&logoColor=white)](https://piyush-1331.github.io/Campus-Portal/)

<br />

<a href="https://piyush-1331.github.io/Campus-Portal/">
  <img src="https://img.shields.io/badge/OPEN_LIVE_DEMO-2563eb?style=for-the-badge&logo=google-chrome&logoColor=white" alt="Open live demo" />
</a>
&nbsp;
<a href="#-quick-start">
  <img src="https://img.shields.io/badge/LOCAL_SETUP-0f172a?style=for-the-badge&logo=vite&logoColor=white" alt="Local setup" />
</a>

</div>

---

## Why Campus Portal?

Lost belongings are hard to track when reports, custody, and handovers live in separate places. Campus Portal keeps the process visible in one responsive interface:

<table>
  <tr>
    <td width="33%" valign="top">
      <h3>1. Report</h3>
      <strong>Students and staff</strong> can submit lost or found items with a title, location, category, description, and contact number.
    </td>
    <td width="33%" valign="top">
      <h3>2. Track</h3>
      <strong>Everyone</strong> can filter the feed by lost items, found items, or all reports and follow status from open to resolved.
    </td>
    <td width="33%" valign="top">
      <h3>3. Resolve</h3>
      <strong>Staff</strong> can take custody, verify handover, and record the receiver's name and contact information.
    </td>
  </tr>
</table>

---

## Product Experience

<div align="center">

| | Student View | Staff View |
|:---:|:---|:---|
| **Account** | Register or login with a student ID | Register or login with a staff ID |
| **Browse** | Search the feed through Lost / Found / All filters | Browse reports and identify reporter contact details |
| **Report** | Create lost or found item reports | Create reports and support campus coordination |
| **Custody** | Follow item status | Move open items into staff custody |
| **Handover** | View completed handovers | Record receiver details and resolve items |

</div>

---

## Feature Panels

<table>
  <tr>
    <td width="50%">
      <h3>Role-aware access</h3>
      Separate student and staff login tabs, role validation, and role-specific dashboard actions.
    </td>
    <td width="50%">
      <h3>Local persistence</h3>
      Accounts, sessions, reports, custody updates, and handover records persist in browser <code>localStorage</code>.
    </td>
  </tr>
  <tr>
    <td width="50%">
      <h3>Complete item lifecycle</h3>
      Reports move through <code>open</code>, <code>in_custody</code>, and <code>resolved</code> states.
    </td>
    <td width="50%">
      <h3>Responsive lost-and-found feed</h3>
      Filtered item cards adapt across mobile, tablet, and desktop layouts.
    </td>
  </tr>
  <tr>
    <td width="50%">
      <h3>Staff custody tools</h3>
      Staff can confirm custody and verify the final receiver during handover.
    </td>
    <td width="50%">
      <h3>Resettable demo data</h3>
      The authentication screen includes a <strong>Reset App</strong> action that clears browser storage after confirmation.
    </td>
  </tr>
</table>

---

## Architecture

Campus Portal is a client-side React application. It has no server or external database in the current repository; user and item data is stored under fixed keys in the browser.

```mermaid
flowchart LR
  U[Student or Staff] --> A[Auth Screen]
  A -->|Role + credentials| R[Role-aware Dashboard]
  R -->|Lost / Found / All| F[Filtered Item Feed]
  R -->|Submit report| I[Item Report Modal]
  I -->|Save report| L[(Browser localStorage)]
  F -->|Read items| L
  R -->|Staff action| C[Custody State]
  C -->|Staff handover| H[Resolved + Receiver Record]
  H -->|Persist update| L
```

### State and storage

| Concern | Browser key | Purpose |
|---|---|---|
| Users | `campus_final_v6_users` | Registered student and staff accounts |
| Reports | `campus_final_v6_items` | Lost/found reports and lifecycle updates |
| Session | `campus_final_v6_session` | Logged-in user information |

> The current implementation is suitable as a front-end prototype or demo. Passwords and contact details are stored in browser storage and are not protected by a production authentication or database system.

---

## Tech Stack

| Layer | Technology | Repository usage |
|---|---|---|
| UI | React 19 | Components and application state |
| Build | Vite 7 | Development server and production bundling |
| Styling | Tailwind CSS 3 + PostCSS | Utility-first layout and compiled styles |
| Icons | Lucide React | Interface icons |
| Data | Browser `localStorage` | Demo users, sessions, and reports |
| Hosting | GitHub Actions + GitHub Pages | Production deployment from `main` |

---

## Quick Start

### Prerequisites

- **Node.js 22 or newer** (Vite 7 requires Node.js 20.19+ or 22.12+)
- **npm** (included with Node.js)

### Run locally

```bash
git clone https://github.com/piyush-1331/Campus-Portal.git
cd Campus-Portal
npm install
npm run dev
```

Open the local URL printed by Vite, usually `http://localhost:5173/Campus-Portal/`.

### Production build

```bash
npm run build
npm run preview
```

The build output is generated in `dist/`. Vite is configured with `/Campus-Portal/` as the base path for GitHub Pages.

### Available scripts

| Command | Action |
|---|---|
| `npm run dev` | Start the Vite development server |
| `npm run build` | Create the production build |
| `npm run preview` | Preview the built app locally |
| `npm run lint` | Run ESLint across the project |

---

## Using the Demo

1. Open the app and choose **Student** or **Staff**.
2. Select **Create New Account** to register.
3. Sign in with the ID, password, and role used at registration.
4. Use **New Report** to add a lost or found item.
5. Filter the feed with **All**, **Lost**, or **Found**.
6. As staff, use **Take Custody** and then **Handover to Owner** to complete the item lifecycle.

The app automatically restores the active session and saved items from browser storage.

---

## Project Structure

```text
Campus-Portal/
├── .github/
│   └── workflows/
│       └── deploy.yml          # GitHub Pages build and deploy workflow
├── public/
│   └── vite.svg                # Public static asset
├── src/
│   ├── App.jsx                 # Auth, dashboard, reports, custody, and handover
│   ├── App.css                 # Legacy template styles
│   ├── index.css               # Tailwind directives and base body styling
│   ├── main.jsx                # React entry point
│   └── assets/
│       └── react.svg           # Local image asset
├── index.html                  # Vite HTML entry document
├── vite.config.js              # React plugin and GitHub Pages base path
├── tailwind.config.js          # Tailwind source file configuration
├── postcss.config.js           # Tailwind and Autoprefixer pipeline
├── eslint.config.js            # ESLint configuration
└── package.json                # Scripts and dependencies
```

---

## Deployment

Deployment is automated with `.github/workflows/deploy.yml`:

1. A push to `main` starts the workflow.
2. GitHub Actions checks out the repository and installs Node.js 18.
3. `npm install` installs dependencies and `npm run build` creates `dist/`.
4. The `dist/` directory is uploaded and deployed with GitHub Pages.

The live site is available at [piyush-1331.github.io/Campus-Portal](https://piyush-1331.github.io/Campus-Portal/).

---

## Data and Security Notes

- Data is isolated per browser and origin.
- Clearing browser storage removes saved demo accounts, reports, and sessions.
- The built-in **Reset App** control clears all browser storage after confirmation.
- This repository does not include server-side authentication, authorization, encryption, or audit logging.
- Do not store real passwords or sensitive personal information in this demo.

---

<div align="center">

### Campus Portal

Built with React, Vite, Tailwind CSS, and Lucide icons.

<sub>From report to custody to handover.</sub>

</div>
