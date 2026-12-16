<!-- Banner -->
<p align="center">
  <img width="100%" src="https://raw.githubusercontent.com/GabrielEliezer/GabrielEliezer/main/assets/banner-pt.svg" alt="Gabriel Eliezer"/>
</p>

<p align="center">
  <a href="https://github.com/GabrielEliezer">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&duration=3000&pause=900&color=00C2A8&center=true&vCenter=true&width=640&lines=Full+Stack+Developer+%E2%80%A2+Python+%2F+Django+%2B+React;IIoT+%26+Automa%C3%A7%C3%A3o+Industrial+(Modbus%2C+MQTT%2C+OPC-UA);Apps+mobile+com+Flutter+(Android+%26+iOS);Docker+%E2%80%A2+AWS+%E2%80%A2+Terraform+%E2%80%A2+CI%2FCD;Sistemas+completos%3A+da+m%C3%A1quina+ao+app" alt="Typing SVG"/>
  </a>
</p>

<p align="center">
  <a href="https://github.com/GabrielEliezer/GabrielEliezer/blob/main/README.md"><img src="https://img.shields.io/badge/English-1f6feb?style=flat-square" alt="English"/></a>
  <img src="https://img.shields.io/badge/Portugu%C3%AAs-00c2a8?style=flat-square" alt="Português"/>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/gabriel-eliezer-8aa729233/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="https://www.youtube.com/@Eliezer_TechLab/videos"><img src="https://img.shields.io/badge/YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="YouTube"/></a>
  <a href="https://www.credly.com/users/gabriel-eliezer"><img src="https://img.shields.io/badge/Credly-FF6B00?style=for-the-badge&logo=credly&logoColor=white" alt="Credly"/></a>
  <a href="https://www.cloudskillsboost.google/public_profiles/64639017-b1e6-4d0f-b76b-5492c32a7105"><img src="https://img.shields.io/badge/Google_Cloud_Skills-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white" alt="Google Cloud Skills Boost"/></a>
</p>

<img src="https://raw.githubusercontent.com/GabrielEliezer/GabrielEliezer/main/assets/fx/divider.svg" width="100%" alt=""/>

<img src="https://raw.githubusercontent.com/GabrielEliezer/GabrielEliezer/main/assets/fx/h-about-pt.svg" width="100%" alt="Sobre mim"/>

Sou desenvolvedor **full stack** e venho da **automação industrial**. Essa mistura é o meu diferencial: eu entendo tanto o **CLP e a IHM** na máquina quanto o **backend, o banco de dados e a tela** em que o gestor acompanha a produção.

- 🏭 Construo plataformas de **IIoT e supervisão industrial** que coletam dados de máquinas em tempo real e transformam isso em indicadores, alertas e relatórios.
- 💻 No dia a dia: **Python + Django** no backend, **React + TypeScript** no frontend e **Flutter** no mobile.
- ☁️ Coloco em produção com **Docker**, **Traefik**, **CI/CD** e infraestrutura na **AWS** escrita em **Terraform**.
- 🧩 Entrego sistemas **de ponta a ponta**: arquitetura, API, banco, web, app, deploy e monitoramento.
- 🎓 Análise e Desenvolvimento de Sistemas, Técnico em **Mecatrônica** e Técnico em Informática para Internet, todos pelo **SENAI**.

<img src="https://raw.githubusercontent.com/GabrielEliezer/GabrielEliezer/main/assets/fx/terminal-pt.svg" width="100%" alt="Terminal"/>

<details>
  <summary><b>⚡ Mais um pouco sobre mim</b></summary>
  <br>

  - 🔩 Já trabalhei com a comercialização de **CLPs e IHMs** importados, então conheço o hardware por dentro, não só a API.
  - 🎥 Compartilho o que aprendo sobre programação no canal **Eliezer TechLab**.
  - 🎨 Gosto de desenhar a tela no **Figma** antes de escrever o código e de deixar cada funcionalidade completa desde a primeira entrega.
</details>

<img src="https://raw.githubusercontent.com/GabrielEliezer/GabrielEliezer/main/assets/fx/divider.svg" width="100%" alt=""/>

<img src="https://raw.githubusercontent.com/GabrielEliezer/GabrielEliezer/main/assets/fx/h-build-pt.svg" width="100%" alt="O que eu construo"/>

