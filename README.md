# AutoQuality

An **Integrated Quality Management System (QMS)** for manufacturing enterprises, covering Metrology Calibration, Layered Process Audit (LPA), Deviation Management, 8D/PDCA, Jidoka, Incoming/Process Quality Control (IQC/PQC), SPC (Statistical Process Control), and Controlled Document Management. The backend is built on Spring Boot 3 + Flowable workflow engine, and the frontend is developed with Vue 3 + Element Plus, supporting Chinese/English interfaces and ONLYOFFICE online editing.

---

## Online Demo

| Item | Content |
|------|---------|
| URL | [https://www.autoquality.cn:10009/](https://www.autoquality.cn:10009/) |
| Username | `demouser` |
| Password | `111111` |

> The demo environment is provided for functional experience only. Please do not enter sensitive or production data.

---

## Feature Modules

| Module | Description |
|--------|-------------|
| **System Management** | Users, roles, menus, organizational structure (Company/Plant/Department/Workshop/Production Line), RBAC dynamic permissions |
| **Metrology Calibration** | Gauge register, calibration type/status/supplier, expiration reminders, calibration records and certificate attachments; supports MSA (Measurement System Analysis) |
| **Layered Process Audit (LPA)** | Audit plans, on-site audit execution, questionnaires/checklists/procedures/team configuration, non-conformance tracking and closure |
| **Deviation Management** | Full lifecycle deviation initiation, review, approval, and closure (Flowable), task list and statistical dashboard |
| **8D / PDCA** | Structured 8D (Problem Description → Containment → Root Cause/5Why → Permanent Corrective Action → Prevention → Closure), action item tracking and dashboard; optional DeepSeek AI-assisted analysis |
| **Jidoka** | Production line abnormality reporting, approval workflow, production line/location group configuration and dashboard |
| **Document Management** | Folder tree, version control, ACL, approval and release workflow; ONLYOFFICE online preview/editing |
| **Incoming Quality Control (IQC)** | Material master list, inspection plan WI, task execution, history query, GB/T 2828 sampling, SPC control charts |
| **Process Quality Control (PQC)** | In-process inspection plan and execution, sampling rules, query and statistics |
| **SPC** | Control charts and statistical analysis based on IQC/PQC measurement points |
| **Workbench** | Homepage cross-module task aggregation (Deviation / Jidoka / Documents, etc.) |

---

## Technology Stack (Frontend)

| Item | Description |
|------|-------------|
| Framework | Vue 3, Vite 6, Element Plus, Vuex, Vue Router, vue-i18n |
| Demo Data | Built-in Axios Mock (`src/mocks/`) |

The backend Spring Boot source code and APIs are **not included** in this open-source package. See `autoquality-java/README.md` for details.

---

## Quick Start

### Environment Requirements

- Node.js **18+** (LTS recommended)

### Start Frontend Demo

```bash
cd autoquality-vue
npm install
npm run dev
Open the local address shown in the terminal (usually http://localhost:5173).

Item	Content
Demo Account	demo / demo (any non-empty username/password works)
Mock is enabled by default (unless VITE_OSS_DEMO is set to false). No MySQL, Redis, or backend service is required.

Build
bash
cd autoquality-vue
npm run build
Directory Structure
text
AutoQuality/
├── autoquality-vue/     # Frontend demo (main content of this open-source package)
│   ├── src/mocks/       # Static menus and HTTP Mock
│   └── src/views/       # UI shells (business logic has been removed)
└── autoquality-java/    # Backend placeholder README (core source code not open-sourced)
Contributing
Contributions from quality, manufacturing, and IT professionals are welcome to help improve this project.

If you are interested in development or business collaboration, please contact us via WeChat Official Account:

WeChat Official Account ID: gh_a6c9ec36fd3c

Before submitting an Issue / PR, we recommend describing your use case (industry, factory scale, focus modules) to help us align priorities.

Acknowledgements
This project has been continuously refined through quality management practices in manufacturing enterprises. We extend our gratitude to the frontline quality engineers and IT colleagues for their feedback and suggestions.
