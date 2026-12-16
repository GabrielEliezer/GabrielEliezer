<!-- Banner -->
<p align="center">
  <img width="100%" src="https://raw.githubusercontent.com/GabrielEliezer/GabrielEliezer/main/assets/banner-en.svg" alt="Gabriel Eliezer"/>
</p>

<p align="center">
  <a href="https://github.com/GabrielEliezer">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&duration=3000&pause=900&color=00C2A8&center=true&vCenter=true&width=640&lines=Full+Stack+Developer+%E2%80%A2+Python+%2F+Django+%2B+React;IIoT+%26+Industrial+Automation+(Modbus%2C+MQTT%2C+OPC-UA);Mobile+apps+with+Flutter+(Android+%26+iOS);Docker+%E2%80%A2+AWS+%E2%80%A2+Terraform+%E2%80%A2+CI%2FCD;End-to-end+systems%3A+from+machine+to+app" alt="Typing SVG"/>
  </a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/English-1f6feb?style=flat-square" alt="English"/>
  <a href="https://github.com/GabrielEliezer/GabrielEliezer/blob/main/README.pt-BR.md"><img src="https://img.shields.io/badge/Portugu%C3%AAs-00c2a8?style=flat-square" alt="Português"/></a>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/gabriel-eliezer-8aa729233/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="https://www.youtube.com/@Eliezer_TechLab/videos"><img src="https://img.shields.io/badge/YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="YouTube"/></a>
  <a href="https://www.credly.com/users/gabriel-eliezer"><img src="https://img.shields.io/badge/Credly-FF6B00?style=for-the-badge&logo=credly&logoColor=white" alt="Credly"/></a>
  <a href="https://www.cloudskillsboost.google/public_profiles/64639017-b1e6-4d0f-b76b-5492c32a7105"><img src="https://img.shields.io/badge/Google_Cloud_Skills-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white" alt="Google Cloud Skills Boost"/></a>
</p>

<img src="https://raw.githubusercontent.com/GabrielEliezer/GabrielEliezer/main/assets/fx/divider.svg" width="100%" alt=""/>

<img src="https://raw.githubusercontent.com/GabrielEliezer/GabrielEliezer/main/assets/fx/h-about-en.svg" width="100%" alt="About me"/>

I'm a **full stack developer** who came from **industrial automation**. That mix is what sets me apart: I understand the **PLC and HMI** on the machine just as well as the **backend, the database and the screen** where a manager follows production.

- 🏭 I build **IIoT and industrial monitoring platforms** that collect machine data in real time and turn it into KPIs, alerts and reports.
- 💻 Day to day: **Python + Django** on the backend, **React + TypeScript** on the frontend and **Flutter** on mobile.
- ☁️ I ship to production with **Docker**, **Traefik**, **CI/CD** and **AWS** infrastructure written in **Terraform**.
- 🧩 I deliver systems **end to end**: architecture, API, database, web, mobile app, deployment and monitoring.
- 🎓 Systems Analysis & Development degree, plus technical diplomas in **Mechatronics** and Web Development, all from **SENAI** (Brazil).

<img src="https://raw.githubusercontent.com/GabrielEliezer/GabrielEliezer/main/assets/fx/terminal-en.svg" width="100%" alt="Terminal"/>

<details>
  <summary><b>⚡ A bit more about me</b></summary>
  <br>

  - 🔩 I've worked selling imported **PLCs and HMIs**, so I know the hardware from the inside, not just the API.
  - 🎥 I share what I learn about programming on my **Eliezer TechLab** YouTube channel.
  - 🎨 I like to design screens in **Figma** before writing code, and to ship every feature complete from day one.
  - 🇧🇷 Based in Brazil · Portuguese (native) · English
</details>

<img src="https://raw.githubusercontent.com/GabrielEliezer/GabrielEliezer/main/assets/fx/divider.svg" width="100%" alt=""/>

<img src="https://raw.githubusercontent.com/GabrielEliezer/GabrielEliezer/main/assets/fx/h-build-en.svg" width="100%" alt="What I build"/>

### 🏭 Industrial monitoring platform (IIoT / web SCADA)
A **multi-tenant** system that talks directly to PLCs, stores time-series data and shows production **live** in the browser and on mobile.

<img src="https://raw.githubusercontent.com/GabrielEliezer/GabrielEliezer/main/assets/fx/arch-en.svg" width="100%" alt="Architecture"/>

