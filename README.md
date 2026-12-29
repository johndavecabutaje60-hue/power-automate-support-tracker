<p align="center">
  <img src="docs/assets/banner.svg" alt="Support Request Tracker: email in, one task out, nothing slips through" width="100%">
</p>

<p align="center">
  <img alt="Power Automate" src="https://img.shields.io/badge/Power_Automate-cloud_flows-0066FF?style=for-the-badge">
  <img alt="SharePoint" src="https://img.shields.io/badge/SharePoint-lists-038387?style=for-the-badge">
  <img alt="Outlook" src="https://img.shields.io/badge/Outlook-trigger_%26_alerts-0078D4?style=for-the-badge">
  <img alt="Teams" src="https://img.shields.io/badge/Teams-notifications-5B5FC7?style=for-the-badge">
  <img alt="Power BI" src="https://img.shields.io/badge/Power_BI-report-F2C811?style=for-the-badge">
</p>
<p align="center">
  <img alt="Tests: 9 of 9 passed" src="https://img.shields.io/badge/tests-9%2F9_passed-2EA043?style=flat-square">
  <img alt="Connectors: standard only" src="https://img.shields.io/badge/connectors-standard_only-6E7781?style=flat-square">
  <img alt="Data: fictional" src="https://img.shields.io/badge/data-fictional-8250DF?style=flat-square">
</p>

<p align="center">
  <b>A Microsoft Power Automate project that turns support emails into SharePoint tasks,<br>
  with no duplicates, no silent failures and a daily self-check.</b>
</p>

<p align="center">
  <a href="#how-it-works">How it works</a> &nbsp;·&nbsp;
  <a href="#built-in-safety">Built-in safety</a> &nbsp;·&nbsp;
  <a href="#test-results">Test results</a> &nbsp;·&nbsp;
  <a href="#power-bi-report">Report</a> &nbsp;·&nbsp;
  <a href="#screenshots">Screenshots</a> &nbsp;·&nbsp;
  <a href="#whats-inside">What's inside</a>
</p>

<br>

<table align="center">
  <tr>
    <td align="center" width="190"><h2>9 / 9</h2>tests passed</td>
    <td align="center" width="190"><h2>2</h2>locks against<br>duplicate tasks</td>
    <td align="center" width="190"><h2>1</h2>alert for every<br>failed run</td>
    <td align="center" width="190"><h2>24 h</h2>self-check<br>cycle</td>
  </tr>
</table>

<br>

## 💡 The problem, and the fix

Support requests arrive by email. Tracked by hand, things go wrong in predictable ways.

| 😩 Without it | ✅ With the tracker |
|---|---|
| Requests get lost in a busy inbox | Every email with a request number becomes a SharePoint task, automatically |
| A resent email or a reply creates the same task twice | Duplicates are spotted and logged, but never turned into a second task |
| A subject with a typo quietly disappears | It's logged as **Needs review**, and the team gets a Teams message |
| An automation breaks, and nobody notices | Any failure sends an alert email that links to the exact step that broke |
| Nobody knows whether the automation has stopped running | A daily test email proves it's still alive, and raises an alert if it isn't |

<a id="how-it-works"></a>

## 🔄 How it works

### The big picture

```mermaid
flowchart LR
    A["📧 <b>Email arrives</b><br/>[REQ-1001] Printer not working"]
    B["⚙️ <b>Power Automate</b><br/>Email to Task flow"]
    C["📋 <b>SupportTasks</b><br/>one task per request"]
    D["🗂️ <b>RequestLog</b><br/>every email and its outcome"]
    E["💬 <b>Teams</b><br/>new task or needs review"]
    F["🚨 <b>Alert email</b><br/>only if something fails"]

    A --> B
    B --> C
    B --> D
    B --> E
    B -.-> F

    classDef mail fill:#E1EDFF,stroke:#2F6FE4,stroke-width:2px,color:#0B1F44
    classDef flow fill:#1650C8,stroke:#0B3A99,stroke-width:2px,color:#FFFFFF
    classDef data fill:#E3F6F3,stroke:#038387,stroke-width:2px,color:#06302F
    classDef chat fill:#ECEBFB,stroke:#5B5FC7,stroke-width:2px,color:#24254F
    classDef alert fill:#FDE8E8,stroke:#D1242F,stroke-width:2px,color:#5C0A0E
    class A mail
    class B flow
    class C,D data
    class E chat
    class F alert
```

