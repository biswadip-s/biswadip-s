<p align="center">
  <img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,55:0f6b5b,100:2fa68f&height=210&section=header&text=Biswadip%20Samadder&fontSize=42&fontColor=ffffff&fontAlignY=38&desc=Full-Stack%20Developer%20%E2%80%A2%20Java%20%E2%80%A2%20Spring%20Boot%20%E2%80%A2%20React&descAlignY=58&descSize=16&descColor=d6f5ef&animation=fadeIn" alt="Biswadip Samadder" />
</p>

<p align="center">
  <a href="https://github.com/biswadip-s">
    <img src="https://readme-typing-svg.demolab.com?font=Inter&weight=600&size=20&duration=2600&pause=900&color=2FA68F&center=true&vCenter=true&width=520&height=42&lines=Full-Stack+Developer+%7C+Kolkata%2C+India;Java+21+%26+Spring+Boot+Backend+Engineer;Servlets%2C+JSP%2C+JDBC+%26+MySQL+Builder;Shopify+Liquid+%26+Modern+UI+Developer" alt="Typing animation" />
  </a>
</p>

<p align="center">
  <a href="https://biswadip-portfolio.vercel.app/">
    <img src="https://img.shields.io/badge/Portfolio-0d1117?style=for-the-badge&logo=vercel&logoColor=2fa68f" alt="Portfolio" />
  </a>
  <a href="https://biswadip-portfolio.vercel.app/resume.pdf">
    <img src="https://img.shields.io/badge/Resume-0f6b5b?style=for-the-badge&logo=readthedocs&logoColor=white" alt="Resume" />
  </a>
  <a href="mailto:biswadipsamadder@gmail.com">
    <img src="https://img.shields.io/badge/Email-2fa68f?style=for-the-badge&logo=gmail&logoColor=0d1117" alt="Email" />
  </a>
  <a href="https://github.com/biswadip-s?tab=repositories">
    <img src="https://img.shields.io/badge/Repositories-1f2937?style=for-the-badge&logo=github&logoColor=white" alt="Repositories" />
  </a>
  <!-- Uncomment after adding your LinkedIn handle:
  <a href="https://www.linkedin.com/in/YOUR-HANDLE/">
    <img src="https://img.shields.io/badge/LinkedIn-0a66c2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  -->
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Status-Open_to_Work-22c55e?style=for-the-badge&labelColor=0d1117" alt="Open to Work" />
  <img src="https://komarev.com/ghpvc/?username=biswadip-s&label=Profile+Views&color=2fa68f&style=for-the-badge&labelColor=0d1117" alt="Profile Views" />
</p>

<br />

## About Me

I build end-to-end web applications — from relational & document schemas to secure REST APIs, real-time queues, and clean responsive interfaces.