### 🏭 Plataforma de supervisão industrial (IIoT / SCADA web)
Sistema **multi-tenant** que conversa direto com os CLPs, guarda séries temporais e mostra a produção **ao vivo** no navegador e no celular.

<img src="https://raw.githubusercontent.com/GabrielEliezer/GabrielEliezer/main/assets/fx/arch-pt.svg" width="100%" alt="Architecture"/>

- **Coleta e controle:** leitura periódica e **escrita de comandos** nos CLPs (coils e registradores), com permissões, confirmação de comandos críticos e log de auditoria.
- **Tempo real:** Django Channels + Daphne (ASGI) enviando o estado das máquinas por WebSocket.
- **Dados:** TimescaleDB para histórico de produção, OEE, turnos e relatórios em PDF.
- **Segurança:** autenticação JWT, isolamento por empresa via middleware, segredos fora do código.
- **Web:** React + TypeScript + Vite, Tailwind, shadcn/ui (Radix), TanStack Query, Recharts, i18n em 3 idiomas.
- **Mobile:** Flutter com Riverpod, go_router, login por biometria, tokens no Keychain/Keystore e painel ao vivo.
- **Infra:** Docker Compose + Traefik (HTTPS) no VPS, e uma stack **AWS em Terraform** pronta para escalar: ECS Fargate, RDS, ElastiCache, ALB, CloudFront, WAF, ECR, Secrets Manager e CloudWatch, com perfis de custo `cheap` e `scale`.
- **Qualidade:** GitHub Actions com testes (pytest, Vitest, Playwright) e varredura de segurança (Bandit).

### 🚚 App de expedição e logística (mobile-first)
Registro de máquinas despachadas com **fotos por categoria** tiradas pelo celular. O app reduz as imagens antes de enviar, manda uma por vez com repetição automática quando a conexão cai, aceita HEIC do iPhone e gera miniaturas e `.zip` por categoria. Feito em **Django**, Pillow, Gunicorn e Docker.

### 📚 Catálogo técnico de peças
Peças organizadas por máquina e categoria, com fotos e fornecedores. O catálogo de cada máquina sai em **PDF** com capa ilustrada. Feito em **React + TypeScript** (prototipado com Lovable) e jsPDF.

### 📡 Outros projetos
- 🛰️ **Rastreamento veicular:** posição e histórico de frotas em mapa.
- 🧾 **ERPs e gestão empresarial:** estoque, financeiro, vendas e consultoria.
- 🛒 **E-commerce:** lojas virtuais com checkout e integração de pagamentos.
- 📥 **Automação de documentos:** leitura de PDFs para controle de importações.
- ⚙️ **Microsserviços de monitoramento** em **FastAPI**, com frontend servido por Nginx.

<img src="https://raw.githubusercontent.com/GabrielEliezer/GabrielEliezer/main/assets/fx/divider.svg" width="100%" alt=""/>

<img src="https://raw.githubusercontent.com/GabrielEliezer/GabrielEliezer/main/assets/fx/h-how-pt.svg" width="100%" alt="Como eu construo"/>

<img src="https://raw.githubusercontent.com/GabrielEliezer/GabrielEliezer/main/assets/fx/cards-pt.svg" width="100%" alt="How I build"/>

<img src="https://raw.githubusercontent.com/GabrielEliezer/GabrielEliezer/main/assets/fx/divider.svg" width="100%" alt=""/>

<img src="https://raw.githubusercontent.com/GabrielEliezer/GabrielEliezer/main/assets/fx/h-cloud-pt.svg" width="100%" alt="Cloud — AWS e Google Cloud"/>

<p align="center">
  <img src="https://skillicons.dev/icons?i=aws,gcp,terraform,docker,linux,githubactions&theme=dark" alt="AWS, GCP, Terraform, Docker, Linux, GitHub Actions"/>
</p>

Projeto, coloco em produção e opero sistemas nas **duas** principais clouds: de APIs em containers na AWS a pipelines de dados no Google Cloud, sempre com **infraestrutura como código** e de olho no custo.

<table>
<tr>
<td width="50%" valign="top">

<h3 align="center"><img src="https://skillicons.dev/icons?i=aws" height="28" align="center"/>&nbsp; Amazon Web Services</h3>
<p align="center"><sub>Stack de produção de uma plataforma IIoT, 100% em <b>Terraform</b>, com perfis de custo <code>cheap</code> e <code>scale</code>.</sub></p>

