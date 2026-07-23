# Course Listing — Backend

A REST API backend for a course listing web application, built with Node.js and Express, using Sequelize to connect to a MySQL/MariaDB database (deployed on Amazon RDS).

> **Note:** This is the backend half of a two-repo project. The companion frontend repo (Vue) lives here: **[course-listing-frontend](https://github.com/chloewalkerrr/course-listing-frontend.git)** — the two work together as a single application.

This was a **group project** built by a team of four as part of CMSC 4123 (Software Engineering IV), following Agile/Scrum methodology across three one-week sprints. We worked in feature branches off a shared `dev` branch, used pull requests to review each other's work, and set up GitHub Actions to auto-deploy to AWS on merge.

## Tech stack

- Node.js / Express
- Sequelize ORM
- MySQL / MariaDB (Amazon RDS)
- Git & GitHub (feature branches, pull requests, code review)
- GitHub Actions (CI/CD deploy pipeline to AWS)

## What it does

Provides the API endpoints for managing a list of college courses — creating, viewing, editing, and connects to a hosted database for persistence.

## My role

I was one of four contributors on this team, working primarily on the database connection layer — setting up and testing the MariaDB connection, database config, and environment setup that got the app to a working MVP state. Full commit history is preserved in this repo.

---

**Note:** This repository was copied from the [original team project](https://github.com/Heibetz/project2-backend) to showcase in my personal portfolio. The code is our team's original work from the course.

**AI disclosure:** This README's wording was drafted with AI assistance and reviewed by me.
