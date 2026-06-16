<div align="center">

# 🌐 CS50W Web Programming Portfolio

### Hammad's Journey Through Harvard's CS50W — Web Programming with Python and JavaScript

[![Django](https://img.shields.io/badge/Django-4.2-092E20?style=flat-square&logo=django&logoColor=white)](https://www.djangoproject.com/)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES6-F7DF1E?style=flat-square&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![Python](https://img.shields.io/badge/Python-3.11-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![CS50W](https://img.shields.io/badge/Harvard-CS50W-A41E22?style=flat-square&logo=harvarduniversity&logoColor=white)](https://cs50.harvard.edu/web/)
[![Status](https://img.shields.io/badge/Status-Completed-2EA44F?style=flat-square)](#)
[![Projects](https://img.shields.io/badge/Projects-6%2F6-2EA44F?style=flat-square)](#-project-summaries)
[![License](https://img.shields.io/badge/License-MIT-blue.svg?style=flat-square)](LICENSE)

*A complete, organized, and documented record of every project built for Harvard University's CS50W course — from a static search front-end to a full-stack capstone application.*

[Overview](#-repository-overview) •
[Course Info](#-course-information) •
[Projects](#-project-summaries) •
[Skills](#-skills-acquired) •
[Structure](#-project-directory-structure) •
[Takeaways](#-key-takeaways)

</div>

---

## 📌 Repository Overview

This repository is a curated, end-to-end portfolio of my work in **CS50's Web Programming with Python and JavaScript (CS50W)**, offered by Harvard University via edX. It picks up where CS50P/CS50x leaves off, diving into full-stack web development with Django on the backend and JavaScript on the frontend, covering everything from server-rendered pages to single-page, API-driven applications.

The repository contains my original implementations of all five structured projects plus a fully custom capstone, each isolated in its own directory with a dedicated README explaining the project's purpose, design decisions, and how the "distinctiveness and complexity" requirement was met where applicable. The goal is to demonstrate not just that the features work, but that the underlying code is organized the way a production Django/JavaScript codebase should be.

> **Academic Integrity Note:** All code in this repository was written independently and submitted for grading under CS50's academic honesty policy. This repository is shared publicly only after course completion, in line with [CS50's guidelines on sharing post-completion work](https://cs50.harvard.edu/web/honesty/). Project specifications, starter files, and any CS50-provided distribution code are the intellectual property of Harvard University / CS50 and are referenced here for educational and contextual purposes only.

---

## 🎓 Course Information

| | |
|---|---|
| **Course** | CS50's Web Programming with Python and JavaScript (CS50W) |
| **Institution** | Harvard University (via edX / CS50.harvard.edu) |
| **Instructor** | Brian Yu |
| **Core Stack** | Python, Django, JavaScript, HTML, CSS, SQL |
| **Format** | 5 structured projects (Search, Wiki, Commerce, Mail, Network) + 1 open-ended Capstone |
| **Core Topics** | Django models/views/templates, REST-ful design, asynchronous JavaScript, SQL & database design, user authentication, responsive design, deployment |
| **My Completion Status** | ✅ All five projects and the capstone completed |

---

## 🎯 Learning Objectives

The objective of this course was to move from "I can write a Python script" to "I can design, build, and ship a complete web application." Specifically, that meant learning to:

- Design relational data models in Django and reason about relationships (one-to-many, many-to-many) before writing a single view.
- Separate concerns properly across models, views, templates, and static JavaScript instead of mixing logic everywhere.
- Build both server-rendered, multi-page applications (Wiki, Commerce) and dynamic, JavaScript-driven single-page experiences (Mail, Network).
- Use Django's authentication system correctly: login, logout, registration, and permission checks.
- Communicate with the backend asynchronously using `fetch()` and design clean JSON API endpoints to support it.
- Make every project mobile-responsive by default, not as an afterthought.
- Justify design decisions in writing — every project's README documents *why* a choice was made, not just *what* was built.

---

## 🧠 Skills Acquired

<table>
<tr>
<td valign="top" width="50%">

**Backend**
- Django models, views, URL routing & templates
- Django ORM & migrations
- Django authentication (login/logout/registration)
- Django admin customization
- SQL & relational schema design
- RESTful API endpoint design

</td>
<td valign="top" width="50%">

**Frontend**
- Vanilla JavaScript (DOM manipulation, events)
- Asynchronous requests with `fetch()`
- Dynamic single-page UI updates without full reloads
- Responsive design with CSS / Bootstrap
- Client-side form validation
- Git & GitHub workflow for multi-file web projects

</td>
</tr>
</table>

---

## 🗂 Project Directory Structure

```
CS50W-Web-Programming-Portfolio/
│
├── README.md                          # You are here
├── LICENSE                            # MIT License
├── .gitignore                         # Python/Django-specific ignore rules
│
├── project0-search/
│   ├── README.md                      # Write-up + screenshots
│   ├── index.html
│   ├── styles.css
│   └── static/                        # Any supporting assets
│
├── project1-wiki/
│   ├── README.md
│   ├── manage.py
│   ├── wiki/                          # Django app: models, views, urls
│   ├── encyclopedia/                  # App-specific templates/static
│   └── requirements.txt
│
├── project2-commerce/
│   ├── README.md
│   ├── manage.py
│   ├── commerce/                      # Django project settings
│   ├── auctions/                      # Django app: models, views, urls
│   └── requirements.txt
│
├── project3-mail/
│   ├── README.md
│   ├── manage.py
│   ├── mail/                          # Django project settings
│   ├── single_page_app/
│   │   └── static/single_page_app/    # JavaScript front-end
│   └── requirements.txt
│
├── project4-network/
│   ├── README.md
│   ├── manage.py
│   ├── network/                       # Django project settings
│   ├── network_app/
│   │   └── static/network/            # JavaScript front-end
│   └── requirements.txt
│
├── capstone/
│   ├── README.md                      # Includes "Distinctiveness & Complexity" section
│   ├── manage.py
│   ├── capstone_project/
│   ├── app/
│   └── requirements.txt
│
└── assets/
    └── screenshots/                   # UI screenshots referenced by each project README
```

Every project folder includes its own `README.md` with a description of the app, key features, technologies used, setup instructions, and (for Commerce, Network, and Capstone) an explicit note on how the Django data models were designed.

---

## 📂 Project Summaries

### Project 0 — Search
A static front-end recreating Google's Search, Image Search, and Advanced Search pages, focused purely on HTML/CSS and correctly constructing GET request URLs to Google's search endpoints.

| Aspect | Details |
|---|---|
| **Goal** | Replicate Google Search UI and correctly route form submissions as GET requests with proper query parameters. |
| **Key Skills** | HTML forms, CSS layout, URL query parameters, responsive design basics. |
| **Highlights** | Image Search restricts results via `tbm=isch`; Advanced Search supports `site:`, `-`, and exact-phrase operators. |

### Project 1 — Wiki
A Wikipedia-style encyclopedia built with Django, supporting Markdown-rendered entries, full-text and substring search, random page lookup, and entry creation/editing.

| Aspect | Details |
|---|---|
| **Goal** | Build a multi-page Django app that reads/writes Markdown files and renders them as HTML. |
| **Key Skills** | Django views & URL routing, Markdown-to-HTML conversion, file-based "database," server-side search logic. |
| **Highlights** | Search supports both exact-title matches (redirect) and substring matches (results list); a custom 404 page handles missing entries gracefully. |

### Project 2 — Commerce
An eBay-style auction site where users can create listings, place bids, comment, watch listings, and close auctions — backed by a relational Django data model.

| Aspect | Details |
|---|---|
| **Goal** | Design a multi-model Django app (Listings, Bids, Comments, Watchlist) with proper relationships and authentication-gated actions. |
| **Key Skills** | Django ORM relationships (`ForeignKey`, `ManyToManyField`), Django authentication, form validation, active/closed auction logic. |
| **Highlights** | Bid validation enforces that new bids exceed both the starting price and the current highest bid; only the listing owner can close their own auction. |

### Project 3 — Mail
A single-page email client front-end (built in vanilla JavaScript) communicating with a Django REST-style backend to send, receive, archive, and reply to emails — entirely without full-page reloads.

| Aspect | Details |
|---|---|
| **Goal** | Build a fully asynchronous single-page application using `fetch()` against a provided Django email API. |
| **Key Skills** | Asynchronous JavaScript, DOM manipulation, JSON API consumption, dynamic UI state management (Inbox / Sent / Archive / Compose views). |
| **Highlights** | Reply pre-fills the recipient and subject (`Re: ...`) and quotes the original message; archive/unarchive happens instantly via `PUT` requests without reloading the page. |

### Project 4 — Network
A simplified Twitter-style social network: users can post, follow/unfollow others, like posts, edit their own posts inline, and view a paginated all-posts feed or a following-only feed.

| Aspect | Details |
|---|---|
| **Goal** | Combine Django backend models (Posts, Follows, Likes) with JavaScript-driven interactivity (inline edit, async like toggling) and pagination. |
| **Key Skills** | Many-to-many relationship modeling (followers/following), Django pagination, JavaScript `fetch()` for partial UI updates, edit-in-place UX patterns. |
| **Highlights** | Editing a post swaps its text into an inline `<textarea>` and saves via an async `PUT` request, updating the DOM without a page reload; the like counter updates instantly on click. |

### 🏁 Capstone — [Project Title Here]
A fully custom, self-designed full-stack web application built with Django and JavaScript, satisfying CS50W's distinctiveness-and-complexity requirement (i.e., not a re-skinned e-commerce site or social network).

| Aspect | Details |
|---|---|
| **Goal** | See [`/capstone/README.md`](./capstone/README.md) for the complete write-up, including the required "Distinctiveness and Complexity" section. |
| **Tech Stack** | Django, JavaScript, SQL, HTML/CSS (see that folder's README for the full list). |

---

## 🛠 Technologies Used

![Python](https://img.shields.io/badge/Python-3.11-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=for-the-badge&logo=django&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-07405E?style=for-the-badge&logo=sqlite&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)

**Languages:** Python, JavaScript, HTML, CSS, SQL
**Frameworks:** Django
**Database:** SQLite (via Django ORM)
**Tools:** Git, GitHub, VS Code, Django Admin, CS50 Codespaces/IDE
**Practices:** RESTful API design, server-side vs. client-side rendering trade-offs, responsive/mobile-first CSS, MVC-style separation of concerns

---

## 💡 Key Takeaways

- **Models come before views.** The projects that went smoothly (Commerce, Network) were the ones where the Django data model was sketched out — fields, relationships, constraints — before any view logic was written.
- **Server-rendered and client-rendered each have their place.** Wiki and Commerce work well as traditional multi-page Django apps; Mail and Network genuinely needed JavaScript-driven partial updates to feel responsive — picking the wrong approach for either would have hurt the UX.
- **`fetch()` plus clean JSON endpoints scale better than form-only submission.** Once Mail and Network's backends returned predictable JSON, the frontend logic for rendering and updating the UI became far simpler to reason about.
- **"Mobile-responsive" must be designed in, not bolted on.** Building with a mobile-first CSS mindset from the start avoided painful retrofits later, especially for Network's feed layout.
- **Distinctiveness is a feature, not a constraint.** Designing the capstone around a genuinely different problem (rather than the easiest variation of Commerce or Network) forced better, more original architectural thinking.

---

## 🚀 Future Improvements

- [ ] Add Django's built-in test framework (`TestCase`) coverage for models and views across all five core projects.
- [ ] Add GitHub Actions CI to run Django's test suite and `flake8` linting on every push.
- [ ] Deploy at least one project (likely Network or the Capstone) to a live host (e.g., Render or Railway) and link the live demo here.
- [ ] Replace Bootstrap defaults with custom CSS for a more distinctive visual identity across projects.
- [ ] Add OpenAPI/Swagger-style documentation for the Mail and Network JSON endpoints.
- [ ] Record short demo videos/GIFs for each project and embed them in their respective READMEs.

---

## 🙏 Acknowledgements

- **[CS50.harvard.edu](https://cs50.harvard.edu/web/)** — for designing and freely offering this course, and for Brian Yu's clear, example-driven instruction.
- **The CS50 course staff and community** — for project specifications, distribution code, and the Ed Discussion forum.
- **The Django Software Foundation** — for the framework that powers every backend in this repository.
- **Open-source contributors** to Bootstrap and other front-end libraries used across these projects.
- **Fellow CS50W learners** whose public repositories and write-ups were a source of inspiration for how to document and present this kind of portfolio.

---

## 📬 Contact

**Hammad**
📧 [hammadinamullah7777@gmail.com](mailto:hammadinamullah7777@gmail.com)
💼 [LinkedIn](https://www.linkedin.com/in/your-profile)
🐙 [GitHub](https://github.com/your-github-username)

---

<div align="center">

⭐ If you found this portfolio helpful or interesting, consider giving it a star.

</div>
