# CI/CD Tools and Practices Final Project

This repository contains my final project for the Coursera course **CI/CD Tools and Practices**. It demonstrates automated code quality checks and unit testing using GitHub Actions and OpenShift Pipelines (Tekton).

## Project Overview

The project implements a Flask-based REST API and automates its validation through two CI workflows:

- **GitHub Actions:** Runs Flake8 linting and Nose unit tests on pushes and pull requests to `main`.
- **OpenShift Pipelines (Tekton):** Clones the GitHub repository, cleans the workspace, installs dependencies, and runs unit tests.

## Technologies Used

- Python 3.9
- Flask
- Flake8
- Nose
- Git and GitHub
- GitHub Actions
- OpenShift
- Tekton Pipelines
- Persistent Volume Claims (PVC)

## Repository Structure

```text
.
├── .github/
│   └── workflows/
│       └── workflow.yml
├── .tekton/
│   ├── tasks.yml
│   ├── pipeline.yml
│   ├── pipeline-run.yml
│   └── pvc.yml
├── service/
│   ├── common/
│   └── routes.py
├── tests/
├── requirements.txt
├── Procfile
├── Dockerfile
└── README.md
