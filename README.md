
# Smart Download Manager 📥

<div align="center">

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Java Swing](https://img.shields.io/badge/GUI-Java%20Swing-blue?style=for-the-badge)
![Concurrency](https://img.shields.io/badge/Concept-Multithreading-purple?style=for-the-badge)
![Desktop App](https://img.shields.io/badge/Type-Desktop%20Application-success?style=for-the-badge)

**A Java Desktop Application for Managing Multiple File Downloads Concurrently**

Smart Download Manager provides a graphical way to start and monitor multiple HTTP downloads. Built with Java Swing and AWT, it combines concurrent task execution, download progress tracking, HTTP communication, and local file handling.

</div>

---

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Technology Stack](#technology-stack)
- [Project Structure](#project-structure)
- [How It Works](#how-it-works)
- [Core Components](#core-components)
- [Concurrency Design](#concurrency-design)
- [Getting Started](#getting-started)
- [How to Use](#how-to-use)
- [Testing](#testing)
- [Learning Outcomes](#learning-outcomes)
- [Future Improvements](#future-improvements)
- [About](#about)

---

## Overview

**Smart Download Manager** is a Java-based desktop application that allows users to download multiple files from HTTP URLs without waiting for each download to finish before starting another.

Each download is handled as an independent task. The application coordinates these tasks and displays their progress and status through a graphical interface.

This project was developed as part of the **Software Construction & Development** course, focusing on practical software engineering concepts such as object-oriented programming, multithreading, concurrency, GUI development, HTTP communication, file handling, and testing.

## Features

### 1. Concurrent Downloads

- Download multiple files simultaneously.
- Handle each download as an independent task.
- Execute multiple download operations concurrently.

### 2. Real-Time Progress Tracking

- Monitor individual download progress.
- Display download information in a graphical table.
- Track the current status of each download.
- View progress updates while downloads are running.

### 3. Graphical User Interface

- Built using Java Swing and AWT.
- Provides an interactive desktop interface.
- Displays download information in an organized table.
- Includes progress bars for individual download tasks.

### 4. Automatic File Management

- Automatically saves downloaded files.
- Uses a designated local downloads directory.
- Handles downloaded content through Java I/O operations.

### 5. Download Status Monitoring

- Maintains the status of individual downloads.
- Tracks download progress.
- Displays completion information.

### 6. API Testing Utility

- Includes a dedicated API testing utility.
- Helps test HTTP download functionality.
- Supports verification of HTTP communication.

### 7. Unit Testing

- Includes tests for core downloading functionality.
- Helps verify the correctness of download operations.
- Supports more reliable application development.

---

## Technology Stack

| Technology | Purpose |
|---|---|
| Java | Core programming language |
| Java Swing | Desktop graphical user interface |
| Java AWT | GUI components and rendering support |
| HTTP Connections | Communication with remote download sources |
| Multithreading / Concurrency | Handling multiple downloads simultaneously |
| Java I/O | Reading and saving downloaded files |
| Testing Framework | Testing core application functionality |

### Core Concepts Applied

- Object-Oriented Programming (OOP)
- Multithreading and Concurrency
- HTTP Communication
- File Handling and I/O Operations
- GUI Development
- Event Handling
- Unit Testing
- Software Component Design

## Project Structure

The application is organized into separate components, with each class responsible for a specific part of the download management process.

```text
Smart-Download-Manager/
│
├── MainGui.java
│
├── DownloadManager.java
│
├── HttpDownloadTask.java
│
├── DownloadStatus.java
│
├── ProgressBarRender.java
│
├── ApiTester.java
│
└── DownloaderTest.java
```

### Component Responsibilities

| File | Responsibility |
|---|---|
| `MainGui.java` | Provides the main graphical interface and application entry point. |
| `DownloadManager.java` | Manages and coordinates multiple download operations. |
| `HttpDownloadTask.java` | Handles individual HTTP download tasks. |
| `DownloadStatus.java` | Maintains download status and progress information. |
| `ProgressBarRender.java` | Renders progress bars inside the GUI table. |
| `ApiTester.java` | Provides utilities for testing HTTP download functionality. |
| `DownloaderTest.java` | Contains tests for the core downloading functionality. |

## How It Works

The application follows a modular workflow in which the graphical interface communicates with the download management components to process and monitor download requests.

### Application Workflow

```text
          User Interface
                |
                v
         Enter HTTP URL
                |
                v
         Download Manager
                |
                v
        Create Download Task
                |
                v
          HTTP Connection
                |
                v
         Read File Data
                |
                v
        Save File Locally
                |
                v
       Update Download Status
                |
                v
        Update Progress Table
                |
                v
        Download Completed
```

### Step-by-Step Process

**1. User Interaction**

The user enters the URL of the file they want to download through the graphical interface.

**2. Download Request Management**

The `DownloadManager` receives and coordinates the download request.

**3. Task Creation**

An individual `HttpDownloadTask` handles the requested file download.

**4. HTTP Communication**

The task establishes an HTTP connection with the remote file source and retrieves the file data.

**5. Concurrent Execution**

Multiple download tasks can execute concurrently, allowing users to download several files without waiting for previous downloads to finish.

**6. Progress Monitoring**

The application updates download progress and status information, which is displayed through the graphical interface.

**7. File Management**

After a successful download, the file is saved in the designated local downloads directory.

## Core Components

### DownloadManager

The central component responsible for coordinating download operations.

Responsibilities:

- Managing download requests.
- Coordinating individual download tasks.
- Supporting multiple concurrent downloads.
- Managing communication between download operations and the application.

### HttpDownloadTask

Handles the downloading process for an individual file.

Responsibilities:

- Establishing HTTP connections.
- Retrieving file data.
- Processing download operations.
- Updating download progress.
- Saving downloaded content.

### DownloadStatus

Maintains information about individual download tasks.

It helps the application track:

- Download progress.
- Current download status.
- Completion information.

### ProgressBarRender

Responsible for displaying progress information inside the graphical table.

It provides a visual representation of individual download progress, making it easier for users to monitor multiple downloads.

### MainGui

The main graphical interface of the application.

It provides the interface through which users interact with the download manager and monitor ongoing download operations.

## Concurrency Design

One of the main technical concepts implemented in this project is **concurrent download execution**.

Traditional sequential downloading processes one file at a time. This application supports multiple independent download tasks running concurrently.

```text
                 Download Manager
                  /      |      \
                 /       |       \
                v        v        v
           Download  Download  Download
             Task 1     Task 2     Task 3
                |        |          |
                v        v          v
             File A    File B     File C
```

Each task handles its own download operation, while the application monitors the progress of all active tasks through the graphical interface.

This demonstrates practical use of Java concurrency and independent task management.

## Getting Started

Follow these steps to run the application locally.

### Requirements

- Java Development Kit (JDK).
- A Java IDE or terminal.
- Internet connection for accessing remote download URLs.

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/smart-download-manager.git
```

### 2. Navigate to the Project Directory

```bash
cd smart-download-manager
```

### 3. Compile the Java Files

If all Java files are in the same directory and no external dependencies are required:

```bash
javac *.java
```

### 4. Run the Application

```bash
java MainGui
```

**Note:** These commands assume that the source files are in the same directory and use the default package. If the project uses packages or external dependencies, adjust the commands accordingly.

## How to Use

After launching the application:

1. Open the Smart Download Manager desktop interface.
2. Enter a valid HTTP URL of the file you want to download.
3. Start the download operation.
4. Add additional download requests to download multiple files concurrently.
5. Monitor individual download progress through the progress table.
6. Check the download status through the interface.
7. Access completed files from the designated local downloads directory.

**Note:** Actual download availability depends on the accessibility and compatibility of the provided URL.

## Testing

The project includes dedicated testing components to help verify its downloading functionality.

### ApiTester.java

Provides utilities for testing HTTP download behavior and related functionality.

### DownloaderTest.java

Contains tests for verifying the core downloader functionality.

Testing helps ensure that the main downloading components behave as expected and that changes do not unintentionally break existing functionality.

---

## Learning Outcomes

Through this project, I gained practical experience with:

- Designing a Java desktop application.
- Applying object-oriented programming principles.
- Building graphical interfaces using Java Swing and AWT.
- Understanding multithreading and concurrent execution.
- Managing multiple independent download tasks.
- Working with HTTP connections.
- Handling file input and output operations.
- Monitoring task progress and status.
- Separating application responsibilities into modular components.
- Writing tests for core application functionality.

## Future Improvements

The application can be extended with additional features to improve its functionality and reliability.

- **Pause and Resume Downloads:** Allow users to pause active downloads and continue them later.
- **Download Cancellation:** Provide an option to cancel individual download tasks.
- **Download History:** Maintain a record of previously completed and failed downloads.
- **Retry Mechanism:** Automatically retry downloads when temporary network errors occur.
- **Download Speed Monitoring:** Display the current download speed for each task.
- **Estimated Time Remaining:** Calculate the approximate time required to complete a download.
- **Download Queue:** Allow users to organize and prioritize pending download tasks.
- **File Validation:** Verify downloaded files using file size or checksum validation.
- **Improved Error Handling:** Display meaningful messages for invalid URLs, connection failures, and interrupted downloads.

## About

Smart Download Manager was developed as part of the **Software Construction & Development** course.

The project focuses on applying software engineering concepts to a practical desktop application rather than building a simple single-threaded downloader.

It provided hands-on experience with Java, object-oriented design, concurrency, HTTP communication, GUI development, and software testing.

---

<div align="center">

**Built with Java ☕**

*Applying Software Engineering Concepts to Real-World Applications.*

</div>
