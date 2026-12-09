
<div align="center">

# ⚡ DIVYABHARATHI V

### DEVELOPER COMMAND CENTER

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=19&pause=1200&color=00F7FF&center=true&vCenter=true&width=800&lines=DEVELOPER+COMMAND+CENTER;BUILDING+WITH+HTML+CSS+%26+JAVASCRIPT;CREATIVE+THINKING+%7C+TECHNICAL+EXECUTION;A+PORTFOLIO+POWERED+BY+CODE" alt="Typing SVG"/>

<br/>

![Portfolio](https://img.shields.io/badge/PROJECT-Developer%20Portfolio-00F7FF?style=for-the-badge)
![HTML](https://img.shields.io/badge/HTML5-Frontend-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS3-Styling-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Responsive](https://img.shields.io/badge/Design-Responsive-8A2BE2?style=for-the-badge)

<br/>

**A personal developer portfolio designed as a modern digital command center.**

</div>

---

## 🧬 01 | PROJECT OVERVIEW

**Divyabharathi V — Developer Command Center** is a responsive, resume-grounded static portfolio built using:

- HTML
- CSS
- Vanilla JavaScript

The portfolio presents profile information, education, technical skills, projects, certifications, and journey data through a centralized content system.

It is designed to run directly in a browser without a build step, package installation, or server-side backend.

<blockquote>
⚡ <b>Project Philosophy</b><br/>
A lightweight, maintainable portfolio with a centralized content source and a responsive user interface.
</blockquote>

---

## ✨ 02 | CORE HIGHLIGHTS

<details open>
<summary><b>💻 Frontend Architecture</b></summary>

- Built with HTML, CSS, and vanilla JavaScript.
- No frontend framework required.
- No build step.
- No package installation.
- Static browser-based execution.

</details>

<details open>
<summary><b>📱 Responsive Portfolio</b></summary>

- Responsive page structure.
- Browser-based access.
- Suitable for local preview.
- VS Code Live Server support.

</details>

<details open>
<summary><b>🗂️ Centralized Content Management</b></summary>

- Single data source in `js/data.js`.
- Profile information.
- Education details.
- Skills.
- Projects.
- Certifications.
- Journey data.

</details>

<details open>
<summary><b>📄 Resume Integration</b></summary>

- Dedicated resume asset location.
- Resume action links.
- Configurable resume references.
- Original resume PDF required.

</details>

---

## 🏗️ 03 | PROJECT ARCHITECTURE

```mermaid
flowchart TD
    A["👤 Developer"] --> B["🗂️ js/data.js"]
    B --> C["Profile Data"]
    B --> D["Education"]
    B --> E["Skills"]
    B --> F["Projects"]
    B --> G["Certifications"]
    B --> H["Journey Data"]

    C --> I["🌐 index.html"]
    D --> I
    E --> I
    F --> I
    G --> I
    H --> I

    J["🎨 CSS"] --> I
    K["⚙️ JavaScript"] --> I
    L["📄 Resume PDF"] --> I

    I --> M["💻 Browser Portfolio"]
```

### Architecture Principles

| Component | Responsibility |
|:---|:---|
| `index.html` | Portfolio page structure |
| CSS | Visual design and responsive styling |
| `js/data.js` | Centralized portfolio content |
| `js/script.js` | Portfolio interactions and resume-link handling |
| `assets/resume/` | Location for the original resume PDF |

---

## 📂 04 | PROJECT STRUCTURE

```text
Divyabharathi-Portfolio/
│
├── index.html
│
├── css/
│   └── styles.css
│
├── js/
│   ├── data.js
│   └── script.js
│
├── assets/
│   └── resume/
│       └── [Original Resume PDF]
│
└── README.md
```

<blockquote>
📌 The resume PDF shown above is a placeholder description, not an existing file. Add the original PDF when it becomes available.
</blockquote>

---

## 🚀 05 | RUN LOCALLY

No installation or build process is required.

### Method 1 — Open in Browser

1. Download or clone the project.
2. Open the project folder.
3. Locate `index.html`.
4. Double-click the file.
5. The portfolio opens in your default browser.

### Method 2 — VS Code Live Server

1. Open the project folder in Visual Studio Code.
2. Install the Live Server extension if it is not already installed.
3. Open `index.html`.
4. Right-click and select **Open with Live Server**.

<blockquote>
⚡ <b>No Backend Required</b><br/>
The portfolio is a static frontend project and does not require a server-side application.
</blockquote>

---

## 📝 06 | UPDATE PORTFOLIO CONTENT

The file `js/data.js` is the single source of truth for the portfolio content.

Edit this file to update:

| Content | Source |
|:---|:---|
| 👤 Profile | `js/data.js` |
| 🎓 Education | `js/data.js` |
| 🧠 Skills | `js/data.js` |
| 💻 Projects | `js/data.js` |
| 📜 Certifications | `js/data.js` |
| 🛤️ Journey | `js/data.js` |

### Content Update Workflow

```mermaid
flowchart LR
    A["Open js/data.js"] --> B["Edit Portfolio Data"]
    B --> C["Save Changes"]
    C --> D["Refresh Browser"]
    D --> E["Updated Portfolio"]
```

**Important:** Keep portfolio content grounded in verified information. Do not add unsupported achievements, project capabilities, certifications, or statistics.

---

## 📄 07 | RESUME INTEGRATION

The original resume PDF was not available when this portfolio was created.

To enable resume actions:

1. Obtain the original resume PDF.
2. Place it inside `assets/resume/`.
3. Update the resume links in `index.html`.
4. Update the resume links in `js/script.js`.
5. Test the resume actions in the browser.

### Expected Asset Location

```text
assets/
└── resume/
    └── original-resume.pdf
```

<blockquote>
⚠️ <b>Resume Integrity</b><br/>
Do not generate, fabricate, or substitute an invented resume. Use only the original resume PDF.
</blockquote>

---

## 🛠️ 08 | TECHNOLOGY STACK

<div align="center">

| Technology | Usage |
|:---|:---|
| <img src="https://skillicons.dev/icons?i=html" width="25"/> HTML5 | Page structure |
| <img src="https://skillicons.dev/icons?i=css" width="25"/> CSS3 | Visual presentation |
| <img src="https://skillicons.dev/icons?i=js" width="25"/> JavaScript | Interactions and content handling |
| <img src="https://skillicons.dev/icons?i=vscode" width="25"/> VS Code | Development environment |
| Browser | Portfolio execution |

</div>

---

## 🔍 09 | DESIGN & CONTENT PRINCIPLES

| Principle | Implementation |
|:---|:---|
| Responsive Design | Layout adapts to different screen sizes |
| Maintainability | Centralized portfolio data |
| Simplicity | No build tools or package installation |
| Accuracy | Resume-grounded descriptions |
| Transparency | No invented profile information |
| Portability | Runs directly in a browser |

### Factual Content Policy

The portfolio is based only on information supplied in the provided brief.

The following details have not been fabricated:

- Profile photographs.
- Certificate issuers or dates.
- Project deployment claims.
- GitHub statistics.
- Unsupported project descriptions.
- Resume content.

---

## 🔄 10 | DEVELOPMENT WORKFLOW

```mermaid
flowchart TD
    A["💡 Portfolio Content"] --> B["📝 Update Data"]
    B --> C["🎨 Frontend Presentation"]
    C --> D["⚙️ JavaScript Interactions"]
    D --> E["🌐 Browser Preview"]
    E --> F{"Content Correct?"}
    F -->|No| B
    F -->|Yes| G["🚀 Portfolio Ready"]
```

---

## 🎯 11 | PROJECT SUMMARY

<div align="center">

### DIVYABHARATHI V — DEVELOPER COMMAND CENTER

**DESIGN → DEVELOP → ORGANIZE → PRESENT**

A lightweight, responsive developer portfolio built with HTML, CSS, and vanilla JavaScript.

<br/>

![Static Website](https://img.shields.io/badge/Architecture-Static%20Website-00F7FF?style=flat-square)
![No Build](https://img.shields.io/badge/Build%20Step-Not%20Required-00C896?style=flat-square)
![No Backend](https://img.shields.io/badge/Backend-Not%20Required-8A2BE2?style=flat-square)
![Content](https://img.shields.io/badge/Content-Centralized-1572B6?style=flat-square)

<br/>

**One portfolio. One content source. One developer identity.**

</div>

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:050816,50:101B40,100:00F7FF&height=3&section=footer" width="100%"/>

### ⚡ DIVYABHARATHI V

`CODE • CREATE • BUILD • EVOLVE`

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=14&pause=1500&color=00F7FF&center=true&vCenter=true&width=600&lines=TURNING+IDEAS+INTO+INTERFACES.;BUILDING+WITH+PURPOSE.;ALWAYS+LEARNING.+ALWAYS+BUILDING." alt="Footer Typing SVG"/>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:00F7FF,50:101B40,100:050816&height=110&section=footer" width="100%"/>

</div>
