# 📥 Smart Download Manager

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Java Swing](https://img.shields.io/badge/GUI-Java%20Swing-007396?style=for-the-badge)
![Concurrency](https://img.shields.io/badge/Concept-Multithreading-7952B3?style=for-the-badge)
![Desktop App](https://img.shields.io/badge/Type-Desktop%20Application-198754?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Developed-success?style=for-the-badge)

### A Java-Based Desktop Application for Managing Multiple File Downloads Concurrently

Smart Download Manager is a desktop application developed using Java Swing and AWT. It allows users to download multiple files simultaneously through HTTP URLs and monitor each download using a graphical interface.

The application demonstrates practical software engineering concepts, including multithreading, concurrent task execution, HTTP communication, file handling, progress tracking, and object-oriented programming.

---

## 📑 Table of Contents

- [Overview](#-overview)
- [Problem Statement](#-problem-statement)
- [Key Features](#-key-features)
- [Project Objectives](#-project-objectives)
- [Technology Stack](#-technology-stack)
- [Project Architecture](#-project-architecture)
- [Project Structure](#-project-structure)
- [Application Workflow](#-application-workflow)
- [Core Components](#-core-components)
- [Concurrency Design](#-concurrency-design)
- [Getting Started](#-getting-started)
- [How to Use](#-how-to-use)
- [Testing](#-testing)
- [Learning Outcomes](#-learning-outcomes)
- [Future Improvements](#-future-improvements)
- [About](#-about)

---

## 📌 Overview

**Smart Download Manager** is a Java desktop application designed to simplify the process of downloading multiple files.

Traditional downloading approaches may require users to wait for one download to finish before starting another. This application addresses that limitation by allowing multiple download operations to execute concurrently.

Each download is treated as an independent task. The application manages these tasks and displays their progress and status through a graphical interface.

Developed as part of the **Software Construction & Development** course, the project demonstrates how different software engineering concepts can be combined to build a practical desktop application.

### What This Project Demonstrates

- Object-Oriented Programming (OOP)
- Multithreading and concurrency
- Java Swing and AWT development
- HTTP communication
- File input and output operations
- GUI event handling
- Modular software design
- Unit testing

---

## 🎯 Problem Statement

Downloading multiple files one after another can be time-consuming. Users may have to wait for an ongoing download to finish before starting another one.

Additionally, managing several downloads without a centralized interface makes it difficult to monitor their individual progress and completion status.

**Smart Download Manager solves this problem by:**

- Allowing multiple files to download simultaneously.
- Managing each download as an independent task.
- Displaying individual download progress.
- Providing a centralized interface to monitor all download operations.
- Automatically saving downloaded files to a local directory.

---

## ✨ Key Features

### 1. Concurrent File Downloads

- Download multiple files simultaneously.
- Handle each download as an independent task.
- Execute multiple download operations concurrently.
- Avoid waiting for one download to finish before starting another.

### 2. Real-Time Progress Tracking

- Monitor individual download progress.
- Display download information in a graphical table.
- Show progress through visual progress bars.
- Track the status of individual download tasks.

### 3. Interactive Desktop Interface

- Developed using Java Swing and AWT.
- Provides a graphical interface for managing downloads.
- Organizes download information in a structured table.
- Displays individual progress bars for easier monitoring.

### 4. Automatic File Management

- Save downloaded files locally.
- Use a designated downloads directory.
- Handle downloaded content through Java I/O operations.

### 5. Download Status Monitoring

- Maintain the status of individual download tasks.
- Track progress during download operations.
- Display completion information.

### 6. HTTP Communication Testing

- Includes a dedicated API testing utility.
- Helps verify HTTP download functionality.
- Supports testing of communication with remote file sources.

### 7. Unit Testing

- Includes tests for core downloading functionality.
- Helps verify the behavior of download operations.
- Supports more reliable application development.

---

## 🎯 Project Objectives

The main objectives of this project are to:

- Develop a desktop application using Java.
- Apply object-oriented programming principles.
- Implement concurrent execution for multiple downloads.
- Understand HTTP communication and file downloading.
- Display download progress through a graphical interface.
- Organize application functionality into reusable components.
- Practice testing and validating core application functionality.

---

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Java | Core programming language |
| Java Swing | Development of the desktop graphical interface |
| Java AWT | GUI components and rendering support |
| HTTP Connections | Communication with remote file sources |
| Multithreading | Running multiple downloads concurrently |
| Java I/O | Reading and saving downloaded files |
| Testing Framework | Testing core application functionality |

### Core Concepts Applied

- Object-Oriented Programming
- Multithreading and concurrency
- HTTP communication
- File handling and I/O operations
- GUI development
- Event handling
- Unit testing
- Modular software design

---

## 🏗️ Project Architecture

The application follows a modular architecture in which different components handle specific responsibilities.

The graphical interface receives user input and communicates with the download manager. The download manager coordinates individual download tasks, while each task handles its own HTTP connection and file-saving operations.

### High-Level Architecture

```text
              ┌──────────────────────┐
              │      User            │
              └──────────┬───────────┘
                         │
                         ▼
              ┌──────────────────────┐
              │       MainGui        │
              │    Java Swing/AWT    │
              └──────────┬───────────┘
                         │
                         ▼
              ┌──────────────────────┐
              │   DownloadManager    │
              └──────────┬───────────┘
                         │
              ┌──────────┼───────────┐
              │          │           │
              ▼          ▼           ▼
          ┌────────┐ ┌────────┐ ┌────────┐
          │ Task 1 │ │ Task 2 │ │ Task 3 │
          └───┬────┘ └───┬────┘ └───┬────┘
              │          │          │
              ▼          ▼          ▼
          ┌────────┐ ┌────────┐ ┌────────┐
          │ HTTP   │ │ HTTP   │ │ HTTP   │
          │ Source │ │ Source │ │ Source │
          └───┬────┘ └───┬────┘ └───┬────┘
              │          │          │
              ▼          ▼          ▼
          ┌────────┐ ┌────────┐ ┌────────┐
          │ File A │ │ File B │ │ File C │
          └────────┘ └────────┘ └────────┘

                         │
                         ▼
              ┌──────────────────────┐
              │  Progress Monitoring │
              │   and Status Updates │
              └──────────┬───────────┘
                         │
                         ▼
              ┌──────────────────────┐
              │     MainGui Table    │
              └──────────────────────┘
