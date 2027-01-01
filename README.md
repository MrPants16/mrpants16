<h1 align="center">Rylan Rees</h1>
<p align="center"><b>Full Stack Developer · Student of the Game</b></p>

<p align="center">
  <a href="https://github.com/MrPants16"><img src="https://img.shields.io/badge/GitHub-MrPants16-181717?style=flat&logo=github" alt="GitHub"/></a>
  <a href="https://instagram.com/rylanrees16"><img src="https://img.shields.io/badge/Instagram-rylanrees16-E4405F?style=flat&logo=instagram&logoColor=white" alt="Instagram"/></a>
</p>

---

## 👋 About Me

I'm Rylan, a full stack developer who builds complete web applications, from the front end to the server and database.
In school I've built full-stack applications with **JavaScript (React)**, **C#** and **Java**, and I also work in **Python**.

🔒 **Privacy and security are my top priority.** I design with user data protection in mind from the start: handling only the data that's needed, keeping secrets out of code and building with secure defaults.

---

## 🛠️ Skills

| Area | Tools |
| --- | --- |
| **Languages** | JavaScript, C#, Java, Python, Go, SQL |
| **Full Stack** | JavaScript with React, C#, Java |
| **Web** | HTML, CSS, JavaScript, React, responsive multi-page sites |
| **Security & Privacy** | Privacy-first design, secure coding practices, protecting user data |
| **Data** | MySQL, JSON data files |
| **Tools & Platforms** | Git / GitHub, Linux, IFTTT automation |

<p align="left">
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/python/python-original.svg" alt="Python" width="40" height="40"/>
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/csharp/csharp-original.svg" alt="C#" width="40" height="40"/>
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/java/java-original.svg" alt="Java" width="40" height="40"/>
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/javascript/javascript-original.svg" alt="JavaScript" width="40" height="40"/>
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/react/react-original.svg" alt="React" width="40" height="40"/>
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/go/go-original-wordmark.svg" alt="Go" width="40" height="40"/>
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/html5/html5-original.svg" alt="HTML5" width="40" height="40"/>
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/css3/css3-original.svg" alt="CSS3" width="40" height="40"/>
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/mysql/mysql-original-wordmark.svg" alt="MySQL" width="40" height="40"/>
  <img src="https://www.vectorlogo.zone/logos/git-scm/git-scm-icon.svg" alt="Git" width="40" height="40"/>
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/linux/linux-original.svg" alt="Linux" width="40" height="40"/>
  <img src="https://www.vectorlogo.zone/logos/ifttt/ifttt-ar21.svg" alt="IFTTT" width="40" height="40"/>
</p>

---

## 💼 Featured Work

### ⭐ Primary Project: [West Coast Comic Press](https://fixyourcomics.com)
**Live site: [fixyourcomics.com](https://fixyourcomics.com)** · *Python, Flask, SQLite, HTML/CSS/JS, Docker, Cloudflare*

The full-stack website for a comic pressing and grading business, running in production.
- **Customer accounts:** customers sign up, submit comics for pressing or CGC grading, message the shop and report site issues.
- **Live home page:** announcements, before/after photos, upcoming events, affiliates and live counters of books waiting for the next CGC shipment.
- **Admin tools:** admins manage the site from their Account page, and a separate local-network admin tool handles roles, account deletion and the full audit log.
- **Security built in:** hashed passwords, CSRF protection, rate limits and lockout after failed sign-ins, and an audit log of account activity.
- **Tested and deployed:** a pytest suite covers auth, security, submissions and status codes. The app runs on gunicorn in Docker behind Cloudflare.

### 🇩🇪 [DeutschPants](https://de.mrpants.ca)
**Live site: [de.mrpants.ca](https://de.mrpants.ca)** · **Code: [DeutschPants](https://github.com/MrPants16/DeutschPants)** · *Python, Flask, MySQL, HTML/CSS/JS, DeepL API*

A German learning web app with user accounts and progress that's saved for each learner.
- **Quizzes and practice:** over a dozen quiz types, covering articles (der/die/das), verbs, nouns, plurals, cases, word order, listening, translation, numbers and clock times (halb drei, Mitternacht), colours (name the swatch, with shades like Hellblau and Dunkelgrün at B1/B2) and animals (name the picture with der/die/das). Content spans CEFR levels A1 to B2 and adapts to the levels chosen in your profile, and close answers (over 80% right) in typed and word-order quizzes get one retry.
- **Daily lessons and progress:** "Heute lernen", a 10-card daily session mixed from every quiz, where a confidence score on each card brings your weakest ones up more often. Plus a progress page, the "Alle Wörter" word list and grammar reference pages.
- **Translator:** a built-in German ↔ English translator using the DeepL API, which also checks translation answers.
- **Privacy by design:** stores only a username, a password hash, your learning data and an email only if you choose to add one (you always log in with your username), with no IP history or last-login time. Users can download all their data as JSON or delete their account and everything linked to it.
- **Account security:** scrypt password hashing, CSRF protection on every POST, rate limits on logins and sign-ups (IPs are hashed), the same error for a wrong username or a wrong password, timing that doesn't reveal which accounts exist, a strict Content Security Policy (no inline scripts) with security headers, a secure session cookie, and changing your password signs out every other device.
- **Engineering:** a pytest suite of about 190 tests, type hints checked with mypy, and SEO and sharing support (sitemap, link previews, and installable on phones via a web app manifest).

### 📊 Tools & Automation

**[Half-Life Calculator](https://github.com/MrPants16/HalfLife)** · *Python, Matplotlib, JSON*
Calculates and graphs how a substance decays over time from its half-life, starting amount and weekly dose. Presets are stored in JSON, and the model works for anything with a known decay rate, from medication to finances.

**[OpenComputers Scripts](https://github.com/MrPants16/OpenComputersPlay)** · *Lua*
In-game automation for Minecraft's OpenComputers mod, including a reactor controller that switches the reactor on and off within a set range and adjusts control rods based on stored energy.

<!--
### 🔒 Private / In Progress
Add a one-line description for each before uncommenting:
**PantsOS** ·
**AutoCEC** ·
-->

---

<p align="center"><i>Always learning, always building.</i></p>
