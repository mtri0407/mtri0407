<h2 align="center">Hi, I'm Trí 👋</h2>
<p align="center">
  <b>Phạm Nguyễn Minh Trí</b> · IT student at HUST (IT-EP) · Founder/CEO of <a href="https://thegreysteel.com">Greysteel Education</a> · National powerlifting medalist
</p>
<p align="center"><i>I build production systems that real customers use every day, and I treat learning like training: measured, periodized, progressive.</i></p>

<p align="center">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=000" alt="JavaScript">
  <img src="https://img.shields.io/badge/Cloudflare_Workers-F38020?logo=cloudflare&logoColor=fff" alt="Cloudflare Workers">
  <img src="https://img.shields.io/badge/Google_Apps_Script-4285F4?logo=google&logoColor=fff" alt="Google Apps Script">
  <img src="https://img.shields.io/badge/SQLite_/_D1-003B57?logo=sqlite&logoColor=fff" alt="SQLite D1">
  <img src="https://img.shields.io/badge/Netlify-00C7B7?logo=netlify&logoColor=fff" alt="Netlify">
  <img src="https://img.shields.io/badge/Playwright-2EAD33?logo=playwright&logoColor=fff" alt="Playwright">
  <img src="https://img.shields.io/badge/C++-00599C?logo=cplusplus&logoColor=fff" alt="C++">
</p>

---

### ⚡ At a glance

- 🏫 **Founder & CEO of a tutoring company**: I lead a team of ~15 and built the platform it runs on as sole developer. 50M+ VND revenue, 100+ production releases.
- 🤖 **Mesocycle, an AI agent built solo in 9 days** for the Meta Global AI Developer Hackathon (selected from 34,000+ applicants): 239 of 240 evaluation runs passed with zero rule violations.
- 🧱 **300+ API actions** with role-based access behind one production system.
- 🚀 **Session checks from 2.5 s to 0.27 s**, and a cached public endpoint from 3.3 s to 41 ms, after migrating to Cloudflare Workers + D1 without rewriting the business logic.
- 🧪 **3,800+ automated assertions** gate every deploy, including security analyzers I wrote myself.
- 🏋️ **3 years of academic and athletic coaching** with 30+ client feedback.
- 🎯 **SAT 1580/1600** first attempt  · 🥇 **Gold, Squat 190 kg**, VPF National Championship 2025.

---

### 🔨 Featured projects

#### [Mesocycle](https://github.com/mtri0407/mesocycle) · [live app](https://mesocycle.minhtriphamnguyen69.workers.dev)
An AI agent that re-plans a broken day. Built solo for the Meta Global AI Developer Hackathon, Indie Track (Oct to Nov 2026).

- The agent acts only through tools that code validates: 239 of 240 evaluation runs passed on two models, including prompt-injection attacks, with zero rule violations.
- A typical agent turn went from 9.9 s to about 3 s; the planner is covered by 138 unit tests and a 100,000-day simulation.

`JavaScript` `Cloudflare Workers` `LLM tool calling` `Model evaluation`

#### [Greysteel Education Platform](https://github.com/mtri0407/greysteel-showcase) · [live site](https://thegreysteel.com)
The operating system of my tutoring center: marketing site, sign-up with email OTP, recruitment pipeline with auto-scoring, recurring class scheduling, homework, practice tests with seven question types, payroll and fund allocation, document vault, video lessons and an AI team. Tutors, students, HR and admins each see the tools for their role.

- **Edge migration without a rewrite**: a build tool runs the *same* backend on Cloudflare Workers with a D1 data layer; a diff tool proves both servers return identical results.
- **AI in real workflows**: essay grading against official IELTS / DELF rubrics (tutor must approve), exam-file import that chunks long documents into structured questions, a sales chatbot and a marketing assistant.
- **Security**: salted, versioned password hashing, hashed sessions with hard expiry, RBAC, and static analyzers that audit permission checks on every action and catch unescaped HTML.

`JavaScript` `Apps Script` `Cloudflare Workers / D1 / R2 / Workers AI` `Google Workspace APIs` `Bunny Stream` `Playwright`

#### [Greysteel Tasks](https://github.com/mtri0407/greysteel-tasks) · [live app](https://greysteeltask.netlify.app)
A planner that merges the Eisenhower Matrix with athletic periodization. Goals become phases, weekly hour budgets and daily logs; a scheduling engine re-plans missed sessions and syncs both ways with Google Calendar.

- Serverless Google OAuth 2.0 (HttpOnly refresh cookies, CSRF state), data stored in each user's own Drive.
- Claude API assistant that proposes changes through tool calls, applied only after approval and undoable.
- Unit tests + end-to-end Playwright tests against a fake Google server I wrote.

`JavaScript PWA` `Netlify Functions` `Google Calendar & Drive APIs` `Claude API`

