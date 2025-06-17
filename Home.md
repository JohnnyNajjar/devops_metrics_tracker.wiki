# DevOps Metrics Tracker – Full Wiki by Johnny

**Author:** Johnny Najjar  
**Date:** June 17, 2024

---

## 🔍 Overview

This project is a minimal but production-style environment to demonstrate modern DevOps workflows in practice.  
Instead of abstract theory, it focuses on *experience*—with real tools, pipelines, containers, and jobs.

---

## 🧠 Why I Built This

You don’t learn DevOps by reading about it—you *live it*:

- You *see* CI/CD in action.
- You *build* and *run* containers with Docker.
- You *deploy* using GitHub Actions or GitLab CI.
- You *process data* using Spark, in a realistic containerized setup.

I wanted students to stop imagining DevOps and start doing it.  
No overkill. No fake microservices. Just a clean, working stack you can grow from.

---

## ⚙️ What It Does

This repo runs a PySpark job inside a Docker container.  
It’s a simple job—filtering a small dataset—but it proves the full setup works:

- The image builds from a Dockerfile
- `main.py` runs the Spark logic
- Output is logged and shown in terminal
- CI workflows verify Docker builds and run unit tests

It’s not a web server. No HTTP port, no GUI.  
It just works as a containerized data job.

---

## 🛠️ Stack Used

- **Python** – for scripting and Spark
- **Docker** – containerization
- **Apache Spark (via PySpark)** – batch data processing
- **GitHub Actions & GitLab CI/CD** – CI/CD pipelines
- **Shell scripts** – automation

---

## 🚀 How to Use It

### 1. Clone the repo

```bash
git clone https://github.com/JohnnyNajjar/devops_metrics_tracker.git
cd devops_metrics_tracker
```

### 2. Build the image

```bash
docker build -t devops-tracker .
```

### 3. Run the container

```bash
docker run devops-tracker
```

Expected output:

```plaintext
Filtered records: [Row(name='Alice', age=34), Row(name='Bob', age=45)]
✅ Spark job completed successfully
```

---

## 🔁 CI/CD Pipeline Details

### GitHub Actions

- File: `.github/workflows/docker-build.yml`
- Triggers on push
- Runs build, test, and push to GitHub Container Registry

### GitLab CI

- File: `.gitlab-ci.yml`
- Builds Docker image
- Runs test stages
- (Can be extended for deploy)

---

## 📂 File Tree

```
├── app/
│   ├── main.py            # Spark job
│   ├── test_main.py       # Unit test
│   └── requirements.txt   # Python dependencies
├── ci/
│   └── *.yml              # Optional split configs
├── .github/workflows/
│   └── docker-build.yml   # GitHub Actions workflow
├── .gitlab-ci.yml         # GitLab CI workflow
├── Dockerfile             # Build Python + Spark env
├── docker-compose.yml     # Optional local dev
├── deploy.sh              # Placeholder deploy script
├── .gitignore
├── .dockerignore
├── spark_run.png          # Screenshot of terminal output
└── README.md
```

---

## 📸 Screenshot Output

![Spark Output](spark_run.png)

---

## 📌 Key Lessons

1. **CI/CD isn’t magic.** It’s config + tests + automation.
2. **Docker makes builds reproducible.**
3. **Simple ≠ useless.** This stack can be extended to real production.

---

## 💡 Future Ideas

- Add flake8 + black linting
- Add test coverage reporting
- Push to GHCR with version tags
- Optionally explore k8s later—but not yet

---

## 👤 Maintainer

Johnny Najjar  
[johnny.najjar.dev@gmail.com](mailto:johnny.najjar.dev@gmail.com)


