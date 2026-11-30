<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/header-light.svg">
  <img alt="Marouan Tadoumant — Data Science Graduate · Computer Systems Engineering · Python & Backend Development" src="./assets/header-light.svg" width="100%">
</picture>

<p align="center">
  <b>English</b> &nbsp;·&nbsp; <a href="#version-française">Français</a>
</p>

I build Python services that collect, structure and serve data — from web data extraction and REST APIs to dashboards and containerised deployment.

## About me

I hold a Master's degree in Data Science and a Bachelor's degree in Computer Systems Engineering from SUPMTI. My work sits where data meets software engineering: I design backend services with FastAPI and Flask, automate data collection with Playwright and Selenium, and turn raw datasets into clear, usable interfaces.

I care about clean architecture, tested code and documentation that lets someone else run a project in minutes. I am looking for roles as a **Data Engineer**, **Python Developer** or **Software Engineer**.

## Education

| Degree | Institution |
| :--- | :--- |
| Master's Degree in Data Science | SUPMTI |
| Bachelor's Degree in Computer Systems Engineering | SUPMTI |

## Technical skills

Every item below is used in at least one of my projects.

| Area | Technologies |
| :--- | :--- |
| Languages | Python · JavaScript · SQL · PHP |
| Backend & APIs | FastAPI · Flask · REST APIs · JWT authentication · Pydantic |
| Data extraction | Playwright · Selenium · lxml / XPath · httpx |
| Databases | PostgreSQL · MySQL · SQLite · SQLAlchemy |
| Frontend & visualisation | React · Vite · Tailwind CSS · Chart.js |
| Testing & delivery | pytest · Docker · GitHub Actions · Fly.io · Vercel |

## Selected projects

### Morocco 2021 Communal Elections Dashboard

An interactive Arabic (right-to-left) dashboard of Morocco's 2021 communal election results, from region down to commune.

- Cascading filters: region → province → commune
- Key figures: elected officials, seats, parties, level of analysis
- Seat distribution by party (bar and doughnut charts), gender, age and education breakdowns
- Drill-down table of results for the selected area

**Stack:** JavaScript · Chart.js · HTML/CSS · JSON data prepared from an Excel source file  
**Repository:** [github.com/tadoumant/elections-dashboard](https://github.com/tadoumant/elections-dashboard)

### AI XPath Generator

A FastAPI service that generates ready-to-use XPath or JSONPath extraction templates for any events website from a single URL.

- Classifies sites as static HTML, API, JavaScript-rendered or hybrid
- Renders single-page apps with Playwright and captures their XHR/fetch traffic to find the real data endpoints
- Detects repeated content cards in the DOM and tests candidate selectors for each field
- Optional LLM-assisted field mapping, with a pure-heuristic fallback
- Layered architecture, Pydantic models, pytest suite with realistic fixtures, Docker setup

**Stack:** Python · FastAPI · Pydantic · httpx · lxml · Playwright · pytest · Docker  
**Repository:** private — walkthrough available on request

### Roadside-Assistance Platform (client project)

A full-stack web platform for a roadside-assistance and ambulance service: public website, emergency requests and an administration back-office.

- REST API with about 45 endpoints across 9 Flask blueprints
- JWT-protected admin dashboard for services, activities, partners, videos, contacts, emergencies and users
- Telegram notifications to staff when an emergency request is submitted
- PostgreSQL in production, Docker image and automated deployment to Fly.io with GitHub Actions
- React single-page frontend built with Vite and Tailwind CSS, deployed on Vercel

**Stack:** Python · Flask · SQLAlchemy · PostgreSQL · JWT · React · Tailwind CSS · Docker · GitHub Actions  
**Repository:** private client work — details on request

## Professional interests

Data engineering and data pipelines · Web data extraction · Backend and API design · Data visualisation · Applied machine learning

<!--
## Contact
Add verified links only, for example:
- LinkedIn: https://www.linkedin.com/in/<your-handle>
- Email: <professional address>
-->

---

## Version française

<details>
<summary><b>Lire en français</b></summary>

<br>

Je conçois des services Python qui collectent, structurent et exposent des données — de l'extraction de données web et des API REST jusqu'aux tableaux de bord et au déploiement conteneurisé.

**Diplômé en Data Science · Ingénierie des Systèmes Informatiques · Développement Python & Backend**

### À propos

Je suis titulaire d'un Master en Data Science et d'une Licence en Ingénierie des Systèmes Informatiques de SUPMTI. Mon travail se situe à la rencontre de la donnée et du génie logiciel : je conçois des services backend avec FastAPI et Flask, j'automatise la collecte de données avec Playwright et Selenium, et je transforme des jeux de données bruts en interfaces claires et exploitables.

J'attache de l'importance à une architecture propre, à un code testé et à une documentation qui permet à quelqu'un d'autre de lancer un projet en quelques minutes. Je recherche un poste de **Data Engineer**, **Développeur Python** ou **Ingénieur Logiciel**.

### Formation

| Diplôme | Établissement |
| :--- | :--- |
| Master en Data Science | SUPMTI |
| Licence en Ingénierie des Systèmes Informatiques | SUPMTI |

### Compétences techniques

Chaque élément ci-dessous est utilisé dans au moins un de mes projets.

| Domaine | Technologies |
| :--- | :--- |
| Langages | Python · JavaScript · SQL · PHP |
| Backend & API | FastAPI · Flask · API REST · Authentification JWT · Pydantic |
| Extraction de données | Playwright · Selenium · lxml / XPath · httpx |
| Bases de données | PostgreSQL · MySQL · SQLite · SQLAlchemy |
| Frontend & visualisation | React · Vite · Tailwind CSS · Chart.js |
| Tests & livraison | pytest · Docker · GitHub Actions · Fly.io · Vercel |

### Projets sélectionnés

**Tableau de bord des élections communales 2021 au Maroc** — tableau de bord interactif en arabe (de droite à gauche) des résultats des élections communales, de la région jusqu'à la commune : filtres en cascade, indicateurs clés, répartition des sièges par parti, ventilation par genre, âge et niveau d'études, tableau détaillé.  
[github.com/tadoumant/elections-dashboard](https://github.com/tadoumant/elections-dashboard)

**AI XPath Generator** — service FastAPI qui génère automatiquement des templates d'extraction XPath ou JSONPath à partir d'une simple URL : classification du site, rendu Playwright et écoute du trafic réseau pour les applications monopages, détection des cartes répétées, mapping des champs assisté par IA en option, tests pytest et Docker.  
Dépôt privé — démonstration sur demande.

**Plateforme d'assistance routière (projet client)** — plateforme web complète pour un service d'assistance routière et d'ambulance : API REST Flask sécurisée par JWT, back-office d'administration, alertes Telegram, PostgreSQL, déploiement automatisé sur Fly.io avec GitHub Actions et frontend React + Tailwind CSS.  
Travail client privé — détails sur demande.

### Centres d'intérêt professionnels

Data engineering et pipelines de données · Extraction de données web · Conception de backends et d'API · Visualisation de données · Machine learning appliqué

</details>