#### [VEX V5 Robot Arm](https://github.com/mtri0407/robotics)
Control code for the 2-DOF robot arm of my VEX Robotics Competition team (Apr to Aug 2026).

`C++` `VEXcode V5`

---

### 🧭 Journey

| When | What |
|---|---|
| Sep 2026 → | **HUST**, Bachelor in Information Technology French-Vietnamese Excellent Engineer Program (IT-EP) |
| Apr 2026 → | **Founder & CEO, Lead Developer**, Greysteel Education: lead a team of ~15, hiring, processes and payroll, while building the whole platform |
| Nov 2026 → | **Volunteer Developer**, HUST Youth Union management platform (React / TypeScript): 3 QA-reported bugs fixed and submitted as pull requests with regression tests |
| Oct 2026 → | **Head of Organization & Inspection**, First-Year Student Committee (K71), HUST |
| Oct 2026 → Nov 2026 | **Meta Global AI Developer Hackathon**, Indie Track: designed, built and submitted Mesocycle solo |
| Apr 2026 → Aug 2026 | **Control Systems Developer**, VEX V5 robotics team |
| Nov 2025 → | **National Sub-Junior Athlete (U74)**, Vietnam Powerlifting Federation |
| 2024 → | **Head Coach**, Greysteel Performance & Coaching: 3 years of coaching, **30+ client feedback** on documented results; data-driven training system in Google Sheets; coached an athlete to 1 Gold + 3 Silver (93 → 82 kg bodyweight, Squat 180 → 210 kg) |
| Jun 2026 | Graduated **Tran Phu High School for the Gifted**, Bilingual French-Vietnamese track |

### 🧰 Skills

- **Languages**: JavaScript (ES modules, Node.js), HTML/CSS, SQL (SQLite / D1), Google Apps Script · familiar with React, TypeScript, C++
- **Platforms**: Cloudflare Workers, D1, R2, Workers AI · Netlify Functions · Google Workspace APIs · OAuth 2.0
- **Practices**: system architecture, schema design and migrations, web security, automated testing, LLM integration, AI-assisted development
- **Spoken**: Vietnamese (native) · English (fluent, SAT 1580) · French (B2, 12-year bilingual program)

### 🏅 Honors

- SAT 1580/1600 (790 Math, 790 Reading & Writing), first attempt
- Gold Medal Squat (190 kg) and Silver Medal Total, U74 Sub-Junior, VPF National Championship 2025
- 1st Prize, school selection round for the Geography team competing in the City Gifted Student Competition (9.63/10 after 14 days of preparation)

### 📫 Reach me

📧 [minhtriphamnguyen69@gmail.com](mailto:minhtriphamnguyen69@gmail.com) · 🌐 [thegreysteel.com](https://thegreysteel.com)

🎬 [TikTok @mtri.pham](https://www.tiktok.com/@mtri.pham) (1.8K followers, 125K likes) · 📸 [Instagram @triward](https://www.instagram.com/triward/) (950 followers) · 🧵 [Threads @mtri.prv](https://www.threads.com/@mtri.prv)

---

<details>
<summary>🇻🇳 Giới thiệu bằng tiếng Việt</summary>

<br>

Mình là **Phạm Nguyễn Minh Trí**, sinh viên Công nghệ thông tin tại Đại học Bách khoa Hà Nội, cựu học sinh hệ Song ngữ Pháp THPT Chuyên Trần Phú, Hải Phòng.
- **Founder & CEO Greysteel Education**: lãnh đạo đội ngũ khoảng 15 người, đồng thời tự xây nền tảng vận hành trung tâm (hơn 300 hành động API, hơn 100 phiên bản), doanh thu hơn 50 triệu đồng.
- **Mesocycle**: AI agent xếp lại lịch cho một ngày bị vỡ kế hoạch, làm một mình trong 9 ngày cho Meta Global AI Developer Hackathon.
- Đưa AI vào quy trình dạy học: chấm thử bài viết theo khung IELTS, DELF; tách đề từ tệp; chatbot tư vấn.
- **Greysteel Tasks**: app lập kế hoạch kết hợp ma trận Eisenhower với chu kỳ tập luyện thể thao, tự xếp bù lịch và đồng bộ Google Calendar.
- **Coaching**: 3 năm huấn luyện học tập và thể hình, hơn 30 feedback kết quả từ học viên.
- **Robotics**: lập trình cánh tay robot VEX V5 (04 đến 08/2026).
- SAT 1580, HCV Squat và HCB Tổng cử giải Powerlifting toàn quốc 2025, giải Nhất kỳ tuyển chọn đội tuyển HSG Địa lí của trường dự thi HSG cấp thành phố, GPA 9.9, 10.0 Tiếng Anh và Địa Lí.

</details>