- Pursuing **MCA @ RCCIIT, Kolkata** (`2027`) &nbsp;·&nbsp; **BCA** (`2025`, `7.16/10`)
- Core stack: **Java 21, Spring Boot, Servlets/JSP, JDBC, React, MySQL & MongoDB**
- Also customizing live **Shopify** storefronts with **Liquid & JavaScript**
- Completed **Deloitte Technology — Coding & Development Job Simulation** (*Sep 2026*)
- Recently shipped **[EVChargingQueue](https://github.com/biswadip-s/EVChargingQueue)** and **[FixNear](https://fixnear-mu.vercel.app)**
- Open to **Full-Time Roles, Internships & Freelance Work** — reach me at **[biswadipsamadder@gmail.com](mailto:biswadipsamadder@gmail.com)**

<details>
<summary><b>&nbsp;Inspect developer profile (JSON)</b></summary>

```javascript
const biswadip = {
  role: "Full-Stack Developer",
  location: "Kolkata, India",
  education: "MCA @ RCCIIT ('27) | BCA ('25)",
  languages: ["Java", "JavaScript", "SQL", "HTML", "CSS", "Liquid"],
  stack: {
    backend: ["Spring Boot", "Spring Security", "JWT", "Servlets / JSP", "JDBC", "REST APIs"],
    frontend: ["React", "Next.js", "Vite"],
    databases: ["MySQL", "MongoDB", "Oracle"],
    tools: ["Apache Tomcat", "Maven", "Git", "Postman", "Render", "Vercel"],
  },
  liveProjects: {
    fixnear: "https://fixnear-mu.vercel.app",
    graharatna: "https://www.graharatna.store",
    portfolio: "https://biswadip-portfolio.vercel.app",
  },
  openToWork: true,
  contact: "biswadipsamadder@gmail.com",
};
```

</details>

<br />

## Featured Projects

### 1. EV Charging Station Queue — `NEW`
Port reservation, FIFO waiting queue, kWh metering, and billing console built as a transactional Java MVC web app.
- Atomic port reservation and auto-promotion of the next queued vehicle using `SELECT ... FOR UPDATE` transactions
- Server-side `BigDecimal` tariff billing, tariff snapshots per session, printable receipts, and CSV export
- Station/port management with maintenance locks and live operator dashboard

`Java 11+` `Jakarta Servlet 6.0` `JSP` `JDBC` `MySQL 8.0` `Apache Tomcat 10.1`

<p>
  <a href="https://github.com/biswadip-s/EVChargingQueue">
    <img src="https://img.shields.io/badge/View_Repository-0d1117?style=for-the-badge&logo=github&logoColor=white" alt="EVChargingQueue Repo" />
  </a>
  <a href="https://github.com/biswadip-s/EVChargingQueue/blob/main/sql/schema.sql">
    <img src="https://img.shields.io/badge/DB_Schema-0f6b5b?style=for-the-badge&logo=mysql&logoColor=white" alt="Database Schema" />
  </a>
</p>

<details>
<summary><b>&nbsp;Routes &amp; Architecture</b></summary>

| Route | Purpose |
|---|---|
| `/dashboard` | Live port availability, reservation/queue form, active sessions, recent bills |
| `/stations` | Add stations, update kWh rates, add ports, toggle maintenance |
| `/sessions` | Filterable queue, active sessions, completed & cancelled history |
| `/receipt?id=<id>` | Printable billing receipt |
| `/sessions/export` | Download session history as CSV |

</details>

---

### 2. FixNear — `LIVE`
Civic issue reporting & resolution portal with tracking IDs, GridFS proof media, SLA monitoring, and **English / বাংলা** support.

`Java 21` `Spring Boot 3.4` `React 18` `MongoDB Atlas` `JWT`

<p>
  <a href="https://fixnear-mu.vercel.app">
    <img src="https://img.shields.io/badge/Live_Demo-2fa68f?style=for-the-badge&logo=vercel&logoColor=0d1117" alt="FixNear Live" />
  </a>
  <a href="https://github.com/biswadip-s/fixnear">
    <img src="https://img.shields.io/badge/View_Repository-0d1117?style=for-the-badge&logo=github&logoColor=white" alt="FixNear Repo" />
  </a>
</p>

<sub>Render free tier — initial load can take ~40s when idle.</sub>

---

### 3. FitGo
Full-stack fitness, nutrition & grocery management platform with Razorpay payments. Reduced manual record-keeping effort by ~**49%**.

`React` `Spring Boot` `MongoDB` `Razorpay`

<p>
  <a href="https://github.com/biswadip-s/FitGo">
    <img src="https://img.shields.io/badge/View_Repository-0d1117?style=for-the-badge&logo=github&logoColor=white" alt="FitGo Repo" />
  </a>
</p>

---

### 4. GrahaRatna — `LIVE`
Live Shopify storefront optimization with reusable Liquid theme sections (~**6 hrs/wk** dev time saved) and mobile UX across **95%** of product pages.

`Shopify` `Liquid` `JavaScript`

<p>
  <a href="https://www.graharatna.store/">
    <img src="https://img.shields.io/badge/Live_Store-2fa68f?style=for-the-badge&logo=shopify&logoColor=0d1117" alt="GrahaRatna Live" />
  </a>
</p>

---

### 5. LibraTrack &nbsp;·&nbsp; Portfolio &nbsp;·&nbsp; Python
- **LibraTrack** *(Private repo)* — Library management CRUD REST API (`Java` · `Spring Boot` · `MySQL` · `Postman`). Walkthrough & API specs available on request.
- **[biswadip-portfolio](https://github.com/biswadip-s/biswadip-portfolio)** — Personal developer portfolio built with Next.js & TypeScript ([Live →](https://biswadip-portfolio.vercel.app/)).
- **[Python-NumPy-Worksheets](https://github.com/biswadip-s/Python-NumPy-Worksheets)** — Hands-on Python & NumPy practice notebooks.

<br />

## Tech Stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=java,spring,maven,react,js,html,css,mysql,mongodb,oracle,git,github,postman,vscode&perline=7" alt="Tech Stack Icons" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Spring_Security-0f6b5b?style=for-the-badge&logo=springsecurity&logoColor=white" alt="Spring Security" />
  <img src="https://img.shields.io/badge/JWT-0d1117?style=for-the-badge&logo=jsonwebtokens&logoColor=2fa68f" alt="JWT" />
  <img src="https://img.shields.io/badge/Servlets_&_JSP-1f2937?style=for-the-badge&logo=apachetomcat&logoColor=white" alt="Servlets and JSP" />
  <img src="https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white" alt="Next.js" />
  <img src="https://img.shields.io/badge/Vite-1f2937?style=for-the-badge&logo=vite&logoColor=a9fef7" alt="Vite" />
  <img src="https://img.shields.io/badge/Shopify_Liquid-0f6b5b?style=for-the-badge&logo=shopify&logoColor=white" alt="Shopify Liquid" />
  <img src="https://img.shields.io/badge/Render-0d1117?style=for-the-badge&logo=render&logoColor=2fa68f" alt="Render" />
  <img src="https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white" alt="Vercel" />
</p>

<br />

## GitHub Activity

<p align="center">
  <img width="420" src="https://github-readme-stats.vercel.app/api?username=biswadip-s&show_icons=true&include_all_commits=true&hide_border=true&bg_color=00000000&title_color=2fa68f&icon_color=2fa68f&text_color=8b949e" alt="GitHub Stats" />
  <img width="380" src="https://github-readme-stats.vercel.app/api/top-langs/?username=biswadip-s&layout=compact&hide_border=true&bg_color=00000000&title_color=2fa68f&text_color=8b949e" alt="Top Languages" />
</p>

<p align="center">
  <img width="480" src="https://streak-stats.demolab.com?user=biswadip-s&theme=transparent&hide_border=true&ring=2fa68f&fire=2fa68f&currStreakLabel=2fa68f&sideLabels=8b949e&currStreakNum=2fa68f&sideNums=8b949e&dates=6e7681" alt="GitHub Streak" />
</p>

<p align="center">
  <img width="100%" src="https://github-readme-activity-graph.vercel.app/graph?username=biswadip-s&bg_color=0d1117&color=2fa68f&line=2fa68f&point=ffffff&area=true&area_color=0f6b5b&hide_border=true&radius=8" alt="Contribution Activity Graph" />
</p>

<br />

## Connect

<p align="center">
  Always open to interesting roles, collaborations, and freelance builds.
</p>

<p align="center">
  <a href="mailto:biswadipsamadder@gmail.com">
    <img src="https://img.shields.io/badge/Say_Hello-biswadipsamadder%40gmail.com-2fa68f?style=for-the-badge&logo=gmail&logoColor=0d1117" alt="Email Biswadip" />
  </a>
  <a href="https://biswadip-portfolio.vercel.app/">
    <img src="https://img.shields.io/badge/Visit_Portfolio-0d1117?style=for-the-badge&logo=vercel&logoColor=2fa68f" alt="Portfolio" />
  </a>
</p>

<p align="center">
  <img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:2fa68f,50:0f6b5b,100:0d1117&height=110&section=footer&animation=fadeIn" alt="Footer wave" />
</p>
