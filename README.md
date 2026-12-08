# 📥 Smart Download Manager

::: {align="center"}
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Java
Swing](https://img.shields.io/badge/GUI-Java%20Swing-007396?style=for-the-badge)
![Concurrency](https://img.shields.io/badge/Concept-Multithreading-7952B3?style=for-the-badge)
![Desktop
App](https://img.shields.io/badge/Type-Desktop%20Application-198754?style=for-the-badge)

**A Java Desktop Application for Managing Multiple File Downloads
Concurrently**

Smart Download Manager is a desktop application built with Java Swing
and AWT. It allows users to start multiple HTTP file downloads and
monitor each task through a graphical interface, combining concurrent
execution, progress tracking, HTTP communication, and local file
handling.
:::

------------------------------------------------------------------------

## Table of Contents

-   [Overview](#overview)
-   [Problem Statement](#problem-statement)
-   [Key Features](#key-features)
-   [Project Objectives](#project-objectives)
-   [Technology Stack](#technology-stack)
-   [Project Structure](#project-structure)
-   [Application Workflow](#application-workflow)
-   [Core Components](#core-components)
-   [Concurrency Design](#concurrency-design)
-   [Getting Started](#getting-started)
-   [How to Use](#how-to-use)
-   [Testing](#testing)
-   [Learning Outcomes](#learning-outcomes)
-   [Future Improvements](#future-improvements)
-   [About](#about)

------------------------------------------------------------------------

## Overview

**Smart Download Manager** is a Java-based desktop application that
enables users to download multiple files from HTTP URLs without having
to wait for one download to finish before starting another.

Each download is handled as an independent task. The application
coordinates these tasks and displays their progress and status through a
graphical interface.

Developed as part of the **Software Construction & Development** course,
this project applies practical software engineering concepts, including:

-   Object-oriented programming
-   Multithreading and concurrency
-   Desktop GUI development
-   HTTP communication
-   File input and output
-   Event handling
-   Software testing

The goal is to demonstrate how these concepts can work together in a
practical desktop application.

## Problem Statement

Downloading several files one after another can be time-consuming
because a user may need to wait for each operation to finish before
starting the next one.

Smart Download Manager addresses this by allowing multiple download
tasks to run concurrently. It also provides a graphical view of each
task's progress and status, making it easier to monitor downloads from
one place.

## Key Features

### 1. Concurrent File Downloads

-   Download multiple files at the same time.
-   Handle each download as an independent task.
-   Execute multiple download operations concurrently.

### 2. Progress Tracking

-   Monitor the progress of individual downloads.
-   Display download information in a graphical table.
-   Show the current status of each task.
-   View progress updates while downloads are running.

### 3. Graphical User Interface

-   Built using Java Swing and AWT.
-   Provides an interactive desktop interface.
-   Organizes download information in a table.
-   Displays individual task progress through progress bars.

### 4. Automatic File Management

-   Saves downloaded files locally.
-   Uses a designated downloads directory.
-   Handles downloaded content through Java I/O operations.

### 5. Download Status Monitoring

-   Maintains the status of individual download tasks.
-   Tracks progress during download operations.
-   Displays completion information.

### 6. API Testing Utility

-   Includes a dedicated utility for testing HTTP download
    functionality.
-   Helps verify HTTP communication behavior.

### 7. Unit Testing

-   Includes tests for core downloading functionality.
-   Helps verify the behavior of download operations.
-   Supports more reliable application development.

## Project Objectives

The main objectives of this project are to:

-   Build a desktop application using Java.
-   Apply object-oriented programming principles.
-   Implement concurrent execution for multiple download tasks.
-   Understand HTTP communication and file downloading.
-   Display download progress through a graphical interface.
-   Organize application functionality into separate components.
-   Practice testing core application functionality.

## Technology Stack

  -----------------------------------------------------------------------
  Technology                          Purpose
  ----------------------------------- -----------------------------------
  Java                                Core programming language

  Java Swing                          Builds the desktop graphical user
                                      interface

  Java AWT                            Provides GUI components and
                                      rendering support

  HTTP Connections                    Communicates with remote file
                                      sources

  Multithreading / Concurrency        Allows multiple downloads to
                                      execute simultaneously

  Java I/O                            Reads and saves downloaded file
                                      data

  Testing Framework                   Supports testing of core
                                      application functionality
  -----------------------------------------------------------------------

### Core Concepts Applied

-   Object-Oriented Programming (OOP)
-   Multithreading and concurrency
-   HTTP communication
-   File handling and I/O operations
-   GUI development
-   Event handling
-   Unit testing
-   Modular software design

------------------------------------------------------------------------

## Project Structure

The application is divided into separate Java classes, with each
component responsible for a specific part of the download management
process.

``` text
Smart-Download-Manager/
│
├── MainGui.java
├── DownloadManager.java
├── HttpDownloadTask.java
├── DownloadStatus.java
├── ProgressBarRender.java
├── ApiTester.java
└── DownloaderTest.java
```

### Component Responsibilities

  -----------------------------------------------------------------------
  File                                Responsibility
  ----------------------------------- -----------------------------------
  `MainGui.java`                      Provides the main graphical
                                      interface and application entry
                                      point.

  `DownloadManager.java`              Coordinates and manages multiple
                                      download operations.

  `HttpDownloadTask.java`             Handles an individual HTTP download
                                      task.

  `DownloadStatus.java`               Maintains download progress and
                                      status information.

  `ProgressBarRender.java`            Displays progress bars inside the
                                      GUI table.

  `ApiTester.java`                    Provides utilities for testing HTTP
                                      download functionality.

  `DownloaderTest.java`               Contains tests for core downloading
                                      functionality.
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## Application Workflow

The application follows a modular workflow. The user interacts with the
graphical interface, which sends download requests to the download
management component. Individual tasks retrieve and save the requested
files while their progress is monitored.

### Workflow Diagram

``` text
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

**1. User interaction**

The user enters the HTTP URL of the file they want to download through
the graphical interface.

**2. Download request management**

`DownloadManager` receives and coordinates the download request.

**3. Task creation**

An individual `HttpDownloadTask` is created to handle the requested file
download.

**4. HTTP communication**

The task establishes an HTTP connection with the remote file source and
retrieves the file data.

**5. Concurrent execution**

Multiple download tasks can run concurrently, allowing users to download
several files without waiting for earlier downloads to finish.

**6. Progress monitoring**

The application updates the progress and status of each download. These
updates are displayed through the graphical interface.

**7. File management**

After a successful download, the file is saved in the designated local
downloads directory.

## Core Components

### MainGui

The main graphical interface and application entry point.

**Responsibilities:** - Provides the desktop user interface. - Allows
users to interact with the download manager. - Displays download
information and progress.

### DownloadManager

The central component responsible for coordinating download operations.

**Responsibilities:** - Receives and manages download requests. -
Coordinates individual download tasks. - Supports multiple concurrent
download operations. - Manages communication between download tasks and
the application.

### HttpDownloadTask

Handles the downloading process for an individual file.

**Responsibilities:** - Establishes HTTP connections. - Retrieves file
data. - Processes the download operation. - Updates download progress. -
Saves downloaded content locally.

### DownloadStatus

Maintains information about individual download tasks.

It helps the application track:

-   Download progress
-   Current download status
-   Completion information

### ProgressBarRender

Displays download progress inside the graphical table.

It provides a visual representation of individual task progress, helping
users monitor multiple downloads.

### ApiTester

Provides utilities for testing HTTP download functionality and related
communication behavior.

### DownloaderTest

Contains tests for the core downloading functionality and helps verify
the behavior of the downloader.

------------------------------------------------------------------------

## Concurrency Design

One of the main technical concepts demonstrated in this project is
**concurrent download execution**.

In a sequential downloading process, files are handled one after
another. In this application, multiple independent download tasks can
execute concurrently.

### Concurrent Download Flow

``` text
                  Download Manager
                   /      |      \
                  /       |       \
                 v        v        v
            Download  Download  Download
             Task 1    Task 2    Task 3
                |         |         |
                v         v         v
             File A    File B    File C
```

Each task handles its own download operation, while the application
monitors the progress of active tasks through the graphical interface.

This demonstrates practical use of Java concurrency and independent task
management.

## Getting Started

Follow these steps to run the application locally.

### Prerequisites

Make sure you have:

-   Java Development Kit (JDK) installed.
-   A Java IDE or terminal.
-   An internet connection to access remote download URLs.

### 1. Clone the Repository

Replace the URL with your actual GitHub repository URL.

``` bash
git clone https://github.com/your-username/smart-download-manager.git
```

### 2. Navigate to the Project Directory

``` bash
cd smart-download-manager
```

### 3. Compile the Java Files

If all Java source files are in the same directory, use the default
package, and do not require external dependencies:

``` bash
javac *.java
```

### 4. Run the Application

``` bash
java MainGui
```

> **Note:** These commands assume that the source files are in the same
> directory and use the default package. If your project uses packages
> or external dependencies, adjust the compilation and execution
> commands accordingly.

## How to Use

After launching the application:

1.  Open the Smart Download Manager desktop interface.
2.  Enter a valid HTTP URL for the file you want to download.
3.  Start the download operation.
4.  Add more download requests to download multiple files concurrently.
5.  Monitor each download through the progress table.
6.  Check the status of individual download tasks.
7.  Access completed files from the designated local downloads
    directory.

> Download availability depends on whether the supplied URL is
> accessible and compatible with the application's HTTP download
> implementation.

## Testing

The project includes dedicated testing components to help verify its
downloading functionality.

### ApiTester.java

Provides utilities for testing HTTP download behavior and related
functionality.

### DownloaderTest.java

Contains tests for verifying core downloader functionality.

Testing helps check that the main downloading components behave as
expected and helps identify problems during development.

------------------------------------------------------------------------

## Learning Outcomes

Through this project, I gained practical experience with:

### Java and Object-Oriented Programming

-   Developing a desktop application using Java.
-   Applying object-oriented programming principles.
-   Organizing functionality into separate classes and components.

### Concurrency and Multithreading

-   Understanding concurrent task execution.
-   Managing multiple independent download operations.
-   Monitoring the progress of concurrent tasks.

### Networking and File Handling

-   Working with HTTP connections.
-   Retrieving data from remote sources.
-   Reading and saving files using Java I/O.

### GUI Development

-   Building graphical interfaces using Java Swing and AWT.
-   Handling user interactions and events.
-   Displaying download information and progress bars.

### Software Testing

-   Writing tests for core application functionality.
-   Checking download behavior.
-   Improving confidence in application components.

## Future Improvements

The application can be extended with additional features to improve
usability and reliability:

-   **Pause and Resume:** Allow users to pause active downloads and
    continue them later, where supported by the remote server.
-   **Download Cancellation:** Provide an option to cancel individual
    download tasks.
-   **Download History:** Maintain records of completed and failed
    downloads.
-   **Retry Mechanism:** Retry downloads after temporary network
    failures.
-   **Download Speed Monitoring:** Display the current download speed
    for each task.
-   **Estimated Time Remaining:** Estimate how long each download may
    take.
-   **Download Queue:** Organize and prioritize pending download tasks.
-   **File Validation:** Verify downloaded files using file size or
    checksum validation.
-   **Improved Error Handling:** Display clear messages for invalid
    URLs, connection failures, and interrupted downloads.

## About

Smart Download Manager was developed as part of the **Software
Construction & Development** course.

Rather than building a basic single-threaded downloader, this project
focuses on applying software engineering concepts to a practical desktop
application.

It provides hands-on experience with Java, object-oriented design,
concurrency, HTTP communication, GUI development, file handling, and
software testing.

------------------------------------------------------------------------

::: {align="center"}
**Built with Java ☕**

*Applying Software Engineering Concepts to Real-World Applications.*
:::