### What happens to each email

A request number is `REQ-` followed by **exactly 4 digits**, anywhere in the subject.

```mermaid
flowchart TD
    A(["📧 New email with REQ in the subject"]) --> B{"Is there a valid<br/>request number?"}
    B -- "No<br/>REQ help please<br/>REQ-12345" --> C["🟡 Log as <b>Needs review</b>"]
    C --> C2["💬 Ask the team to check it"]
    B -- "Yes<br/>REQ-1001" --> D{"Is there already a task<br/>with this number?"}
    D -- "Yes<br/>resent email · reply" --> E["🟢 Log as <b>Duplicate</b><br/>no new task"]
    D -- "No" --> F["📋 Create <b>one</b> task"]
    F --> G["🔵 Log as <b>Created</b>"]
    G --> H["💬 Post the task link in Teams"]

    classDef start fill:#E1EDFF,stroke:#2F6FE4,stroke-width:2px,color:#0B1F44
    classDef ask fill:#FFFFFF,stroke:#57606A,stroke-width:2px,color:#1F2328
    classDef created fill:#DDEBFF,stroke:#2F6FE4,stroke-width:2px,color:#0B1F44
    classDef duplicate fill:#DCF5E3,stroke:#2EA043,stroke-width:2px,color:#0F3D1C
    classDef review fill:#FFF1CC,stroke:#D4A72C,stroke-width:2px,color:#4D3800
    classDef chat fill:#ECEBFB,stroke:#5B5FC7,stroke-width:2px,color:#24254F
    class A start
    class B,D ask
    class F,G created
    class E duplicate
    class C review
    class C2,H chat
```

Every email ends up as exactly one row in **RequestLog**, so nothing disappears silently:

| Outcome | When | A task is created? | Teams message? |
|---|---|:---:|:---:|
| 🔵 **Created** | A valid number that's new | ✅ one | ✅ with the task link |
| 🟢 **Duplicate** | A valid number that already has a task | ❌ | ❌ |
| 🟡 **Needs review** | No valid number in the subject | ❌ | ✅ asks the team to check |
| 🔴 **Failed** | Any step broke | ❌ | 🚨 alert email instead |

<a id="built-in-safety"></a>

## 🛡️ Built-in safety

### 1. Two locks against duplicate tasks

```mermaid
flowchart LR
    E["📧 Email<br/>REQ-1001"] --> L1{"🔒 <b>Lock 1</b><br/>The flow searches<br/>SupportTasks first"}
    L1 -- "already there" --> X["🟢 Logged as Duplicate"]
    L1 -- "new" --> L2{"🔒 <b>Lock 2</b><br/>SharePoint accepts each<br/>request number only once"}
    L2 -- "unique" --> T["✅ One task"]
    L2 -- "a repeat slipped past" --> Y["⛔ Refused<br/>🚨 the run fails loudly"]

    classDef lock fill:#FFFFFF,stroke:#57606A,stroke-width:2px,color:#1F2328
    classDef good fill:#DCF5E3,stroke:#2EA043,stroke-width:2px,color:#0F3D1C
    classDef bad fill:#FDE8E8,stroke:#D1242F,stroke-width:2px,color:#5C0A0E
    classDef mail fill:#E1EDFF,stroke:#2F6FE4,stroke-width:2px,color:#0B1F44
    class E mail
    class L1,L2 lock
    class X,T good
    class Y bad
```

The flow also handles **one email at a time**, like a queue, so two copies arriving at the same moment can't both slip past Lock 1. Test 8 sends two identical emails back to back: exactly one task appears.

### 2. No silent failures: Try and Catch

All the normal work runs inside a **Try** box. A **Catch** box runs only if something in Try fails or times out.

