<img src="https://raw.githubusercontent.com/mahmoud0alabsi/mahmoud0alabsi/main/assets/images/github_cover.png" alt="Mahmoud Alabsi, Software Engineer">

# Hi, I'm Mahmoud 👋

I'm a software engineer in Amman, Jordan. I build backends and mobile apps, and I run the cloud infrastructure underneath them, mostly with Django, Flutter, AWS, Terraform and Kubernetes.

- Software Engineer at [ArabGT](https://www.arabgt.com), and part-time DevOps Engineer at [Smart Cloud Group](https://smartcloudiq.com)
- Building [Masna](https://github.com/mahmoud0alabsi/masna), an open-source software factory for solo developers
- B.Sc. in Computer Engineering, University of Jordan

[LinkedIn](https://www.linkedin.com/in/mahmoud-alabsi) · [Email](mailto:malabsi034@gmail.com) · [Resume](https://drive.google.com/file/d/1G7BOd3AQz-iuTVtbi2ULrVs0ONJuCXgx/view?usp=sharing)

## Featured project: Masna (مصنع)

<p><a href="https://github.com/mahmoud0alabsi/masna">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/mahmoud0alabsi/masna/main/docs/brand/banner-dark.png">
    <img src="https://raw.githubusercontent.com/mahmoud0alabsi/masna/main/docs/brand/banner-light.png" alt="Masna (مصنع): the factory for your code. Queue a task, review the result.">
  </picture>
</a></p>

Masna turns a written task into a reviewed, tested pull request, running on your own machine. It is built for one developer first.

- **Plans before it builds.** An agent reads the repo and writes a plan, and nothing is built until you approve it.
- **Builds and reviews in a sandbox.** Claude Code or Codex makes the change in a Docker container, your tests run, and another agent reviews the result and sends problems back to be fixed.
- **Keeps pull requests moving.** It fixes failing CI, answers review comments and resolves merge conflicts, with a limit before it hands the PR back to you.
- **Merge rules enforced by code.** Every PR is judged against a policy in your repo. An AI can raise a PR's risk, never lower it.
- **Watches main.** After a merge it follows CI and prepares a revert if the merge broke something.
- **Shows its work.** A local dashboard tracks every task, agent run, PR and dollar spent.

**Built with:** TypeScript, Node.js, Docker, Claude Code, Codex · [See the repo](https://github.com/mahmoud0alabsi/masna)

## Experience

### Software Engineer · [ArabGT](https://www.arabgt.com)
*Aug 2025 – Present · Amman, Jordan · Full-time*

- Designed a new system architecture and led the move to it, improving scalability, maintainability and performance.
- Cut AWS infrastructure costs by **over 35%** with autoscaling, managed schedules for non-production environments, CloudFront, and better use of reserved capacity across ECS, RDS and ElastiCache Redis.
- Built a Terraform-based disaster recovery setup that can rebuild the full infrastructure and restore databases and object storage, with a **tested recovery time under one hour**.
- Engineered encrypted backup pipelines with independent copies across several AWS regions and on-premises.
- Design and optimize REST APIs in Django, including PostgreSQL data models, query optimization, Redis caching, and Celery for background and scheduled work.
- Develop new features for cross-platform mobile apps in Flutter.
- Build and maintain Docker-based CI/CD pipelines in GitHub Actions, with automated tests, architecture checks and API documentation validation.

### DevOps Engineer · [Smart Cloud Group](https://smartcloudiq.com)
*Sep 2026 – Nov 2026 · Remote · Part-time*

- Designed and built on-premises infrastructure for running applications on self-hosted servers.
- Set up and manage Kubernetes clusters, including nodes, workloads and application deployments.
- Introduced Devtron as a central platform, so developers can monitor cluster resources and deploy from a web interface.
- Manage networking, ingress controllers and service exposure for secure, reliable connectivity.
- Built a central observability stack for metrics, logs and traces with OpenTelemetry, Prometheus, Loki, Tempo and Grafana.

### Software Engineer · [Madeed](https://www.madeed.co)
*May 2025 – Mar 2026 · Riyadh, Saudi Arabia · Remote, part-time*

- Developed cross-platform mobile apps in Flutter and React Native, using Bloc and Zustand for state management.
- Built a web administration platform with React and Refine to manage client information and laboratory results.
- Designed Supabase database schemas and authentication workflows for secure data management.
- Managed production deployment and monitoring, including iOS release configuration and App Store publishing.

### Software Engineer · [Numenor Health](https://numenor.health)
*Feb 2024 – Apr 2025 · United Kingdom · Remote, part-time*

- Developed the web and mobile apps of a digital health platform with Django and Flutter, where patients see their health assessments and personalized recommendations.
- Built automated pipelines that extract, transform and structure uploaded laboratory results, and feed them into interactive dashboards.
- Integrated Firebase Authentication and Cloud Storage for secure sign-in and file management.
- Built the admin panel that doctors and administrators use to manage users, upload test results and oversee dashboard content.

## Tech stack

**Backend and data**

<img src="https://skillicons.dev/icons?i=py,django,fastapi,java,spring,nodejs,postgres,mysql,redis,supabase,firebase" height="40" alt="Python, Django, FastAPI, Java, Spring, Node.js, PostgreSQL, MySQL, Redis, Supabase, Firebase">

**Mobile and web**

<img src="https://skillicons.dev/icons?i=flutter,dart,react,ts,js" height="40" alt="Flutter, Dart, React and React Native, TypeScript, JavaScript">

**Cloud and DevOps**

<img src="https://skillicons.dev/icons?i=aws,gcp,kubernetes,docker,terraform,githubactions,prometheus,grafana" height="40" alt="AWS, Google Cloud, Kubernetes, Docker, Terraform, GitHub Actions, Prometheus, Grafana">

## More projects

### CodeSpace
*Apr 2025 – May 2025 · Final project of the Atypon Software Engineer Training Program*

A collaborative code editor where several people work on the same files at the same time, with project and version control features.

- Project management, branch creation and commit tracking.
- REST APIs in Spring Boot and a React frontend.
- A separate real-time server in Node.js, using WebSockets and Yjs to keep everyone's edits in sync.

**Built with:** Spring Boot, React, Node.js, WebSockets, Yjs<br>
[Video tour](https://youtu.be/xTDq5a8hy6A) · [Backend](https://github.com/mahmoud0alabsi/CSE-SpringBoot) · [Frontend](https://github.com/mahmoud0alabsi/CSE-React) · [Sync server](https://github.com/mahmoud0alabsi/CSE-yjs-server)

### Masaqat (مساقات)
*Apr 2023 – Jan 2025 · Founder and developer*

An online academic platform with digital tools for student councils across Jordanian universities. It reached **over 3,000 active users** at multiple institutions.

- Developed the website in Django, from the backend logic to a responsive interface with Bootstrap and AJAX.
- Designed and managed the MySQL databases, including schema design, optimization and production deployment.
- Integrated external services, including the OpenAI API, and ran the deployment on Google Cloud.

**Built with:** Django, MySQL, Bootstrap, JavaScript, OpenAI API, Google Cloud

### ArkenAI
*Jul 2024 – Sep 2024 · Remote, United Kingdom*

An AI-powered web platform that writes medical reports from doctor–patient conversations.

- Transcribes the recorded conversation with speech-to-text, then cleans and prepares the transcript.
- Uses large language models to turn it into a structured report that clinicians can read easily.
- Built in Django and JavaScript, and deployed on Google Cloud.

**Built with:** Django, JavaScript, SQL, OpenAI API, Google Cloud · [Repository](https://github.com/mahmoud0alabsi/ArkenAI-MedicalReportGenerationPlatform)

### Swtak (صوتك, "Your Voice")
*🏆 6th place, Crown Prince Government Applications Award*

A civic engagement app where citizens propose, evaluate and vote on parliamentary and municipal development projects.

- Brings community priorities to the surface and supports transparent decisions through public participation.
- Built the Flutter app with a focus on accessibility, responsiveness and smooth use across devices.

**Built with:** Flutter, Firebase, BLoC · [Repository](https://github.com/mahmoud0alabsi/Swtak-CivicEngagementPlatform)

### Itmaan (اطمئن, "Rest Assured")

A mobile app that improves communication between hospital staff and patients' families.

- Gives families real-time updates on a patient's status, so they face less uncertainty during treatment.
- Built in Flutter with a clean, simple interface and Provider for state management.

**Built with:** Flutter, Provider · [Repository](https://github.com/mahmoud0alabsi/Itmaan-healthcare)
