# 📥 Smart Download Manager

<div align="center">

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Java Swing](https://img.shields.io/badge/GUI-Java%20Swing-007396?style=for-the-badge)
![Multithreading](https://img.shields.io/badge/Concept-Multithreading-7952B3?style=for-the-badge)
![Desktop App](https://img.shields.io/badge/Type-Desktop%20Application-198754?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Developed-success?style=for-the-badge)

### A Java-Based Desktop Application for Managing Multiple File Downloads Concurrently

Smart Download Manager is a Java desktop application built with Java Swing and AWT that allows users to download multiple files simultaneously using HTTP URLs.

It provides a centralized graphical interface where users can manage download operations, monitor individual progress, and track download statuses in real time.

**Built to demonstrate multithreading, concurrent execution, HTTP communication, file handling, and object-oriented software design.**

</div>

---

## 📑 Table of Contents

- [Overview](#-overview)
- [Problem Statement](#-problem-statement)
- [Project Objectives](#-project-objectives)
- [Key Features](#-key-features)
- [Technology Stack](#-technology-stack)
- [System Architecture](#-system-architecture)
- [Project Structure](#-project-structure)
- [Application Workflow](#-application-workflow)
- [Core Components](#-core-components)
- [Concurrency Design](#-concurrency-design)
- [Installation and Setup](#-installation-and-setup)
- [How to Use](#-how-to-use)
- [Testing](#-testing)
- [Learning Outcomes](#-learning-outcomes)
- [Future Improvements](#-future-improvements)
- [About the Project](#-about-the-project)

---

## 📌 Overview

Smart Download Manager is a desktop application designed to make downloading multiple files easier and more efficient.

Instead of downloading files one after another, the application uses **multithreading** to execute multiple download operations concurrently.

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

## ✨ Key Features

### 1. Concurrent File Downloads

The application allows users to download multiple files at the same time.

**Capabilities:**

- Download multiple files simultaneously.
- Execute each download as an independent task.
- Use multithreading for concurrent download operations.
- Allow new downloads without waiting for existing ones to finish.

### 2. Real-Time Progress Tracking

Users can monitor the progress of individual downloads through the graphical interface.

**Capabilities:**

- Monitor individual download progress.
- Display download information in a graphical table.
- Show visual progress bars for each task.
- Track the current status of download operations.

### 3. Interactive Desktop Interface

The application provides a graphical interface developed using Java Swing and AWT.

**Capabilities:**

- User-friendly desktop interface.
- Structured download information table.
- Individual progress indicators.
- Centralized monitoring of download operations.

### 4. Automatic File Management

Downloaded files are saved to local storage.

**Capabilities:**

- Save downloaded files locally.
- Organize downloaded content in a designated directory.
- Handle file creation and writing through Java I/O operations.

### 5. Download Status Monitoring

Each download operation maintains separate progress and status information.

**Capabilities:**

- Track individual download operations.
- Display download progress and completion information.
- Maintain separate status information for each task.

### 6. HTTP Communication Testing

The project includes a dedicated API testing utility.

**Capabilities:**

- Validate HTTP communication with remote file sources.
- Test the application's downloading functionality.
- Help verify communication with remote resources.

### 7. Unit Testing

The application includes tests for core downloading functionality.

**Capabilities:**

- Validate important download operations.
- Test core application functionality.
- Improve reliability through automated testing.

---

## 🛠️ Technology Stack

The project combines Java desktop development, networking, file handling, and concurrent programming.

| Technology | Category | Purpose |
|---|---|---|
| Java | Programming Language | Core application development |
| Java Swing | GUI Framework | Building the desktop interface |
| Java AWT | GUI Toolkit | GUI components and rendering |
| HTTP Connections | Networking | Communication with remote file sources |
| Multithreading | Concurrency | Executing multiple download tasks |
| Java I/O | File Handling | Reading and saving downloaded files |
| Testing Framework | Testing | Validating core application functionality |

### Core Technical Concepts

- Object-Oriented Programming
- Multithreading and concurrency
- HTTP communication
- File handling and I/O operations
- Event-driven programming
- GUI development
- Unit testing
- Modular software design

---

## 🏗️ System Architecture

The application follows a modular architecture where each component is responsible for a specific part of the downloading process.

The graphical interface handles user interactions and communicates with the `DownloadManager`.

The `DownloadManager` coordinates individual download tasks, while each task manages its own HTTP connection, file transfer, and progress updates.

### High-Level Architecture

```text
                  +----------------------+
                  |        User          |
                  +----------+-----------+
                             |
                             v
                  +----------------------+
                  |       MainGui        |
                  |    Java Swing/AWT    |
                  +----------+-----------+
                             |
                             v
                  +----------------------+
                  |   DownloadManager    |
                  +----------+-----------+
                             |
               +-------------+-------------+
               |             |             |
               v             v             v
          +---------+   +---------+   +---------+
          | Task 1  |   | Task 2  |   | Task 3  |
          +----+----+   +----+----+   +----+----+
               |             |             |
               v             v             v
          +---------+   +---------+   +---------+
          |  HTTP   |   |  HTTP   |   |  HTTP   |
          | Source  |   | Source  |   | Source  |
          +----+----+   +----+----+   +----+----+
               |             |             |
               v             v             v
          +---------+   +---------+   +---------+
          | File A  |   | File B  |   | File C  |
          +---------+   +---------+   +---------+
               |             |             |
               +-------------+-------------+
                             |
                             v
                  +----------------------+
                  | Progress Monitoring  |
                  |   & Status Updates   |
                  +----------+-----------+
                             |
                             v
                  +----------------------+
                  |    MainGui Table     |
                  | Progress Indicators  |
                  +----------------------+
```

### Architecture Explanation

| Component | Responsibility |
|---|---|
| MainGui | Provides the graphical interface and handles user interactions. |
| DownloadManager | Coordinates and manages multiple download operations. |
| DownloadTask | Executes an individual file download independently. |
| HTTP Connection | Establishes communication with remote file sources. |
| File Handling | Saves downloaded content to local storage. |
| Progress Monitoring | Tracks download progress and updates the graphical interface. |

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

*Note: This structure is illustrative. Actual filenames and directories may differ.*

---

## 🔄 Application Workflow

The application follows a straightforward download management process.

### Step-by-Step Workflow

1. **Launch Application:** The user starts the desktop application.
2. **Display Interface:** The graphical interface is displayed.
3. **Provide URL:** The user enters an HTTP download URL.
4. **Create Task:** The application creates a new download task.
5. **Manage Download:** The `DownloadManager` coordinates the task.
6. **Execute Download:** The download runs independently.
7. **Establish Connection:** The application reads data from the HTTP connection.
8. **Save File:** Downloaded data is written to a local file.
9. **Update Progress:** Progress information is updated during the operation.
10. **Display Status:** The graphical interface displays the latest progress and download status.

### Workflow Summary

```text
       User Enters HTTP URL
                |
                v
        Create Download Task
                |
                v
         DownloadManager
                |
                v
        Execute Download
                |
                v
        Establish HTTP Connection
                |
                v
          Read File Data
                |
                v
        Save File Locally
                |
                v
        Update Progress
                |
                v
       Display Status in GUI
```

---

## ⚙️ Core Components

The application is divided into multiple components, each handling a specific responsibility.

### 1. MainGui

Responsible for the graphical user interface.

- Displays the main application window.
- Handles user interactions.
- Displays download information.
- Shows progress indicators and download statuses.

### 2. DownloadManager

Responsible for coordinating download operations.

- Manages multiple download tasks.
- Coordinates independent download operations.
- Connects the GUI with download execution.

### 3. DownloadTask

Responsible for executing an individual file download.

- Establishes the HTTP connection.
- Reads data from the remote source.
- Writes downloaded content to local storage.
- Updates progress information.

### 4. HTTP Connection

Handles communication between the application and remote file sources.

- Connects to HTTP URLs.
- Reads remote file content.
- Provides data for the download process.

### 5. File Handling

Manages downloaded files using Java I/O operations.

- Creates local files.
- Writes downloaded content.
- Saves files in the designated directory.

### 6. Progress Monitoring

Tracks the progress of individual download tasks.

- Maintains download progress information.
- Updates task statuses.
- Provides progress information to the graphical interface.

---

## 🧵 Concurrency Design

Multithreading is one of the most important concepts implemented in this project.

Instead of executing download operations sequentially, the application allows multiple download tasks to run independently.

### How It Works

1. A user submits a download URL.
2. The application creates a separate task for the download.
3. The task executes independently of other downloads.
4. Multiple tasks can run at the same time.
5. Each task updates its own progress information.
6. The graphical interface displays the progress of all active downloads.

### Sequential vs. Concurrent Downloads

| Sequential Downloads | Concurrent Downloads |
|---|---|
| Downloads execute one after another. | Multiple downloads execute simultaneously. |
| The next download waits for the previous one. | Downloads progress independently. |
| Less efficient for managing multiple downloads. | Allows better utilization of available resources. |
| Progress is managed one task at a time. | Each task has separate progress information. |

### Benefits of Multithreading

- Reduces unnecessary waiting between downloads.
- Allows multiple operations to execute concurrently.
- Helps keep the application responsive.
- Provides independent progress monitoring.
- Demonstrates practical concurrent programming in Java.

---

## 🚀 Installation and Setup

Follow these steps to run the project locally.

### Prerequisites

Make sure you have the following installed:

- Java Development Kit (JDK)
- Java-compatible IDE (IntelliJ IDEA, Eclipse, or NetBeans)
- Git (optional)

### 1. Clone the Repository

```bash
git clone <your-repository-url>
```

### 2. Navigate to the Project Directory

```bash
cd Smart-Download-Manager
```

### 3. Open the Project

Open the project in your preferred Java IDE.

### 4. Compile the Source Files

Compile the project using your IDE or Java compiler.

### 5. Run the Application

Run the main GUI class:

```bash
java MainGui
```

*Note: The exact compilation and execution commands may vary depending on your project structure and dependencies.*

---

## 🖥️ How to Use

Follow these steps to use Smart Download Manager:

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
- Applying object-oriented programming principles to a practical project.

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
- Improved download scheduling and resource management.

---

## 👨‍💻 About the Project

**Smart Download Manager** was developed as part of the **Software Construction & Development** course.

The project focuses on practical Java development and demonstrates how multithreading, HTTP communication, file handling, and GUI programming can be combined to build a useful desktop application.

### Project Information

| Detail | Description |
|---|---|
| Project Name | Smart Download Manager |
| Category | Java Desktop Application |
| Primary Language | Java |
| GUI Framework | Java Swing and AWT |
| Main Concept | Multithreading |
| Networking | HTTP Communication |
| File Handling | Java I/O |
| Development Focus | Concurrent File Downloads |

---

<div align="center">

**Built with Java, Swing, AWT, and Multithreading.**

</div>
