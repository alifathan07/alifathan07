
<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&height=180&section=header&text=ALI%20FATHAN&fontSize=48&fontColor=E8EDF2&animation=fadeIn&fontAlignY=42&desc=SOFTWARE%20ENGINEER%20%2F%2F%20BUILDER%20%2F%2F%20SHIPPER&descSize=12&descColor=C2793E&descAlignY=64&color=0:080C12,50:101722,100:1B2735" />

<br>

<img width="100%" src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&size=16&duration=3000&pause=900&color=C2793E&center=true&vCenter=true&width=600&lines=I+build+software+for+real+businesses.;I+design+systems+from+the+ground+up.;I+build.+Ship.+Improve." />

<br><br>

### `ALI / FATHAN`

**Full-Stack Developer · Backend-Focused Product Builder**

I build software that solves real business problems.

Not just demos. Not just tutorials.

**Real requirements → engineered systems → real products.**

`⌖ Casablanca, Morocco`

<br>

```text
╭────────────────────────────────╮
│  SYSTEM STATUS                 │
│                                │
│  ● PRODUCT BUILDER             │
│                                │
│  CONFONDA ERP       SHIPPED    │
│  ENMAE PAIE         DEVELOPED  │
│  ENMAE LICENSING    DEVELOPED  │
│                                │
│  FOCUS: SOFTWARE PRODUCTS      │
│  NEXT: PRODUCTIZATION          │
╰────────────────────────────────╯
```

<br>

<a href="https://github.com/alifathan07">
<img src="https://img.shields.io/badge/EXPLORE_MY_WORK-0B1017?style=for-the-badge&logo=github&logoColor=E8EDF2" alt="GitHub" />
</a>
<a href="mailto:alifathan0210@gmail.com">
<img src="https://img.shields.io/badge/GET_IN_TOUCH-C2793E?style=for-the-badge&logo=gmail&logoColor=0B1017" alt="Email" />
</a>

<br><br>

`FULL-STACK` · `BACKEND` · `SYSTEM DESIGN` · `BUSINESS SOFTWARE` · `PRODUCTS`

</div>

---

<div align="center">

## `01 / WHAT I'VE SHIPPED`

### CONFONDA ERP

**A real ERP. Built for a real construction company.**

</div>

I built Confonda ERP to replace fragmented manual workflows with one connected business management system.

It is used for actual day-to-day operations. This wasn't built as a portfolio piece.

**Core modules:**

- Purchasing & supplier management
- Treasury & payments
- Sales & invoicing
- Construction site management
- Cash management
- Users & permissions
- Dashboards & reporting
- PDF & Excel generation
- Email & WhatsApp notifications
- Mobile / API integration

**System workflow:**

```text
CONFONDA / ERP

PURCHASING
     ↓
SUPPLIERS
     ↓
PROJECTS
     ↓
TREASURY
     ↓
CASH FLOW
     ↓
REPORTING

STATUS: SHIPPED
STATUS: IN USE
```

**Technology:**

`Node.js` `Express 5` `Prisma` `MySQL` `MariaDB` `EJS`

<div align="center">

`REAL BUSINESS` · `REAL USERS` · `REAL REQUIREMENTS`

</div>

---

<div align="center">

## `02 / SOFTWARE PRODUCT`

### ENMAE PAIE

**Moroccan Payroll Management System**

<img width="100%" src="https://img.shields.io/badge/PRODUCT-MOROCCAN_PAYROLL-C2793E?style=for-the-badge" />

</div>

A payroll management system designed around real Moroccan accounting and payroll workflows.

The goal is to turn complex payroll calculations and administrative processes into a reliable desktop application for Moroccan businesses and accounting professionals.

### CORE FEATURES

**01 / Employee Management**
- Employee records and information
- Contract and employment details
- Salary configuration
- Employee lifecycle management

**02 / Payroll Engine**

Built around Moroccan payroll rules and calculations:

- CNSS contributions
- AMO contributions
- Professional expenses deductions
- Seniority bonuses
- Family allowances
- Absences and bonuses
- Income tax (IR)
- Cumulative payroll calculations
- Net salary calculation

**03 / Payroll Documents & Reporting**

- Automated payslip generation
- Payroll statements
- CNSS reporting
- State 9421
- DGI Simpl-IR EDI integration
- PDF and Excel exports

**04 / Desktop Architecture**

A local-first desktop application designed to keep sensitive payroll information on the customer's machine.

```text
             ENMAE PAIE
                  │
                  ▼
           ELECTRON DESKTOP
                  │
                  ▼
            EXPRESS SERVER
                  │
          ┌───────┴────────┐
          ▼                ▼
      PAYROLL ENGINE    EJS UI
          │
          ▼
       SQLITE DB
          │
          ▼
   LOCAL PAYROLL DATA
```

**Technology:**

`Electron` `Node.js` `Express 5` `EJS` `Prisma` `SQLite` `JavaScript`

<div align="center">

**CORE DEVELOPMENT COMPLETED**

`MOROCCAN PAYROLL` · `LOCAL-FIRST ARCHITECTURE` · `DESKTOP SOFTWARE`

</div>

---

<div align="center">

## `03 / BACKEND INFRASTRUCTURE`

### ENMAE LICENSING

**Independent License Management & Device Authorization System**

