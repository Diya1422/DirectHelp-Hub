# DirectHelp-Hub - AGENTS.md

## Project
DirectHelp-Hub is a simple website where users can share their problem (career, study, health, motivation). Admin can view it and help them on WhatsApp.

Made by: Diya Sharma
Live URL: https://diya1422.github.io/DirectHelp-Hub/

## Problem
When people face career or study problems, they don't know whom to ask. DirectHelp-Hub solves this problem by connecting them to help in one click.

## Tech Stack
- Frontend: HTML, CSS, JavaScript (Glassmorphism UI, Dark/Light Mode)
- Backend: Java (No Framework)
- Storage: JSON File (JsonStorage.java)
- Hosting: GitHub Pages

## Project Structure
- index.html - Main form
- admin.html - Admin panel
- style.css, admin.css - Design
- app.js, admin.js - Frontend logic
- Request.java - Data model
- RequestService.java - Validation + Save logic
- AdminService.java - Search + Delete logic
- JsonStorage.java - Save to file
- Config.java - WhatsApp number config

## Java OOP Concepts Used
- Encapsulation: Private fields + getters/setters in Request.java
- Class & Object: Separate classes for Request, RequestService, AdminService
- Abstraction: Save/load logic hidden inside JsonStorage.java

## How to Run
1. Frontend: Open index.html in browser
2. Backend (Java): Run `javac *.java` then `java Main`
3. Admin Panel: Open admin.html

## AI / Codex Usage
This project was improved with AI assistance using Claude AI for:
1. Understand - To understand project flow
2. Plan - To improve UI
3. Build - To add validation
4. Fix - To make admin search case-insensitive
5. Document - To create this AGENTS.md

Note: Codex required a paid Plus subscription, so Claude AI was used for assistance. All AI suggestions were manually reviewed and committed by Diya Sharma.

## Evidence
- Screenshots of AI prompts saved in Evidence Pack
- GitHub commit history shows AI-assisted changes