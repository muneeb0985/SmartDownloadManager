
# 📥 Smart Download Manager

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Java Swing](https://img.shields.io/badge/GUI-Java%20Swing-007396?style=for-the-badge)
![Multithreading](https://img.shields.io/badge/Concept-Multithreading-7952B3?style=for-the-badge)
![Desktop App](https://img.shields.io/badge/Type-Desktop%20Application-198754?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Developed-success?style=for-the-badge)

### A Java-Based Desktop Application for Managing Multiple File Downloads Concurrently

Smart Download Manager is a Java desktop application built with Java Swing and AWT that allows users to download multiple files simultaneously using HTTP URLs.

It provides a centralized graphical interface where users can manage download operations, monitor individual progress, and track download statuses in real time.

The project demonstrates practical software engineering concepts, including **multithreading, concurrent execution, HTTP communication, file handling, event-driven programming, and object-oriented design.**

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

Smart Download Manager is designed to make downloading multiple files easier and more efficient.

Instead of downloading files one after another, the application uses multithreading to execute multiple download operations concurrently.

Each download runs as an independent task, allowing users to monitor its progress without interrupting other ongoing downloads.

The application provides a graphical interface that displays download information, progress indicators, and task statuses.

Developed as part of the **Software Construction & Development** course, this project focuses on applying core programming and software engineering concepts to a practical desktop application.

### What This Project Demonstrates

- Object-Oriented Programming (OOP)
- Multithreading and concurrency
- Java Swing and AWT development
- HTTP communication
- File input and output operations
- GUI event handling
- Modular software architecture
- Unit testing

---

## 🎯 Problem Statement

Downloading multiple files individually can be time-consuming, especially when users need to wait for one download to finish before starting another.

Furthermore, managing multiple downloads without a centralized interface makes it difficult to track their progress and completion status.

**Smart Download Manager addresses these challenges by providing:**

- Simultaneous downloading of multiple files.
- Independent execution of download tasks.
- Individual progress monitoring for each download.
- A centralized graphical interface for managing downloads.
- Automatic saving of downloaded files to a local directory.

---

## ✨ Key Features

### 1. Concurrent File Downloads

- Download multiple files simultaneously.
- Execute each download as an independent task.
- Use multithreading to improve download management efficiency.
- Allow new downloads without waiting for existing ones to finish.

### 2. Real-Time Progress Tracking

- Monitor the progress of individual downloads.
- Display download information in a graphical table.
- Show visual progress bars for each task.
- Track the current status of download operations.

### 3. Interactive Desktop Interface

- Built using Java Swing and AWT.
- Provides a user-friendly graphical interface.
- Organizes download information in a structured table.
- Displays individual progress indicators for easier monitoring.

### 4. Automatic File Management

- Save downloaded files to local storage.
- Organize downloaded content in a designated directory.
- Handle file creation and writing through Java I/O operations.

### 5. Download Status Monitoring

- Track individual download operations.
- Display download progress and completion information.
- Maintain separate status information for each task.

### 6. HTTP Communication Testing

- Includes a dedicated API testing utility.
- Helps validate HTTP communication with remote file sources.
- Supports testing the application's downloading functionality.

### 7. Unit Testing

- Includes tests for core downloading functionality.
- Helps validate download operations.
- Improves reliability through automated testing.

---

## 🎯 Project Objectives

The main objectives of this project are:

- Develop a functional desktop application using Java.
- Apply object-oriented programming principles.
- Implement multithreading for concurrent file downloads.
- Understand HTTP communication and file transfer operations.
- Display download progress through a graphical interface.
- Build reusable and maintainable software components.
- Practice testing and validating application functionality.

---

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Java | Core programming language |
| Java Swing | Desktop graphical interface |
| Java AWT | GUI components and rendering |
| HTTP Connections | Communication with remote file sources |
| Multithreading | Concurrent execution of download tasks |
| Java I/O | Reading and saving downloaded files |
| Testing Framework | Testing core application functionality |

### Core Concepts Applied

- Object-Oriented Programming
- Multithreading and concurrency
- HTTP communication
- File handling and I/O operations
- Event-driven programming
- GUI development
- Unit testing
- Modular software design

---

## 🏗️ Project Architecture

The application follows a modular architecture where each component is responsible for a specific part of the downloading process.

The graphical interface handles user interactions and communicates with the `DownloadManager`.

The `DownloadManager` coordinates individual download tasks, while each task manages its own HTTP connection, file transfer, and progress updates.

### High-Level Architecture

```text
                 ┌──────────────────────┐
                 │        User          │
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
                 ┌──────────┼──────────┐
                 │          │          │
                 ▼          ▼          ▼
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

                 │          │          │
                 └──────────┼──────────┘
                            │
                            ▼
                 ┌──────────────────────┐
                 │ Progress Monitoring  │
                 │   & Status Updates   │
                 └──────────┬───────────┘
                            │
                            ▼
                 ┌──────────────────────┐
                 │    MainGui Table     │
                 │  Progress Indicators │
                 └──────────────────────┘
```

### Architecture Explanation

1. **MainGui:** Provides the graphical interface and handles user interactions.
2. **DownloadManager:** Coordinates and manages multiple download operations.
3. **Download Tasks:** Execute individual file downloads independently.
4. **HTTP Connections:** Establish communication with remote file sources.
5. **File Handling:** Saves downloaded content to local storage.
6. **Progress Monitoring:** Tracks download progress and updates the graphical interface.

---

## 📂 Project Structure

The project is organized into separate components to maintain code readability and modularity.

```text
Smart-Download-Manager/
│
├── src/
│   ├── MainGui.java
│   ├── DownloadManager.java
│   ├── DownloadTask.java
│   └── ...
│
├── test/
│   └── ...
│
├── downloads/
│   └── ...
│
├── README.md
└── ...
```

*Note: The structure above is illustrative. Adjust filenames and directories according to the actual project structure.*

---

## 🔄 Application Workflow

The application follows these general steps:

1. The user launches the desktop application.
2. The graphical interface is displayed.
3. The user provides an HTTP download URL.
4. The application creates a new download task.
5. The `DownloadManager` manages the task.
6. The download executes independently.
7. The application reads data from the HTTP connection.
8. Downloaded data is written to a local file.
9. Progress information is updated during the operation.
10. The graphical interface displays the latest progress and download status.

---

## ⚙️ Core Components

| Component | Responsibility |
|---|---|
| MainGui | Handles the graphical interface and user interactions |
| DownloadManager | Coordinates multiple download tasks |
| DownloadTask | Performs individual file downloads |
| HTTP Connection | Communicates with remote file sources |
| File Handler | Saves downloaded files locally |
| Progress Monitor | Tracks and reports download progress |

---

## 🧵 Concurrency Design

Multithreading is one of the main concepts implemented in this project.

Instead of executing download operations sequentially, the application allows multiple download tasks to run independently.

### How It Works

1. A user submits a download URL.
2. The application creates a separate task for the download.
3. The task executes independently of other downloads.
4. Multiple tasks can run at the same time.
5. Each task updates its own progress information.
6. The graphical interface displays the progress of all active downloads.

### Benefits of Multithreading

- Reduces unnecessary waiting between downloads.
- Allows multiple operations to execute concurrently.
- Keeps the application more responsive.
- Provides independent progress monitoring.

---

## 🚀 Getting Started

Follow these steps to run the project locally.

### Prerequisites

Make sure you have the following installed:

- Java Development Kit (JDK)
- Java-compatible IDE (IntelliJ IDEA, Eclipse, or NetBeans)
- Git (optional)

### Installation

**1. Clone the repository**

```bash
git clone <your-repository-url>
```

**2. Navigate to the project directory**

```bash
cd Smart-Download-Manager
```

**3. Open the project**

Open the project in your preferred Java IDE.

**4. Compile the source files**

Compile the project using your IDE or Java compiler.

**5. Run the application**

Run the main GUI class:

```bash
java MainGui
```

*Note: The exact compilation and execution commands may vary depending on your project structure and dependencies.*

---

## 🖥️ How to Use

1. Launch the Smart Download Manager application.
2. Enter the URL of the file you want to download.
3. Start the download operation.
4. Add additional URLs to download multiple files.
5. Monitor individual download progress through the graphical table.
6. Check the status of each download.
7. Access the downloaded files in the designated local directory.

---

## 🧪 Testing

Testing is included to validate important parts of the application.

### Testing Areas

- HTTP connection functionality.
- File downloading operations.
- Download task execution.
- File handling and saving.
- Core download functionality.

The project also includes a dedicated API testing utility to help verify communication with remote file sources.

---

## 📚 Learning Outcomes

Through this project, the following concepts and practical skills were developed:

- Understanding how multithreading works in Java.
- Managing multiple concurrent tasks.
- Building desktop applications using Swing and AWT.
- Working with HTTP connections and remote resources.
- Performing file input and output operations.
- Handling GUI events and user interactions.
- Organizing software using modular architecture.
- Testing application functionality.

---

## 🔮 Future Improvements

The application can be extended with additional functionality, including:

- Pause and resume download functionality.
- Cancel and retry download operations.
- Download speed monitoring.
- Estimated time remaining.
- Download history and management.
- Support for additional protocols.
- Configurable download locations.
- Improved error handling and connection recovery.
- Download queue management.

---

## 👨‍💻 About

**Smart Download Manager** was developed as part of the **Software Construction & Development** course.

The project focuses on practical Java development and demonstrates how multithreading, HTTP communication, file handling, and GUI programming can be combined to build a useful desktop application.

**Project:** Smart Download Manager  
**Category:** Java Desktop Application  
**Primary Language:** Java  
**GUI Framework:** Java Swing and AWT

---

