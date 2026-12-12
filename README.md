# AdmitHub: Tamil Nadu College Admissions Portal

## Overview

AdmitHub is a multi-college admission portal built from the original Admission System SRS v1.0. It is a static web application (HTML, CSS, JavaScript) that stores data in browser localStorage, so it runs anywhere and can be deployed free on GitHub Pages.

**Colleges:** SRM, VIT, CEG (Anna University), PSG, SSN, TCE, Velammal, Loyola, MCC, Stella Maris, Presidency.

> Seats, cut-offs, fees and dates are sample data. Not affiliated with any listed institution.

## Run Locally

Unzip the project and open `index.html`, or run:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Host on GitHub Pages

```bash
git init && git add . && git commit -m "AdmitHub" && git branch -M main
git remote add origin https://github.com/<user>/admithub.git && git push -u origin main
```

Repository **Settings > Pages > Source: GitHub Actions**. Live at `https://<user>.github.io/admithub/`.

## Logins

| Role          | Email                                                                                                                  | Password   |
| ------------- | ---------------------------------------------------------------------------------------------------------------------- | ---------- |
| Admin         | admin@admithub.edu                                                                                                     | admin123   |
| Officer       | officer@admithub.edu                                                                                                   | officer123 |
| Accounts      | accounts@admithub.edu                                                                                                  | acc123     |
| College Heads | hod.srm, hod.vit, hod.ceg, hod.psg, hod.ssn, hod.tce, hod.vec, hod.loyola, hod.mcc, hod.stella, hod.pres @admithub.edu | hod123     |

Applicants register themselves (OTP shown on screen in demo mode).

## Workflow

Register (OTP) → Apply (3 ranked college-programme choices, documents) → Pay fee → Officer verifies → Merit → Rank lists → Allotment rounds → College head approves → Accept / Upgrade / Decline → Admission fee → Admission letter → CSV export for SIS.

**Demo:** Admin > "Load 60 demo applicants" → Officer > "Run allotment round" → each College Head > "Approve all".

## Contributors

<table>
  <tr>
    <td align="center">
      <a href="https://github.com/surya-vec12">
        <img src="https://avatars.githubusercontent.com/u/351752823?v=4" width="100" height="100" alt="Surya"/><br />
        <sub><b>surya-vec12</b></sub>
      </a>
    </td>
    <td align="center">
      <a href="https://github.com/Surya-1210">
        <img src="https://avatars.githubusercontent.com/u/174803690?v=4" width="100" height="100" alt="Surya"/><br />
        <sub><b>Surya-1210</b></sub>
      </a>
    </td>
  </tr>
</table>
