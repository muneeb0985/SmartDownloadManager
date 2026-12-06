
# Smart Download Manager 📥

<div align="center">

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Swing](https://img.shields.io/badge/GUI-Java%20Swing-blue?style=for-the-badge)
![Concurrency](https://img.shields.io/badge/Concept-Multithreading-purple?style=for-the-badge)
![Project](https://img.shields.io/badge/Type-Desktop%20Application-success?style=for-the-badge)

**A Multithreaded Desktop Download Manager Built with Java**

A Java-based desktop application designed to manage multiple file downloads simultaneously through an interactive graphical interface. It provides concurrent HTTP downloading, real-time progress monitoring, download status tracking, and automatic file management for a smooth downloading experience.

</div>

---

## Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [How It Works](#how-it-works)
- [Core Components](#core-components)
- [Concurrency and Download Management](#concurrency-and-download-management)
- [Installation and Setup](#installation-and-setup)
- [Usage](#usage)
- [Testing](#testing)
- [Learning Outcomes](#learning-outcomes)
- [Future Improvements](#future-improvements)
- [About the Project](#about-the-project)

---

## Overview

**Smart Download Manager** is a Java desktop application that allows users to download multiple files from HTTP URLs simultaneously.

Instead of downloading files one at a time, the application manages multiple download tasks concurrently. Each task handles its own HTTP connection and provides progress information that can be monitored through the graphical interface.

The application uses **Java Swing and AWT** to provide an interactive desktop experience, while its downloading components handle HTTP requests, file saving, and download progress management.

This project was developed as part of the **Software Construction & Development** course, focusing on practical software engineering concepts such as object-oriented programming, multithreading, concurrency, GUI development, and unit testing.

## Key Features

### 1. Concurrent Downloads

- Download multiple files simultaneously.
- Handle individual HTTP download operations.
- Manage multiple download tasks independently.
- Improve download efficiency through concurrent execution.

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
- Organizes downloaded content in a consistent location.

### 5. Download Status Monitoring

- Maintains the current status of individual downloads.
- Tracks download progress.
- Provides visibility into the state of download operations.

### 6. API Testing Utility

- Includes a dedicated API testing utility.
- Helps test and validate download API endpoints.
- Supports verification of HTTP download functionality.

### 7. Unit Testing

- Includes unit tests for core downloading functionality.
- Helps verify the correctness of download operations.
- Supports more reliable application development.

---

## Tech Stack

| Technology | Purpose |
|---|---|
| Java | Core programming language |
| Java Swing | Desktop graphical user interface |
| Java AWT | GUI components and rendering support |
| HTTP Connections | Communication with remote download sources |
| Multithreading / Concurrency | Handling multiple downloads simultaneously |
| JUnit / Testing Framework | Unit testing of core functionality, if configured |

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
| `MainGui.java` | Application entry point and graphical interface layout. |
| `DownloadManager.java` | Manages and coordinates multiple download operations. |
| `HttpDownloadTask.java` | Handles individual HTTP download tasks. |
| `DownloadStatus.java` | Maintains download status and progress information. |
| `ProgressBarRender.java` | Renders download progress bars inside the GUI table. |
| `ApiTester.java` | Provides utilities for testing and validating download API endpoints. |
| `DownloaderTest.java` | Contains unit tests for the core downloading functionality. |

## How It Works

The application follows a modular workflow in which the graphical interface communicates with the download management components to process and monitor download requests.

### Application Workflow

```text
       User Interface
             |
             v
      Enter Download URL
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
       Download File Data
             |
             v
      Update Download Status
             |
             v
      Update Progress Table
             |
             v
       Save File Locally
             |
             v
       Download Completed
```

### Step-by-Step Process

**1. User Interaction**

The user interacts with the graphical interface to initiate a download.

**2. Download Request Management**

The `DownloadManager` receives and coordinates the download request.

**3. Task Creation**

An individual `HttpDownloadTask` handles the requested file download.

**4. HTTP Communication**

The task establishes an HTTP connection with the remote file source and retrieves the file data.

**5. Concurrent Execution**

Multiple download tasks can execute concurrently, allowing users to download several files without waiting for each previous download to finish.

**6. Progress Monitoring**

The application updates download progress and status information, which is displayed through the graphical interface.

**7. File Management**

After a successful download, the file is saved in the designated local downloads directory.

## Core Components

### DownloadManager

The central component responsible for coordinating download operations.

Its main responsibilities include:

- Managing download requests.
- Coordinating individual download tasks.
- Supporting multiple concurrent downloads.
- Maintaining communication between download operations and the application.

### HttpDownloadTask

Handles the downloading process for an individual file.

Its responsibilities include:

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

## Concurrency and Download Management

One of the main technical concepts implemented in this project is **concurrent download execution**.

Traditional sequential downloading processes one file at a time. This application supports multiple independent download tasks running concurrently.

For example:

```text
Download Manager
       |
       +------ Download Task 1
       |              |
       |              v
       |          File A
       |
       +------ Download Task 2
       |              |
       |              v
       |          File B
       |
       +------ Download Task 3
                      |
                      v
                   File C
```

Each task handles its own download operation, while the application monitors the progress of all active tasks through the graphical interface.

This demonstrates practical use of Java concurrency and independent task management.

## Installation and Setup

Follow these steps to run the application locally.

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/smart-download-manager.git
```

### 2. Navigate to the Project Directory

```bash
cd smart-download-manager
```

### 3. Compile the Java Files

```bash
javac *.java
```

### 4. Run the Application

```bash
java MainGui
```

**Note:** These commands assume the source files are in the same directory and that the project does not require additional external dependencies or build configuration. If your project uses packages or a build tool, adjust the commands accordingly.

## Usage

After launching the application:

1. Open the Smart Download Manager desktop interface.
2. Provide the HTTP URL of the file you want to download.
3. Start the download operation.
4. Add additional download requests to download multiple files concurrently.
5. Monitor individual download progress through the progress table.
6. Check the download status through the interface.
7. Access completed files from the designated local downloads directory.

**Note:** The application is designed for HTTP-based downloads. Actual download availability depends on the accessibility and compatibility of the provided URL.

## Testing

The project includes dedicated testing components to help verify its downloading functionality.

### ApiTester.java

Used to test and validate download API endpoints and HTTP download functionality.

### DownloaderTest.java

Contains unit tests for verifying the core downloader functionality.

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

## About the Project

Smart Download Manager was developed as part of the **Software Construction & Development** course.

The project focuses on applying software engineering concepts to a practical desktop application rather than building a simple single-threaded downloader.

It provided hands-on experience with Java, object-oriented design, concurrency, HTTP communication, GUI development, and software testing.

---

<div align="center">

**Built with Java ☕**

*Applying Software Engineering Concepts to Real-World Applications.*

</div>