<b>Computação e containers</b><br>
<img src="https://img.shields.io/badge/ECS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white" alt="ECS"/> <img src="https://img.shields.io/badge/Fargate-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white" alt="Fargate"/> <img src="https://img.shields.io/badge/ECR-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white" alt="ECR"/><br><br>
<b>Dados e cache</b><br>
<img src="https://img.shields.io/badge/RDS_PostgreSQL-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white" alt="RDS PostgreSQL"/> <img src="https://img.shields.io/badge/ElastiCache_Redis-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white" alt="ElastiCache Redis"/> <img src="https://img.shields.io/badge/S3-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white" alt="S3"/><br><br>
<b>Rede e entrega</b><br>
<img src="https://img.shields.io/badge/VPC-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white" alt="VPC"/> <img src="https://img.shields.io/badge/ALB-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white" alt="ALB"/> <img src="https://img.shields.io/badge/CloudFront-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white" alt="CloudFront"/> <img src="https://img.shields.io/badge/VPC_Endpoints-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white" alt="VPC Endpoints"/><br><br>
<b>Segurança</b><br>
<img src="https://img.shields.io/badge/IAM-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white" alt="IAM"/> <img src="https://img.shields.io/badge/WAF-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white" alt="WAF"/> <img src="https://img.shields.io/badge/ACM-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white" alt="ACM"/> <img src="https://img.shields.io/badge/Secrets_Manager-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white" alt="Secrets Manager"/> <img src="https://img.shields.io/badge/Security_Groups-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white" alt="Security Groups"/><br><br>
<b>Observabilidade</b><br>
<img src="https://img.shields.io/badge/CloudWatch-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white" alt="CloudWatch"/> <img src="https://img.shields.io/badge/Container_Insights-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white" alt="Container Insights"/><br><br>

</td>
<td width="50%" valign="top">

<h3 align="center"><img src="https://skillicons.dev/icons?i=gcp" height="28" align="center"/>&nbsp; Google Cloud</h3>
<p align="center"><sub>Engenharia e análise de dados: ingestão, streaming, orquestração e dashboards.</sub></p>

<b>Dados e analytics</b><br>
<img src="https://img.shields.io/badge/BigQuery-4285F4?style=flat-square&logo=googlecloud&logoColor=white" alt="BigQuery"/> <img src="https://img.shields.io/badge/Dataflow-4285F4?style=flat-square&logo=googlecloud&logoColor=white" alt="Dataflow"/> <img src="https://img.shields.io/badge/Looker_Studio-4285F4?style=flat-square&logo=googlecloud&logoColor=white" alt="Looker Studio"/><br><br>
<b>Mensageria e orquestração</b><br>
<img src="https://img.shields.io/badge/Pub%2FSub-4285F4?style=flat-square&logo=googlecloud&logoColor=white" alt="Pub/Sub"/> <img src="https://img.shields.io/badge/Cloud_Composer-4285F4?style=flat-square&logo=googlecloud&logoColor=white" alt="Cloud Composer"/><br><br>
<b>Serverless e armazenamento</b><br>
<img src="https://img.shields.io/badge/Cloud_Functions-4285F4?style=flat-square&logo=googlecloud&logoColor=white" alt="Cloud Functions"/> <img src="https://img.shields.io/badge/Cloud_Storage-4285F4?style=flat-square&logo=googlecloud&logoColor=white" alt="Cloud Storage"/><br><br>
<b>Observabilidade</b><br>
<img src="https://img.shields.io/badge/Cloud_Logging-4285F4?style=flat-square&logo=googlecloud&logoColor=white" alt="Cloud Logging"/> <img src="https://img.shields.io/badge/Cloud_Monitoring-4285F4?style=flat-square&logo=googlecloud&logoColor=white" alt="Cloud Monitoring"/><br><br>

</td>
</tr>
<tr>
<td colspan="2" align="center">

<b>Nas duas clouds</b><br>
<img src="https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white" alt="Terraform"/> <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker"/> <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions"/> <img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black" alt="Linux"/> <img src="https://img.shields.io/badge/Nginx_%2F_Traefik-24A1C1?style=flat-square&logo=traefikproxy&logoColor=white" alt="Nginx / Traefik"/>

