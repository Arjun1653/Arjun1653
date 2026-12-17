# Arjun Padewar

I build full-stack applications, distributed systems, and applied ML tools.

**Open to software engineering and ML engineering internships** · India  
[Email](mailto:arjunpadewar1@gmail.com) · [LinkedIn](https://linkedin.com/in/arjun-padewar)

## Featured projects

### [Nimbus](https://github.com/Arjun1653/Nimbus) · Distributed systems

A self-hosted cloud platform with a Go key-value store, a checksummed write-ahead log, Raft consensus, a Docker scheduler, and a React dashboard for metrics and logs. In a three-node demo on one Docker host, killing the leader triggered re-election and rescheduling. The cluster restored all three workload replicas, and a mock-provider incident report survived a monitor restart. Live Claude verification is pending. [Failover results and milestones](https://github.com/Arjun1653/Nimbus/blob/main/docs/STATUS.md)

### [Daybreak](https://github.com/Arjun1653/daybreak-job-tracker) · Full-stack engineering

A local job-search dashboard for students and early-career engineers in India. Scheduled scans collect openings from employer career pages. The shortlist explains matches using skills, pay, location, and eligibility. Optional local Ollama helps choose search queries and review ambiguous postings. For supported forms, applicants approve the résumé and answers before Playwright submits them. Daybreak records each attempt and blocks retries when delivery is uncertain. Built with Django, PostgreSQL, Celery, Redis, Playwright, and Docker Compose. [Demo screenshot](https://github.com/Arjun1653/daybreak-job-tracker/blob/main/docs/images/opportunity-inbox.png)

### [Autonomous Coding Agent](https://github.com/Arjun1653/autonomous-coding-agent) · Developer tools

A Python coding agent with terminal and browser interfaces. It inspects repositories, applies patches, and runs tests, static analysis, and model review. Failed checks can trigger a bounded fix-and-retest loop. It routes routine work to Qwen2.5-Coder through Ollama and selected reviews to Claude, with prompt caching for both providers.

## More projects

| Project | What I built or contributed |
| --- | --- |
| **LoveWiz** · Private repository | Matrimony platform with matchmaking, real-time chat, and role-based CRM dashboards for admins, franchises, collectors, and vendors. A shared Django REST API serves the React web apps and Flutter mobile client. |
| **[Hardware Object Detection](https://github.com/Arjun1653/hardware-object-detection-yolo)** | YOLOv8 detects bolts, screws, nuts, and washers in images or webcam feeds. The documented YOLOv8s run reached **0.732 mAP50** and **0.500 mAP50–95** on the validation set. |
| **[CAT 2026 Prep Tracker](https://github.com/Arjun1653/Cat-Tracker)** | Flask and SQLite study planner that turns unfinished topics into daily targets, tracks practice and mock exams, and shows mistakes and syllabus gaps. |
| **[Algorhythm](https://github.com/Arjun1653/Algorhythm/tree/main/algorhythm)** | Offline-first Flutter app for data structures and algorithms practice, with spaced repetition, the Striver A2Z roadmap, and streak tracking. |
| **[BrokeNoMore](https://github.com/Arjun1653/Broke-No-More-App)** | Flutter and SQLite Android expense tracker with wallet budgets, reviewable SMS imports, and JSON import from its Flask desktop companion. The desktop app uses scikit-learn for spending insights and local Ollama for expense categorization. |
| **[Halo CME Detection](https://github.com/Arjun1653/Halo-CME-Detection)** | Explored halo coronal mass ejection detection in a notebook using Aditya-L1 particle data. Contributed [labeled data](https://github.com/prajakta2005/CME_Prediction/commit/08d207a5373795d5c71eb531ecfd1c124cd4dfce) to the team project. |

## Technical skills

**Languages** · Python, Go, TypeScript, Dart  
**Web and mobile** · Django, Flask, React, Flutter  
**Data and infrastructure** · PostgreSQL, SQLite, Redis, Celery, Docker  
**Applied ML** · PyTorch, YOLOv8, scikit-learn, Ollama