<img width="100%" src="https://img.shields.io/badge/PROJECT-LICENSING_INFRASTRUCTURE-C2793E?style=for-the-badge" />

</div>

Building a desktop product is not only about developing its features. It also requires infrastructure to manage customers, subscriptions, devices and access.

Enmae Licensing is an independent backend service designed to manage and secure software licenses for Enmae desktop applications.

### SYSTEM ARCHITECTURE

```text
             ENMAE PAIE
            DESKTOP APP
                 │
                 ▼
          DEVICE ACTIVATION
                 │
                 ▼
          LICENSING API
                 │
                 ▼
          LICENSE BACKEND
                 │
        ┌────────┼────────┐
        ▼        ▼        ▼
     LICENSE   DEVICE   CUSTOMER
     CONTROL   CONTROL  MANAGEMENT
        │        │        │
        └────────┼────────┘
                 │
                 ▼
          SIGNED RESPONSES
                 │
                 ▼
          DESKTOP VALIDATION
```

### IMPLEMENTED CAPABILITIES

**01 / License Management**

- Customer management
- License creation and assignment
- License expiration
- Suspend and revoke licenses
- Reactivate licenses
- License event tracking

**02 / Device Management**

- Device activation
- Device identification
- Device limits
- Device replacement and deactivation
- Device activity tracking
- License-to-device association

**03 / Cryptographic Security**

- Ed25519 digital signatures
- Signed device certificates
- Server-signed synchronization responses
- Device-specific authorization
- Certificate-based offline verification

**04 / Offline Licensing**

- Local license verification
- Synchronization and grace periods
- Per-device synchronization sequence
- Offline access checks
- Anti-rollback synchronization anchor

**05 / Desktop Integration**

- Automatic desktop activation
- Backend license verification
- Subscription enforcement
- Remote license status synchronization
- Licensing checks integrated into protected application routes

**06 / Administration**

- Customer management
- License management
- Device management
- Payment records
- License events and activity tracking

### ARCHITECTURE & TECHNOLOGY

```text
DESKTOP APPLICATION
Electron + Express + SQLite
          │
          │ HTTPS API
          ▼
LICENSING BACKEND
Express 5 + Prisma
          │
          ▼
     MYSQL / MARIADB
          │
          ▼
ADMIN DASHBOARD
EJS + Clerk Authentication
```

**Technology:**

`Node.js` `Express 5` `Prisma` `MySQL` `Electron` `SQLite` `Ed25519` `Clerk`

The desktop application keeps payroll data locally, while the independent licensing backend handles authorization and license management.

<div align="center">

**A SEPARATE LICENSING SERVICE. NOT JUST A LICENSE KEY CHECK.**

</div>

---

<div align="center">

## `04 / THE STACK`

<br>

<img width="100%" src="https://skillicons.dev/icons?i=nodejs,express,js,mysql,sqlite,prisma,electron,html,css,jquery,git,github,vscode,postman&perline=4" alt="Technology stack" />

</div>

---

<div align="center">

## `05 / HOW I BUILD`

<br>

</div>

```text
       REAL PROBLEM
            │
            ▼
       REQUIREMENTS
            │
            ▼
        DATA MODEL
            │
            ▼
      ARCHITECTURE
            │
            ▼
      BUSINESS LOGIC
            │
            ▼
           API
            │
            ▼
            UI
            │
            ▼
       INTEGRATION
            │
            ▼
        REAL USERS
            │
            ▼
         FEEDBACK
            │
            ▼
         IMPROVE
            │
            └──────────────↻
```

<div align="center">

I care less about collecting technologies and more about understanding the path from

**problem → architecture → product.**

</div>

---

<div align="center">

## `06 / PHILOSOPHY`

<br>

### LEARN

Understand the system.

### BUILD

Solve the real problem.

### SHIP

Put it in production.

### IMPROVE

Listen. Iterate. Repeat.

</div>

```js
const philosophy = {
  learn: "understand the system",
  build: "solve the real problem",
  ship: "put it in production",
  feedback: "listen to users",
  improve: "repeat",
};
```

---

<div align="center">

## `07 / DIRECTION`

<br>

```text
SOFTWARE DEVELOPMENT
          ↓
   BUSINESS SYSTEMS
          ↓
    REAL PRODUCTS
          ↓
  PRODUCT OWNERSHIP
          ↓
   SUSTAINABLE BUSINESS
```

<br>

### The goal isn't to know thirty frameworks.

### The goal is to understand a real problem,

### engineer the solution,

### build the product,

### ship it,

### and create something people pay for.

</div>

---

<div align="center">

## `08 / CURRENT FOCUS`

<br>

**PRODUCT DEVELOPMENT**

Enmae Paie & Licensing

<br>

**SHIPPED**

Confonda ERP

<br>

**ENGINEERING**

Backend architecture & system design

<br>

**LEARNING**

Data structures & engineering fundamentals

<br>

**NEXT**

Productization & growth

<br><br>

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&height=120&section=footer&color=0:1B2735,50:101722,100:080C12" />

## BUILD. SHIP. IMPROVE.

`one real system at a time.`

<br>

<a href="mailto:alifathan0210@gmail.com">GET IN TOUCH</a>
&nbsp; · &nbsp;
<a href="https://github.com/alifathan07">GITHUB</a>

<br><br>

<sub>© ALI FATHAN</sub>

</div>