```mermaid
flowchart TD
    subgraph TRY["🧪 Try: the normal work"]
        direction LR
        t1["Read the<br/>subject"] --> t2["Check the<br/>number"] --> t3["Look for a<br/>duplicate"] --> t4["Create, log,<br/>notify"]
    end
    subgraph CATCH["🛟 Catch: only when Try fails"]
        direction LR
        c1["🚨 Alert email<br/>failed step + link"] --> c2["🔴 Log as<br/>Failed"] --> c3["⛔ Mark the<br/>run Failed"]
    end
    TRY -. "a step fails or times out" .-> CATCH

    classDef work fill:#E1EDFF,stroke:#2F6FE4,stroke-width:2px,color:#0B1F44
    classDef rescue fill:#FDE8E8,stroke:#D1242F,stroke-width:2px,color:#5C0A0E
    class t1,t2,t3,t4 work
    class c1,c2,c3 rescue
    style TRY fill:#F5F9FF,stroke:#2F6FE4,stroke-width:2px,color:#0B1F44
    style CATCH fill:#FFF6F6,stroke:#D1242F,stroke-width:2px,color:#5C0A0E
```

- The alert names the failed step and links straight to that run.
- The alert never repeats the original email's content.
- Alert subjects start with `ALERT:` and never contain "REQ", so an alert can't trigger the flow again.
- The run is marked **Failed** on purpose, so the run history never shows a handled failure as a success.

### 3. A daily self-check

A flow that never starts can't send its own alert. So a second flow tests the whole chain every day.

```mermaid
sequenceDiagram
    autonumber
    participant HC as ⏰ Daily Health Check
    participant IN as 📧 Inbox
    participant ET as ⚙️ Email to Task
    participant LOG as 🗂️ RequestLog
    HC->>IN: Send "[REQ-0000] Health check"
    IN->>ET: The new email starts the main flow
    ET->>LOG: Log it (Created the first time, Duplicate after that)
    Note over HC: Wait 60 minutes
    HC->>LOG: Was REQ-0000 logged since I started?
    alt Found
        LOG-->>HC: Yes. All good, nothing to do.
    else Not found
        LOG-->>HC: No
        Note over HC: 🚨 Email the owner<br/>"ALERT: Support tracker did not respond"
    end
```

The health check also proves that duplicate blocking still works every day, and it posts nothing in Teams, so nobody gets daily noise.

### 4. Private by default

The SharePoint site is **private**: only its members can open the lists. In test 9, a test account outside the site tried to open them and was refused.

<a id="test-results"></a>

## ✅ Test results

Every test was run for real, with fictional emails. Full details and retests are in [docs/test-log.md](docs/test-log.md).

| # | Test | What it proves | Result |
|:---:|---|---|:---:|
| 1 | `[REQ-1001] Printer not working` | A new request creates one task, logged Created | ✅ |
| 2 | The same email again | A resend is caught: still one task, logged Duplicate | ✅ |
| 3 | `RE: [REQ-1001] Printer not working` | A reply is caught: still one task, logged Duplicate | ✅ |
| 4 | `REQ help please` | No number: no task, logged Needs review | ✅ |
| 5 | `[REQ-12345] Too many digits` | 5 digits aren't cut down to 4: no task, Needs review | ✅ |
| 6 | Forced failure (a missing list) | Alert received, run marked Failed, no task | ✅ |
| 7 | Main flow switched off | The health check sends "did not respond" | ✅ |
| 8 | Two `[REQ-1003]` emails back to back | Exactly one task, even at the same moment | ✅ |
| 9 | An account without access opens the lists | Access refused | ✅ |

<a id="power-bi-report"></a>

## 📊 Power BI report

A one-page report in Power BI Desktop reads both lists and shows open, overdue and completed tasks, plus every email by outcome.

<img src="docs/screenshots/power-bi-report.png" alt="Power BI report: task cards, emails by outcome, and the accuracy check" width="800">

**Accuracy check: passed.** Every task the flow creates should have exactly one `Created` row in the log. The report puts both numbers side by side: **6 flow-created tasks** and **6 Created log rows**. The measures, the connection steps and how each number ties back to the tests are in [docs/power-bi.md](docs/power-bi.md).

<a id="screenshots"></a>

## 📸 Screenshots

Email addresses, message IDs and run links (which contain tenant IDs) are hidden.

