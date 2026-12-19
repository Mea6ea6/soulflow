<div align="center">
  <img src="public/favicon.svg" width="88" alt="SoulFlow icon">

# SoulFlow
**A local-first workspace for psychologists and psychiatrists: clients, sessions, calendar and documents, encrypted in the browser.**

[![Live demo](https://img.shields.io/badge/Live%20demo-open-111827?style=for-the-badge)](https://soulflow-six.vercel.app)

![React](https://img.shields.io/badge/React_19-20232A?style=flat&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat&logo=tailwindcss&logoColor=white)
![TipTap](https://img.shields.io/badge/TipTap-0F172A?style=flat)
![IndexedDB](https://img.shields.io/badge/Dexie%20%2F%20IndexedDB-2563EB?style=flat)

<img src="docs/screenshots/home-desktop.png" width="720" alt="SoulFlow home screen">
</div>

## About
SoulFlow is a personal pet project: a single-page app for a practitioner who wants to keep client records, session dates and notes on their own device. There is no backend — all data lives in the browser's IndexedDB and is encrypted with a key derived from a master password. It is not a certified medical product; the one-time-code step at sign-up is a stub for development.

## Screenshots
All screenshots use invented demo data.

| Sign up | Clients | Calendar |
| --- | --- | --- |
| <img src="docs/screenshots/auth-desktop.png" width="260" alt="Registration screen"> | <img src="docs/screenshots/clients-desktop.png" width="260" alt="Clients list"> | <img src="docs/screenshots/calendar-desktop.png" width="260" alt="Month calendar with events"> |

| Editor (light) | Editor (dark page) | Midnight theme |
| --- | --- | --- |
| <img src="docs/screenshots/editor-desktop.png" width="260" alt="Document editor"> | <img src="docs/screenshots/editor-dark-desktop.png" width="260" alt="Document editor, dark page"> | <img src="docs/screenshots/home-midnight-desktop.png" width="260" alt="Home in the Midnight theme"> |

| Mobile: home | Mobile: calendar | Mobile: clients |
| --- | --- | --- |
| <img src="docs/screenshots/home-mobile.png" width="150" alt="Home, mobile"> | <img src="docs/screenshots/calendar-mobile.png" width="150" alt="Calendar, mobile"> | <img src="docs/screenshots/clients-mobile.png" width="150" alt="Clients, mobile"> |

## Features
- **Accounts on one device:** register with email and a master password; several local accounts, per-account data.
- **Encryption:** data is stored in IndexedDB as encrypted records. The master password is stretched with PBKDF2 (600,000 iterations) into a key-encryption key that wraps a random AES-GCM 256-bit data key (envelope encryption, Web Crypto API).
- **Recovery:** one-time backup codes are shown after sign-up and can be used to reset the master password.
- **Clients:** add, edit, archive and delete clients; contact details, notes, session dates and per-client documents.
- **Calendar:** month and week views, client or personal events, notes, optional reminders.
- **Documents:** TipTap rich-text editor with slash commands, tables and task lists, autosave, a light/dark page toggle and templates (blank, SOAP, DAP, BIRP, GIRP, PIRP).
- **Export / import:** export to TXT, PDF (jsPDF) and DOCX (docx); import PDF (pdf.js) and DOCX (mammoth) files, which open read-only.
- **Backups and sync:** optional backups to a local folder via the File System Access API (supported browsers only) and optional Google Drive sync (uses the `drive.appdata` scope, i.e. a hidden app folder).
- **Search** across clients and documents, and a profile page with simple statistics.
- **Themes:** Azure, Midnight and Onyx.
- **Languages:** English, Russian, Spanish and French (react-i18next).
- Responsive layout with a mobile drawer menu.

## Tech stack
- React 19, TypeScript, Vite
- Tailwind CSS 4, Motion, Phosphor and Lucide icons
- Dexie (IndexedDB), Web Crypto API
- TipTap, jsPDF, docx, pdf.js, mammoth
- react-i18next

## Project structure
```
src/
  components/   # UI: modals, sidebar, calendar, document editor, auth widgets
  pages/        # Home, Clients, Calendar, Documents, editor, Search, Profile, Settings, Login
  context/      # auth, theme, sync, backup, notifications providers
  hooks/        # auth, encryption, DB, autosave
  db/           # Dexie database schema
  utils/        # encryption, import/export, Google Drive sync, backups
  i18n/         # en / ru / es / fr translations
  styles/       # theme tokens (Azure, Midnight, Onyx)
public/         # favicon
docs/           # screenshots
```

## Getting started
```bash
npm install
npm run dev       # development server
npm run build     # type-check and production build into dist/
npm run preview   # serve the production build
```
Google Drive sync is optional; the OAuth client ID is configured in `src/config/googleAuth.ts`.

## Notes
Personal pet project, not affiliated with any clinic or vendor. Do not use it for real patient data without your own security review.
