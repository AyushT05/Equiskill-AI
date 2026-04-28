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

<p align="center">
  <img src="images/Equiskill-home.jpg" width="75%" />
</p>

<p align="center"><em>Browse and access structured courses across subjects, levels, and languages.</em></p>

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

<p align="center">
  <img src="images/Equiskill-Exam-prep.jpg" width="45%" />
  <img src="images/Equiskill-Exam-prep-overview.png" width="45%" />
</p>

<p align="center"><em>Generate personalized study material and track performance instantly.</em></p>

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

<p align="center">
  <img src="images/Equiskill-Course-Gen-page.jpg" width="45%" />
  <img src="images/Equiskill-Course.jpg" width="45%" />
</p>

<p align="center"><em>Create fully structured courses tailored to user preferences using AI.</em></p>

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

<p align="center">
  <img src="images/Equiskill-notes-summarizer.jpg" width="45%" />
  <img src="images/Equiskill-Note-Summarizer-overview.jpg" width="45%" />
</p>

<p align="center"><em>Turn static notes into interactive, AI-assisted learning sessions.</em></p>

---

### 5. Discussion Platform

A community-driven Q&A system similar to Stack Overflow or Quora.

Features:

* Topic-based discussions (science, mathematics, ML, etc.)
* Peer-to-peer knowledge sharing
* Structured question and answer format

This promotes collaborative learning within the platform.

<p align="center">
  <img src="images/Equiskill-Discussions.jpg" width="75%" />
</p>

<p align="center"><em>Engage in structured discussions and resolve doubts collaboratively.</em></p>

---

## Tech Stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=nextjs,react,nodejs,prisma,postgres,ts" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Gemini%20AI-4285F4?style=for-the-badge&logo=google&logoColor=white"/>
  <img src="https://img.shields.io/badge/Convex-000000?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Clerk-6C47FF?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/UploadThing-FF6B6B?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Drizzle-000000?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/NeonDB-00E599?style=for-the-badge"/>
</p>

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