- **Data acquisition & control:** periodic polling and **writing commands** back to PLCs (coils and registers), with permissions, confirmation for critical commands and an audit log.
- **Real time:** Django Channels + Daphne (ASGI) streaming machine state over WebSocket.
- **Data:** TimescaleDB for production history, OEE, shifts and PDF reports.
- **Security:** JWT auth, per-company isolation in middleware, secrets kept out of the code.
- **Web:** React + TypeScript + Vite, Tailwind, shadcn/ui (Radix), TanStack Query, Recharts, i18n in 3 languages.
- **Mobile:** Flutter with Riverpod, go_router, biometric login, tokens in Keychain/Keystore and a live dashboard.
- **Infra:** Docker Compose + Traefik (HTTPS) on a VPS, plus an **AWS stack in Terraform** ready to scale: ECS Fargate, RDS, ElastiCache, ALB, CloudFront, WAF, ECR, Secrets Manager and CloudWatch, with `cheap` and `scale` cost profiles.
- **Quality:** GitHub Actions running tests (pytest, Vitest, Playwright) and security scans (Bandit).

### 🚚 Shipping & logistics app (mobile-first)
Records dispatched machines with **categorized photos** taken on the phone. The app shrinks images before upload, sends them one at a time with automatic retry when the connection drops, accepts iPhone HEIC files and builds thumbnails and per-category `.zip` downloads. Built with **Django**, Pillow, Gunicorn and Docker.

### 📚 Technical parts catalog
Parts organized by machine and category, with photos and suppliers. Each machine's catalog exports to **PDF** with an illustrated cover. Built with **React + TypeScript** (prototyped in Lovable) and jsPDF.

### 📡 Other work
- 🛰️ **Vehicle tracking:** fleet position and history on a map.
- 🧾 **ERPs & business management:** inventory, finance, sales and consulting tools.
- 🛒 **E-commerce:** online stores with checkout and payment integrations.
- 📥 **Document automation:** PDF parsing for import control.
- ⚙️ **Monitoring microservices** in **FastAPI**, with the frontend served by Nginx.

<img src="https://raw.githubusercontent.com/GabrielEliezer/GabrielEliezer/main/assets/fx/divider.svg" width="100%" alt=""/>

<img src="https://raw.githubusercontent.com/GabrielEliezer/GabrielEliezer/main/assets/fx/h-how-en.svg" width="100%" alt="How I build"/>

<img src="https://raw.githubusercontent.com/GabrielEliezer/GabrielEliezer/main/assets/fx/cards-en.svg" width="100%" alt="How I build"/>

<img src="https://raw.githubusercontent.com/GabrielEliezer/GabrielEliezer/main/assets/fx/divider.svg" width="100%" alt=""/>

<img src="https://raw.githubusercontent.com/GabrielEliezer/GabrielEliezer/main/assets/fx/h-cloud-en.svg" width="100%" alt="Cloud — AWS &amp; Google Cloud"/>

<p align="center">
  <img src="https://skillicons.dev/icons?i=aws,gcp,terraform,docker,linux,githubactions&theme=dark" alt="AWS, GCP, Terraform, Docker, Linux, GitHub Actions"/>
</p>

I design, deploy and operate production workloads on **both** major clouds — from containerized APIs on AWS to data pipelines on Google Cloud — always as **infrastructure as code** and with cost in mind.

<table>
<tr>
<td width="50%" valign="top">

<h3 align="center"><img src="https://skillicons.dev/icons?i=aws" height="28" align="center"/>&nbsp; Amazon Web Services</h3>
<p align="center"><sub>Production stack for an IIoT platform, written 100% in <b>Terraform</b>, with <code>cheap</code> and <code>scale</code> cost profiles.</sub></p>

<b>Compute & Containers</b><br>
<img src="https://img.shields.io/badge/ECS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white" alt="ECS"/> <img src="https://img.shields.io/badge/Fargate-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white" alt="Fargate"/> <img src="https://img.shields.io/badge/ECR-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white" alt="ECR"/><br><br>
<b>Data & Cache</b><br>
<img src="https://img.shields.io/badge/RDS_PostgreSQL-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white" alt="RDS PostgreSQL"/> <img src="https://img.shields.io/badge/ElastiCache_Redis-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white" alt="ElastiCache Redis"/> <img src="https://img.shields.io/badge/S3-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white" alt="S3"/><br><br>
<b>Network & Delivery</b><br>
<img src="https://img.shields.io/badge/VPC-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white" alt="VPC"/> <img src="https://img.shields.io/badge/ALB-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white" alt="ALB"/> <img src="https://img.shields.io/badge/CloudFront-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white" alt="CloudFront"/> <img src="https://img.shields.io/badge/VPC_Endpoints-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white" alt="VPC Endpoints"/><br><br>
<b>Security</b><br>
<img src="https://img.shields.io/badge/IAM-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white" alt="IAM"/> <img src="https://img.shields.io/badge/WAF-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white" alt="WAF"/> <img src="https://img.shields.io/badge/ACM-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white" alt="ACM"/> <img src="https://img.shields.io/badge/Secrets_Manager-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white" alt="Secrets Manager"/> <img src="https://img.shields.io/badge/Security_Groups-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white" alt="Security Groups"/><br><br>
<b>Observability</b><br>
<img src="https://img.shields.io/badge/CloudWatch-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white" alt="CloudWatch"/> <img src="https://img.shields.io/badge/Container_Insights-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white" alt="Container Insights"/><br><br>

