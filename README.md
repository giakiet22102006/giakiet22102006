<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./banner-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./banner-light.svg" />
  <img src="./banner-light.svg" alt="Nguyễn Gia Kiệt — Frontend & Full-Stack Engineer" width="100%" />
</picture>

<div align="center">

[![Portfolio](https://img.shields.io/badge/Portfolio-giakietdev.id.vn-D9381E?style=flat-square&logo=vercel&logoColor=white)](https://giakietdev.id.vn)
[![Email](https://img.shields.io/badge/Email-giakiet2210.work%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:giakiet2210.work@gmail.com)
[![TravelVN Live](https://img.shields.io/badge/Live_Demo-TravelVN-10B981?style=flat-square&logo=vercel&logoColor=white)](https://travel-vn-kappa.vercel.app)
[![VN.ITJobs Live](https://img.shields.io/badge/Live_Demo-vnitjobs.me-0088FF?style=flat-square&logo=vercel&logoColor=white)](https://vnitjobs.me)
[![Views](https://komarev.com/ghpvc/?username=giakiet22102006&color=0088FF&style=flat-square&label=Lượt+xem)](https://github.com/giakiet22102006)

</div>

<div align="center">

*"Xây dựng giao diện tinh tế — làm chủ hệ thống từ pixel đến database."*

</div>

---

## Giới Thiệu

Xin chào, mình là **Nguyễn Gia Kiệt** — sinh viên Công nghệ Thông tin (K24, **HCMUTE**) tại **TP. Hồ Chí Minh**, định hướng **Frontend & Full-Stack Web Developer**.

Bắt đầu từ niềm đam mê xây dựng giao diện web chỉn chu và mượt mà, mình mở rộng sang Full-Stack để làm chủ trọn vẹn luồng sản phẩm — từ trải nghiệm UI/UX, tối ưu hiệu năng đến thiết kế API, cơ sở dữ liệu, bảo mật đa tầng và triển khai thực tế với Docker & CI/CD.

- **Hiện đang tìm kiếm:** Cơ hội **Thực tập sinh (Intern) / Fresher Frontend hoặc Full-Stack** (Next.js, React, TypeScript, Node.js, Express, PostgreSQL, MongoDB) tại TP.HCM.
- **Website / Portfolio:** [giakietdev.id.vn](https://giakietdev.id.vn)
- **Liên hệ trực tiếp:** [giakiet2210.work@gmail.com](mailto:giakiet2210.work@gmail.com)

<br/>

<div align="center">

| **74★ / 9 Forks** | **1,000+** | **3+ Live Apps** | **1–5 ms** |
| :---: | :---: | :---: | :---: |
| Open-Source Traction | Automated Tests (Unit · API · E2E) | Production Deployments | Query Latency (Zero-COLLSCAN) |

</div>

---

## Hành Trình & Cột Mốc

| Thời gian | Vai trò / Hoạt động | Đơn vị / Dự án | Điểm nhấn |
| :--- | :--- | :--- | :--- |
| **2024 – Nay** | **Sinh viên CNTT (K24)** | ĐH Sư phạm Kỹ thuật TP.HCM (**HCMUTE**) | Tập trung phát triển Web Frontend/Full-Stack, kiến trúc phần mềm & tối ưu hiệu năng |
| **12/2026** | **Hackathon Builder** | **HCMUTE Hackathon 2026** (`BitHawk`) | Tích hợp AI Security Shield chặn Prompt Injection & che dữ liệu nhạy cảm trên ứng dụng tài chính |
| **2026** | **Open-Source Author** | [antigravity-custom-theme-skill](https://github.com/giakiet22102006/antigravity-custom-theme-skill) | Công cụ theme glassmorphism 60fps đa nền tảng (MIT) — đạt **74★ & 9 forks** từ cộng đồng dev |

---

## Dự Án Tiêu Biểu

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/giakiet22102006/TravelVN">TravelVN (VN.TRAVEL) — Nền Tảng Đặt Tour Mini-OTA</a></h3>
      <p>Hệ thống đặt tour đa ngày khởi hành &amp; cổng quản trị RBAC xây dựng với <b>Next.js 15, React, TypeScript, Prisma 6, PostgreSQL 16 &amp; Gemini AI</b>.</p>
      <ul>
        <li>Giao diện tối ưu Desktop &amp; Mobile, kiểm thử tự động <b>Playwright E2E + 130 Vitest + 129 API E2E</b></li>
        <li><b>Giữ chỗ nguyên tử 15 phút</b> (<code>updateMany</code> có điều kiện) chống oversell &amp; race condition</li>
        <li><b>Signed Payment Webhook</b> (HMAC-SHA256 + <code>SELECT ... FOR UPDATE</code>) &amp; 12 ADRs + <code>EXPLAIN ANALYZE</code> benchmark</li>
      </ul>
      <p>
        <a href="https://travel-vn-kappa.vercel.app"><b>Live Demo → TravelVN</b></a> &nbsp;·&nbsp;
        <a href="https://github.com/giakiet22102006/TravelVN/blob/main/docs/REVIEWER_GUIDE.md"><b>Reviewer Guide</b></a>
      </p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/giakiet22102006/tuyen-dung-IT">VN.ITJobs — Tuyển Dụng IT &amp; Employer ATS</a></h3>
      <p>Nền tảng tuyển dụng IT, hệ thống ATS duyệt CV, cổng Admin CMS &amp; trợ lý Gemini AI với <b>Tailwind CSS v4, Node.js, Express, MongoDB &amp; Docker</b>.</p>
      <ul>
        <li><b>Zero-COLLSCAN</b> (Compound/Multikey Index): độ trễ <b>1–5 ms</b> trên 10.000 việc làm</li>
        <li>Bảo mật đa tầng: HttpOnly JWT + <code>tokenVersion</code>, Admin 2FA/OTP, CSRF, kiểm tra Magic Bytes PDF</li>
        <li><b>747 Jest tests + 5 Playwright E2E</b> &amp; CI/CD (Node 22, Docker SIGTERM)</li>
      </ul>
      <p>
        <a href="https://vnitjobs.me"><b>Live Demo → vnitjobs.me</b></a> &nbsp;·&nbsp;
        <a href="https://github.com/giakiet22102006/tuyen-dung-IT/blob/main/docs/REVIEWER_GUIDE.md"><b>Reviewer Guide</b></a>
      </p>
    </td>
  </tr>
  <tr>
    <td colspan="2" valign="top">
      <h3>
        <a href="https://github.com/giakiet22102006/antigravity-custom-theme-skill">Antigravity Custom Theme Skill</a>
        &nbsp;
        <img src="https://img.shields.io/github/stars/giakiet22102006/antigravity-custom-theme-skill?style=flat-square&color=fbbf24" alt="GitHub Stars" align="absmiddle" />
      </h3>
      <p>Dự án mã nguồn mở (<b>MIT License</b>) kết hợp <b>AI Agent Skill + Cross-platform CDP Daemon</b> (Node.js ≥ 22 zero-dependency WebSocket) giúp tạo và hot-reload giao diện glassmorphism 60fps trên Antigravity (Windows / macOS / Linux) với kiến trúc <i>Zero Live Blur</i> không gây lag cuộn — <a href="https://github.com/giakiet22102006/antigravity-custom-theme-skill"><b>Xem Repository →</b></a></p>
    </td>
  </tr>
</table>

---

## Kỹ Năng & Công Nghệ

| Nhóm | Công nghệ sử dụng |
| :--- | :--- |
| **Frontend** | ![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white) ![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS_v4-38BDF8?style=flat-square&logo=tailwindcss&logoColor=white) ![Pug](https://img.shields.io/badge/Pug_SSR-A86454?style=flat-square&logo=pug&logoColor=white) |
| **Backend** | ![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white) ![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white) ![REST API](https://img.shields.io/badge/REST_%26_OpenAPI-6BA539?style=flat-square&logo=openapiinitiative&logoColor=white) |
| **Database & Cache** | ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white) ![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white) ![Redis](https://img.shields.io/badge/Upstash_Redis-DC382D?style=flat-square&logo=redis&logoColor=white) |
| **DevOps, QA & AI** | ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) ![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white) ![Jest](https://img.shields.io/badge/Jest-C21325?style=flat-square&logo=jest&logoColor=white) ![Vitest](https://img.shields.io/badge/Vitest-6E9F18?style=flat-square&logo=vitest&logoColor=white) ![Gemini AI](https://img.shields.io/badge/Google_Gemini-4285F4?style=flat-square&logo=googlegemini&logoColor=white) |
