<div align="center">

# 🧬 GEB, SUST · CGPA Tracker

**A domain-tailored academic progress, trajectory & faculty-attribution workbench for Genetic Engineering & Biotechnology at Shahjalal University of Science and Technology**

[![Live Demo](https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-0f9d8a?style=for-the-badge)](https://SaadRahman-SR.github.io/cgpa/)
[![Stack](https://img.shields.io/badge/Architecture-Single--File%20HTML%2FCSS%2FJS-1e5aa8?style=for-the-badge)](#architecture--tech-stack)
[![Backend](https://img.shields.io/badge/Sync-Firebase%20Auth%20%26%20Firestore-d97706?style=for-the-badge)](#cloud-sync--data-privacy)

</div>

> **First-project note:** Built as my very first software project as an undergraduate in **Genetic Engineering & Biotechnology (GEB), SUST**, with AI assistance (Claude) for rapid iteration, UI polish, and debugging. Designed to turn a real departmental need into something clean, auditable, and genuinely useful.

---

## ✨ Features
 
| | |
|---|---|
| 📊 **Dashboard** | CGPA ring, latest SGPA, degree-completion progress, theory vs lab GPA, and a "room to improve" list |
| 📈 **Charts** | SGPA vs CGPA trend, credits per semester, grade distribution |
| 🗂️ **Semesters** | Pre-loaded 8-semester GEB syllabus; add, edit or delete courses and grades |
| 👩‍🏫 **Faculty analytics** | Workload, theory vs lab credits, solo vs co-taught courses, average GPA per teacher |
| 🎯 **Target planner** | Enter a target CGPA and see the SGPA you need in the remaining credits |
| 📄 **PDF report** | One-click export of a full academic report with charts |
| 💾 **Backup / restore** | Export and import your data as JSON |
| 🌙 **Dark mode & mobile** | Responsive layout that follows your system theme |

---

## Visual Preview

| Dashboard & Trends | Faculty Workload Analytics |
| :---: | :---: |
| ![Dashboard](screenshots/dashboard.png) | ![Faculty Analytics](screenshots/faculty.png) |
| *Degree completion, SGPA vs. CGPA, grade mix* | *50/50 vs. full credit, Theory/Lab split, `n = 1` flags* |

| Semester Workspace | Target Trajectory & PDF Export |
| :---: | :---: |
| ![Semesters](screenshots/semesters.png) | ![Planner](screenshots/planner.png) |
| *8-semester GEB syllabus & custom GPAs* | *Scenario fan chart + jsPDF transcript report* |

---

## Architecture & Tech Stack

```text
SaadRahman-SR/cgpa/
├── index.html          # Self-contained UI, GEB syllabus seed, GPA/faculty math, PDF & sync logic
├── README.md
└── screenshots/        # Optional UI captures for repository showcase