<table>
  <tr>
    <td width="50%" valign="top">
      <b>SupportTasks</b>: one task per request number<br><br>
      <img src="docs/screenshots/supporttasks-list.png" alt="SupportTasks list">
    </td>
    <td width="50%" valign="top">
      <b>An alert</b>: test 7, with the main flow off<br><br>
      <img src="docs/screenshots/alert-did-not-respond.png" alt="Did not respond alert email">
      <br><br>
      <b>Access refused</b>: test 9<br><br>
      <img src="docs/screenshots/test9-access-denied.png" alt="You need access page">
    </td>
  </tr>
</table>

<details>
<summary><b>RequestLog</b>: every email and its outcome</summary>
<br>
<img src="docs/screenshots/requestlog-list.png" alt="RequestLog list" width="700">
<br>
The oldest rows were logged before a fix and show the outcome in lowercase. See <a href="docs/build-issues.md">build issues</a>.
</details>

<details>
<summary><b>The main flow</b>: Email to Task, from the trigger down to Catch</summary>
<br>
<img src="docs/screenshots/email-to-task-steps.png" alt="Email to Task flow steps" width="700">
</details>

<details>
<summary><b>The daily health check</b> flow</summary>
<br>
<img src="docs/screenshots/daily-health-check-steps.png" alt="Daily Health Check flow steps" width="600">
</details>

## 🧠 What building it taught me

Every problem met along the way is written up with its cause and fix in [docs/build-issues.md](docs/build-issues.md). The biggest lessons:

- **Check for a red error bar after every Save.** A failed save leaves the old version running, with no other warning.
- **Formulas go in through the expression editor.** Pasted as plain text, a formula is just words, and the flow happily passes the words along.
- **Pick values from the right step.** A field taken from a list makes the designer quietly add a loop around the step.
- **Read the export.** The exported flow definition caught five mistakes that the tests had missed.

## 🧰 Built with

| Part | Used for |
|---|---|
| **Power Automate** (cloud flows) | The two flows: `Email to Task` and `Daily Health Check` |
| **Office 365 Outlook** | The trigger (new email), the health check email and the alerts |
| **SharePoint Online** | The `SupportTasks` and `RequestLog` lists, on a private team site |
| **Microsoft Teams** | Flow bot messages for new tasks and emails that need review |
| **Power BI Desktop** | The report on both lists, with the accuracy check |
| **Microsoft 365 Business Basic** | Standard connectors only, with no premium licence |
| **Git + VS Code** | Docs, test log, exported flow definitions |

<a id="whats-inside"></a>

## 📁 What's inside

```text
power-automate-support-tracker/
├── README.md                  ← you are here
├── docs/
│   ├── flow-design.md         every step and expression of both flows
│   ├── list-schema.md         the two SharePoint lists and their columns
│   ├── test-log.md            test results and retests
│   ├── power-bi.md            the report: measures, connection, accuracy check
│   ├── troubleshooting.md     one-page guide: what to check, who owns what, handover
│   ├── build-issues.md        problems found while building, and the lessons
│   ├── screenshots/           redacted proof
│   └── assets/                the banner
└── src/flows/
    ├── EmailToTask/           exported package of the main flow
    └── DailyHealthCheck/      exported package of the health check
```

Want to try it in your own Microsoft 365 tenant? [src/flows/README.md](src/flows/README.md) explains the placeholders and how to import the packages.

## ⚠️ Known limits

- Emails without `REQ` in the subject are ignored in this demo. A real setup would use a dedicated shared mailbox with no subject filter, so every email is logged.
- If the whole Microsoft 365 account or Power Automate is down, neither flow can send an alert.
- Depending on the licence, a flow that doesn't run for 90 days may be turned off. The daily health check keeps it active.
- The flows are owned by one demo account. A real deployment should use a company-owned account and a shared mailbox (see [handing it over](docs/troubleshooting.md#handing-it-over)).
- This project shows careful data handling. It does **not** make a system HIPAA compliant.

---

<p align="center">
  <sub>Sample project using fictional data. It has not been used with real clients or health information.</sub><br>
  <sub>Built by <a href="https://github.com/johndavecabutaje60-hue">John Dave Cabutaje</a> with Power Automate, SharePoint, Outlook, Teams and Power BI.</sub>
</p>