</td>
<td width="50%" valign="top">

<h3 align="center"><img src="https://skillicons.dev/icons?i=gcp" height="28" align="center"/>&nbsp; Google Cloud</h3>
<p align="center"><sub>Data engineering and analytics: ingestion, streaming, orchestration and dashboards.</sub></p>

<b>Data & Analytics</b><br>
<img src="https://img.shields.io/badge/BigQuery-4285F4?style=flat-square&logo=googlecloud&logoColor=white" alt="BigQuery"/> <img src="https://img.shields.io/badge/Dataflow-4285F4?style=flat-square&logo=googlecloud&logoColor=white" alt="Dataflow"/> <img src="https://img.shields.io/badge/Looker_Studio-4285F4?style=flat-square&logo=googlecloud&logoColor=white" alt="Looker Studio"/><br><br>
<b>Messaging & Orchestration</b><br>
<img src="https://img.shields.io/badge/Pub%2FSub-4285F4?style=flat-square&logo=googlecloud&logoColor=white" alt="Pub/Sub"/> <img src="https://img.shields.io/badge/Cloud_Composer-4285F4?style=flat-square&logo=googlecloud&logoColor=white" alt="Cloud Composer"/><br><br>
<b>Serverless & Storage</b><br>
<img src="https://img.shields.io/badge/Cloud_Functions-4285F4?style=flat-square&logo=googlecloud&logoColor=white" alt="Cloud Functions"/> <img src="https://img.shields.io/badge/Cloud_Storage-4285F4?style=flat-square&logo=googlecloud&logoColor=white" alt="Cloud Storage"/><br><br>
<b>Observability</b><br>
<img src="https://img.shields.io/badge/Cloud_Logging-4285F4?style=flat-square&logo=googlecloud&logoColor=white" alt="Cloud Logging"/> <img src="https://img.shields.io/badge/Cloud_Monitoring-4285F4?style=flat-square&logo=googlecloud&logoColor=white" alt="Cloud Monitoring"/><br><br>

</td>
</tr>
<tr>
<td colspan="2" align="center">

<b>Across both clouds</b><br>
<img src="https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white" alt="Terraform"/> <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker"/> <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions"/> <img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black" alt="Linux"/> <img src="https://img.shields.io/badge/Nginx_%2F_Traefik-24A1C1?style=flat-square&logo=traefikproxy&logoColor=white" alt="Nginx / Traefik"/>

<b>Certifications & badges</b><br>
<a href="https://www.cloudskillsboost.google/public_profiles/64639017-b1e6-4d0f-b76b-5492c32a7105"><img src="https://img.shields.io/badge/Google_Cloud_Skills_Boost-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white" alt="Google Cloud Skills Boost"/></a>
<a href="https://www.credly.com/users/gabriel-eliezer"><img src="https://img.shields.io/badge/Credly_Badges-FF6B00?style=for-the-badge&logo=credly&logoColor=white" alt="Credly"/></a>

</td>
</tr>
</table>

<img src="https://raw.githubusercontent.com/GabrielEliezer/GabrielEliezer/main/assets/fx/divider.svg" width="100%" alt=""/>

<img src="https://raw.githubusercontent.com/GabrielEliezer/GabrielEliezer/main/assets/fx/h-stack-en.svg" width="100%" alt="Tech Stack"/>

