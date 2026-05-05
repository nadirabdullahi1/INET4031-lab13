# Docker Lab: Kubernetes (Pods & Clusters)
**INET 4031 - Introductions to Systems**

This lab introduces k3s, a lightweight Kubernetes distribution built for environments exactly like your VM. Instead of telling your system how to run containers step by step, Kubernetes lets you declare what you want running, and then continuously works to keep reality matching that declaration. That model — called desired state — is the foundational concept behind the orchestration tools you will use throughout your career.

---

*The sections below are for you to fill out. Replace each placeholder with your own content before submitting. Having a detailed README is the best practice for showing your work in future GitHub repositories.*

---

# Project Overview

Ticket-tracking web application that runs as a three-tier stack: Apache, Flask, MariaDB. Users can create and view tickets through a browser or the API. The app is deployable via Docker Compose or Kubernetes.

# Prerequisites
Install on the VM before starting:
- Docker
- Docker Compose
- k3s
- kubectl
- curl

# Getting Started

git clone <repo-url>
cd <project-directory>

copy folders: apache/, app/, README.md, .gitignore from lab 12

docker compose down
docker compose ps - confirm all three containers are running

# Configuration

DB_HOST 

# Verification

./check-lab13.sh
make sure all tests are running

Also verify by
curl http://localhost:30080/health

curl http://localhost:30080/api/tickets

# Feedback (Optional)

<!-- Do you have any feedback you would like to give us after completing this lab? What are some things you enjoyed? What about others that you felt was lackluster? Or maybe there was something that we missed that you'd love for us to touch on! This will help us improve the INET 4031 lab experience. We appreciate everything we can get!  -->
