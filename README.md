# AutoFlex — Automotive Service Finder Platform

![JavaScript](https://img.shields.io/badge/JavaScript-ES6%2B-F7DF1E?logo=javascript&logoColor=black)
![Firebase](https://img.shields.io/badge/Firebase-Firestore-FFCA28?logo=firebase&logoColor=black)
![GitHub Pages](https://img.shields.io/badge/Demo-Live%20on%20GitHub%20Pages-222?logo=github)
![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)

**AutoFlex** is a responsive web platform designed to centralize automotive service discovery in Romania, connecting car owners with verified repair shops, car washes, and rental providers through a clean search experience and dedicated client/provider dashboards.

🔗 **[Live Demo (GitHub Pages)](https://emilianbalasa.github.io/AutoFlex)**

---

## Preview

| Landing & Service Search | Service Catalog |
| :---: | :---: |
| ![AutoFlex Home](docs/screenshots/home.png) | ![AutoFlex Services](docs/screenshots/services.png) |

---

## Key Features

- **Service & Location Search:** Filter automotive services by keyword, category, and city directly from the landing page (`index.html`, `services.html`).
- **Provider Directory:** Dedicated browsing of registered automotive providers and service offerings (`providers.html`).
- **Role-Based Dashboards:** Separate interfaces for clients (`client-dashboard.html`) and service providers (`provider-dashboard.html`), backed by Firebase Firestore.
- **Authentication & Contact Flows:** Login/registration screens (`login.html`) and contact form handling (`contact.html`, `api/contact-mailer.php`).

---

## Tech Stack

- **Frontend:** HTML5, CSS3, Vanilla JavaScript (ES6+)
- **Backend / Database:** Google Firebase Firestore (`firebase-config.js`, `firestore.rules`, `firestore.indexes.json`)
- **Auxiliary Server Script:** PHP (`api/contact-mailer.php`)
- **Hosting:** GitHub Pages

---

## Architecture & Demo Security Model

The hosted demo runs as a **public, read-only prototype**:
- Firestore security rules (`firestore.rules`) permit read operations for browsing services and providers while blocking client-side writes (`allow write: if false;`) to protect demo data integrity.
- See [FIREBASE-SETUP.md](FIREBASE-SETUP.md) for configuring your own Firebase project if running a writable local instance.

---

## Local Development

```bash
git clone https://github.com/EmilianBalasa/AutoFlex.git
cd AutoFlex
# Serve static files with any local HTTP server, e.g.:
python -m http.server 8000
```

Then open `http://localhost:8000` in your browser.

---

## License & Academic Note

Licensed under the [MIT License](LICENSE).  
*Originally built as a university prototype for Applied Informatics (UNSTPB — FILS).*