**Backend**<br>
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=for-the-badge&logo=django&logoColor=white)
![DRF](https://img.shields.io/badge/Django_REST-A30000?style=for-the-badge&logo=django&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Celery](https://img.shields.io/badge/Celery-37814A?style=for-the-badge&logo=celery&logoColor=white)
![WebSocket](https://img.shields.io/badge/Channels_%2F_WebSocket-010101?style=for-the-badge&logo=socketdotio&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)

**Frontend**<br>
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![shadcn/ui](https://img.shields.io/badge/shadcn%2Fui-000000?style=for-the-badge&logo=shadcnui&logoColor=white)
![React Query](https://img.shields.io/badge/TanStack_Query-FF4154?style=for-the-badge&logo=reactquery&logoColor=white)
![Lovable](https://img.shields.io/badge/Lovable-FF5A5F?style=for-the-badge&logo=heart&logoColor=white)

**Mobile**<br>
![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)
![iOS](https://img.shields.io/badge/iOS-000000?style=for-the-badge&logo=apple&logoColor=white)

**Data & Messaging**<br>
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![TimescaleDB](https://img.shields.io/badge/TimescaleDB-FDB515?style=for-the-badge&logo=timescale&logoColor=black)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![MQTT](https://img.shields.io/badge/MQTT_%2F_Mosquitto-660066?style=for-the-badge&logo=eclipsemosquitto&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)

**Industrial Automation & IIoT**<br>
![Modbus](https://img.shields.io/badge/Modbus_TCP%2FRTU-555555?style=for-the-badge)
![OPC-UA](https://img.shields.io/badge/OPC--UA-0067B1?style=for-the-badge)
![Node-RED](https://img.shields.io/badge/Node--RED-8F0000?style=for-the-badge&logo=nodered&logoColor=white)
![PLC/HMI](https://img.shields.io/badge/PLC_%26_HMI-F7A41D?style=for-the-badge)
![Arduino](https://img.shields.io/badge/Arduino-00878F?style=for-the-badge&logo=arduino&logoColor=white)

**DevOps**<br>
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Traefik](https://img.shields.io/badge/Traefik-24A1C1?style=for-the-badge&logo=traefikproxy&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=for-the-badge&logo=terraform&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)

**Quality & Tooling**<br>
![Pytest](https://img.shields.io/badge/Pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=for-the-badge&logo=playwright&logoColor=white)
![Vitest](https://img.shields.io/badge/Vitest-6E9F18?style=for-the-badge&logo=vitest&logoColor=white)
![Postman](https://img.shields.io/badge/Postman-FF6C37?style=for-the-badge&logo=postman&logoColor=white)
![Swagger](https://img.shields.io/badge/Swagger-85EA2D?style=for-the-badge&logo=swagger&logoColor=black)
![Figma](https://img.shields.io/badge/Figma-F24E1E?style=for-the-badge&logo=figma&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![VS Code](https://img.shields.io/badge/VS_Code-007ACC?style=for-the-badge&logo=visualstudiocode&logoColor=white)

<img src="https://raw.githubusercontent.com/GabrielEliezer/GabrielEliezer/main/assets/fx/divider.svg" width="100%" alt=""/>

<img src="https://raw.githubusercontent.com/GabrielEliezer/GabrielEliezer/main/assets/fx/h-stats-en.svg" width="100%" alt="GitHub Stats"/>

<p align="center">
  <img height="170" src="https://github-readme-stats.vercel.app/api?username=GabrielEliezer&show_icons=true&theme=github_dark&hide_border=true" alt="GitHub Stats"/>
  <img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=GabrielEliezer&layout=compact&langs_count=8&theme=github_dark&hide_border=true" alt="Top Languages"/>
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com?user=GabrielEliezer&theme=github-dark-blue&hide_border=true" alt="GitHub Streak"/>
</p>

<img src="https://raw.githubusercontent.com/GabrielEliezer/GabrielEliezer/main/assets/fx/divider.svg" width="100%" alt=""/>

<img src="https://raw.githubusercontent.com/GabrielEliezer/GabrielEliezer/main/assets/fx/h-talk-en.svg" width="100%" alt="Let's talk"/>

Got a machine that needs to become data, a process still running on spreadsheets, or a system idea? Let's build it. Reach me on **[LinkedIn](https://www.linkedin.com/in/gabriel-eliezer-8aa729233/)**.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/GabrielEliezer/GabrielEliezer/output/github-snake-dark.svg"/>
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/GabrielEliezer/GabrielEliezer/output/github-snake.svg"/>
    <img alt="snake eating contributions" src="https://raw.githubusercontent.com/GabrielEliezer/GabrielEliezer/output/github-snake-dark.svg"/>
  </picture>
</p>

<p align="center">
  <img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0e7490,50:6d28d9,100:05050d&height=110&section=footer" alt="footer"/>
</p>
