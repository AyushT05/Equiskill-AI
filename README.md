# Equiskill-AI

An AI-powered learning ecosystem designed to make quality education accessible, affordable, and personalized for students across diverse linguistic and socio-economic backgrounds in India.

**Live Platform:** https://equiskill.vercel.app

---

## Overview

Equiskill-AI is a modular platform that combines AI-driven tools with a scalable architecture to deliver end-to-end learning solutions. It focuses on reducing barriers in education by providing personalized content, multi-language support, and interactive learning experiences.

---

## Architecture

This repository acts as a container for multiple independent services using Git submodules. Each component is developed and maintained separately to ensure scalability and clear separation of concerns.

Core modules include:

* Core Platform
* Student Application
* Course Engine
* AI Services
* Chat System
* LMS Infrastructure

---

## Features

### 1. Course Marketplace (Equiskill Core)

A platform for discovering and accessing structured courses across school and university levels.

Key capabilities:

* Browse courses by class, subject, and language
* Affordable content created by instructors
* Structured learning paths

Instructor interaction:

* Students can communicate directly with instructors after purchasing a course
* Enables real-time doubt resolution and guided learning

---

### 2. AI Exam Preparation Tool

An automated system for generating personalized study material.

Workflow:

* User selects class, subject, and difficulty level

Generated outputs:

* Notes
* Quizzes with performance analysis
* Flashcards
* Question banks

This reduces manual effort and enables targeted exam preparation.

---

### 3. AI Course Generator

A system that allows users to generate complete courses dynamically.

Inputs:

* Difficulty level
* Language
* Duration
* Number of chapters
* Video inclusion preference

Outputs:

* Structured course content
* Chapter-wise breakdown

This enables scalable content creation without traditional overhead.

---

### 4. AI Notes Summarizer and Doubt Solver

A document-based learning assistant.

Capabilities:

* Upload notes or PDFs
* Generate summaries and explanations
* Ask contextual questions

Technical approach:

* Retrieval-Augmented Generation (RAG) for context-aware responses

Additional feature:

* Export full conversations as documents

---

### 5. Discussion Platform

A community-driven Q&A system similar to Stack Overflow or Quora.

Features:

* Topic-based discussions (science, mathematics, ML, etc.)
* Peer-to-peer knowledge sharing
* Structured question and answer format

This promotes collaborative learning within the platform.

---

## Platform Preview

### Core Platform (Home)

<p align="center">
  <img src="images/Equiskill-home.jpg" width="75%" />
</p>

---

### AI Exam Preparation Tool

<p align="center">
  <img src="images/Equiskill-Exam-prep.jpg" width="45%" />
  <img src="images/Equiskill-Exam-prep-overview.png" width="45%" />
</p>

---

### AI Course Generator

<p align="center">
  <img src="images/Equiskill-Course-Gen-page.jpg" width="45%" />
  <img src="images/Equiskill-Course.jpg" width="45%" />
</p>

---

### AI Notes Summarizer

<p align="center">
  <img src="images/Equiskill-notes-summarizer.jpg" width="45%" />
  <img src="images/Equiskill-Note-Summarizer-overview.jpg" width="45%" />
</p>

---

### Discussion Platform

<p align="center">
  <img src="images/Equiskill-Discussions.jpg" width="75%" />
</p>


---

## Tech Stack

Frontend:

* Next.js

Backend and AI:

* Gemini AI (LLM API)
* Convex DB (chat storage and PDF chunking)

Databases:

* Prisma ORM
* Drizzle ORM
* Neon DB
* Aiven Cloud

File Handling:

* UploadThing

Authentication:

* Clerk

---

## System Highlights

* Modular architecture with independent services
* AI-driven content generation and interaction
* Retrieval-based document intelligence
* Scalable and flexible backend design

---

## Notes

* This repository uses Git submodules
* Each module is independently maintained
* Updates are not automatically synchronized

---

## Author

N S Ayush Thanthri