<b>Certificações e badges</b><br>
<a href="https://www.cloudskillsboost.google/public_profiles/64639017-b1e6-4d0f-b76b-5492c32a7105"><img src="https://img.shields.io/badge/Google_Cloud_Skills_Boost-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white" alt="Google Cloud Skills Boost"/></a>
<a href="https://www.credly.com/users/gabriel-eliezer"><img src="https://img.shields.io/badge/Credly_Badges-FF6B00?style=for-the-badge&logo=credly&logoColor=white" alt="Credly"/></a>

</td>
</tr>
</table>

<img src="https://raw.githubusercontent.com/GabrielEliezer/GabrielEliezer/main/assets/fx/divider.svg" width="100%" alt=""/>

<img src="https://raw.githubusercontent.com/GabrielEliezer/GabrielEliezer/main/assets/fx/h-stack-pt.svg" width="100%" alt="Tech Stack"/>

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

**Dados e mensageria**<br>
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![TimescaleDB](https://img.shields.io/badge/TimescaleDB-FDB515?style=for-the-badge&logo=timescale&logoColor=black)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![MQTT](https://img.shields.io/badge/MQTT_%2F_Mosquitto-660066?style=for-the-badge&logo=eclipsemosquitto&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)

**Automação industrial e IIoT**<br>
![Modbus](https://img.shields.io/badge/Modbus_TCP%2FRTU-555555?style=for-the-badge)
![OPC-UA](https://img.shields.io/badge/OPC--UA-0067B1?style=for-the-badge)
![Node-RED](https://img.shields.io/badge/Node--RED-8F0000?style=for-the-badge&logo=nodered&logoColor=white)
![CLP/IHM](https://img.shields.io/badge/CLP_%26_IHM-F7A41D?style=for-the-badge)
![Arduino](https://img.shields.io/badge/Arduino-00878F?style=for-the-badge&logo=arduino&logoColor=white)

**DevOps**<br>
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Traefik](https://img.shields.io/badge/Traefik-24A1C1?style=for-the-badge&logo=traefikproxy&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=for-the-badge&logo=terraform&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)

**Qualidade e ferramentas**<br>
![Pytest](https://img.shields.io/badge/Pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=for-the-badge&logo=playwright&logoColor=white)
![Vitest](https://img.shields.io/badge/Vitest-6E9F18?style=for-the-badge&logo=vitest&logoColor=white)
![Postman](https://img.shields.io/badge/Postman-FF6C37?style=for-the-badge&logo=postman&logoColor=white)
![Swagger](https://img.shields.io/badge/Swagger-85EA2D?style=for-the-badge&logo=swagger&logoColor=black)
![Figma](https://img.shields.io/badge/Figma-F24E1E?style=for-the-badge&logo=figma&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![VS Code](https://img.shields.io/badge/VS_Code-007ACC?style=for-the-badge&logo=visualstudiocode&logoColor=white)

<img src="https://raw.githubusercontent.com/GabrielEliezer/GabrielEliezer/main/assets/fx/divider.svg" width="100%" alt=""/>

<img src="https://raw.githubusercontent.com/GabrielEliezer/GabrielEliezer/main/assets/fx/h-stats-pt.svg" width="100%" alt="GitHub Stats"/>

<p align="center">
  <img height="170" src="https://github-readme-stats.vercel.app/api?username=GabrielEliezer&show_icons=true&theme=github_dark&hide_border=true" alt="GitHub Stats"/>
  <img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=GabrielEliezer&layout=compact&langs_count=8&theme=github_dark&hide_border=true" alt="Top Languages"/>
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com?user=GabrielEliezer&theme=github-dark-blue&hide_border=true" alt="GitHub Streak"/>
</p>

<img src="https://raw.githubusercontent.com/GabrielEliezer/GabrielEliezer/main/assets/fx/divider.svg" width="100%" alt=""/>

<img src="https://raw.githubusercontent.com/GabrielEliezer/GabrielEliezer/main/assets/fx/h-talk-pt.svg" width="100%" alt="Vamos conversar?"/>

Tem uma máquina que precisa virar dado, um processo que ainda roda em planilha ou uma ideia de sistema? Bora construir. Me chama no **[LinkedIn](https://www.linkedin.com/in/gabriel-eliezer-8aa729233/)**.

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
