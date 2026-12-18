# 📥 Smart Download Manager
### A Multithreaded Java Desktop Application for Concurrent File Downloads

<div align="center">

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Swing](https://img.shields.io/badge/Java%20Swing-007396?style=for-the-badge)
![AWT](https://img.shields.io/badge/Java%20AWT-5382A1?style=for-the-badge)
![Multithreading](https://img.shields.io/badge/Multithreading-7952B3?style=for-the-badge)
![HTTP](https://img.shields.io/badge/HTTP%20Networking-198754?style=for-the-badge)
![Java I/O](https://img.shields.io/badge/Java%20I%2FO-ED8B00?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Developed-success?style=for-the-badge)

**A Java-based desktop application that enables users to download multiple files concurrently while monitoring individual download progress through a graphical interface.**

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
- [Concurrency Implementation](#-concurrency-implementation)
- [Installation and Setup](#-installation-and-setup)
- [How to Use](#-how-to-use)
- [Testing and Validation](#-testing-and-validation)
- [Technical Concepts](#-technical-concepts)
- [Learning Outcomes](#-learning-outcomes)
- [Future Improvements](#-future-improvements)
- [Project Information](#-project-information)

---

## 📌 Overview

**Smart Download Manager** is a desktop application developed using Java, Swing, and AWT to simplify the process of downloading and managing multiple files.

The application uses **multithreading** to execute multiple download operations concurrently. Instead of waiting for one file to finish downloading before starting another, users can initiate additional downloads and monitor each operation independently.

A centralized graphical interface displays download information, progress indicators, and current download statuses.

The project combines several important software development concepts:

- **Java Swing & AWT:** Building the desktop graphical interface.
- **Multithreading:** Executing multiple download operations concurrently.
- **HTTP Networking:** Connecting to remote file sources.
- **Java I/O:** Reading and saving downloaded files.
- **Object-Oriented Programming:** Organizing functionality into reusable components.
- **Unit Testing:** Validating important application functionality.

Developed as part of the **Software Construction & Development** course, this project demonstrates the practical application of Java programming, networking, concurrency, and desktop application development.

---

## 🎯 Problem Statement

Downloading multiple files individually can become inconvenient and time-consuming, especially when users need to manage several download operations.

Without a centralized interface, monitoring individual download progress and identifying download statuses can also become difficult.

Smart Download Manager addresses these challenges by providing a desktop application that supports:

- Concurrent downloading of multiple files.
- Independent execution of download tasks.
- Individual download progress monitoring.
- Visual download status indicators.
- Automatic saving of downloaded files.
- Centralized management through a graphical interface.

**Project Goal:** To simplify multiple file downloads through concurrent execution and organized progress monitoring.

---

## 🎯 Project Objectives

The main objectives of this project are:

1. Develop a desktop application using Java.
2. Implement multithreading for concurrent file downloads.
3. Apply object-oriented programming principles.
4. Establish HTTP connections with remote file sources.
5. Implement file downloading and local storage operations.
6. Display individual download progress through a graphical interface.
7. Organize application functionality into separate components.
8. Test and validate important downloading operations.
9. Understand practical applications of concurrent programming.

---

## ✨ Key Features

### 1. Concurrent File Downloading

The application supports multiple independent download operations using multithreading.

- Download multiple files simultaneously.
- Execute each download as an independent task.
- Start additional downloads while other downloads are running.
- Manage multiple operations through one application.

### 2. Real-Time Progress Monitoring

Users can monitor the progress of individual downloads through the graphical interface.

- Display download information in a structured table.
- Show individual progress indicators.
- Track active download operations.
- Display current download statuses.
- Monitor multiple downloads independently.

### 3. Graphical User Interface

The application provides an interactive desktop interface developed using Java Swing and AWT.

- Centralized download management.
- Structured download information table.
- Individual progress indicators.
- GUI-based interaction with download operations.

### 4. Automatic File Handling

Downloaded content is saved to local storage using Java I/O operations.

- Create local files.
- Write downloaded data to storage.
- Save downloaded content in a designated directory.
- Handle file output operations.

### 5. Independent Download Status

Each download maintains its own progress and status information.

- Monitor individual download operations.
- Track progress separately.
- Display download statuses.
- Identify completed download operations.

### 6. HTTP Communication Testing

A dedicated API testing utility is included to help validate communication with remote file sources.

- Test HTTP communication.
- Validate connections to remote resources.
- Help verify downloading functionality.

### 7. Unit Testing

The project includes tests for important parts of the downloading functionality.

- Validate core download operations.
- Test important application functionality.
- Support application reliability through automated testing.

---

## 🛠️ Technology Stack

| Technology | Category | Purpose |
|---|---|---|
| Java | Programming Language | Core application development |
| Java Swing | GUI Framework | Desktop interface development |
| Java AWT | GUI Toolkit | GUI components and rendering |
| HTTP Connections | Networking | Communication with remote file sources |
| Multithreading | Concurrency | Concurrent download execution |
| Java I/O | File Handling | Reading and saving downloaded files |
| Unit Testing | Testing | Validating application functionality |

### Core Technical Concepts

- Object-Oriented Programming (OOP)
- Multithreading and concurrency
- HTTP communication
- File input and output
- Event-driven programming
- GUI development
- Modular software design
- Unit testing

---

## 🏗️ System Architecture

Smart Download Manager follows a modular architecture that separates user interaction, download coordination, individual download execution, and progress monitoring.

This separation helps organize the application into components with clearly defined responsibilities.

### High-Level Architecture

```text
                 +----------------------+
                 |         User         |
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
        +-----------+ +-----------+ +-----------+
        | Download  | | Download  | | Download  |
        |  Task 1   | |  Task 2   | |  Task 3   |
        +-----+-----+ +-----+-----+ +-----+-----+
              |             |             |
              v             v             v
        +-----------+ +-----------+ +-----------+
        |    HTTP   | |    HTTP   | |    HTTP   |
        | Connection| | Connection| | Connection|
        +-----+-----+ +-----+-----+ +-----+-----+
              |             |             |
              v             v             v
        +-----------+ +-----------+ +-----------+
        | Local     | | Local     | | Local     |
        | File A    | | File B    | | File C    |
        +-----------+ +-----------+ +-----------+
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
                 |       MainGui        |
                 | Download Table &     |
                 | Progress Indicators  |
                 +----------------------+
```

### Architecture Components

| Component | Responsibility |
|---|---|
| MainGui | Provides the graphical interface and handles user interactions. |
| DownloadManager | Coordinates and manages multiple download operations. |
| DownloadTask | Executes an individual file download. |
| HTTP Connection | Communicates with remote file sources. |
| File Handling | Saves downloaded content to local storage. |
| Progress Monitoring | Tracks download progress and provides status updates. |

### How the Architecture Works

1. The user interacts with the application through the main GUI.
2. The GUI sends the download request to DownloadManager.
3. DownloadManager coordinates the creation and execution of download tasks.
4. Each DownloadTask establishes its own HTTP connection.
5. Downloaded data is written to local storage.
6. Progress information is updated and displayed through the graphical interface.

---

## 📂 Project Structure

The application separates its graphical interface, download management, and download execution responsibilities into individual components.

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

### Main Source Files

| File | Description |
|---|---|
| `MainGui.java` | Main desktop graphical interface. |
| `DownloadManager.java` | Coordinates multiple download operations. |
| `DownloadTask.java` | Handles individual file downloading. |

**Note:** The directory structure above is illustrative. Actual filenames, packages, and directories may differ depending on the repository organization.

---

## 🔄 Application Workflow

The application follows a sequence of steps to download files, save them locally, and display their progress.

### Step-by-Step Workflow

1. **Launch Application:** The user starts Smart Download Manager.
2. **Display Interface:** The main graphical window appears.
3. **Enter URL:** The user provides an HTTP download URL.
4. **Create Download Task:** A new task is created for the requested file.
5. **Coordinate Task:** DownloadManager manages the download operation.
6. **Execute Download:** The individual task starts independently.
7. **Establish Connection:** The application connects to the remote file source.
8. **Read File Data:** Downloaded content is received through the HTTP connection.
9. **Save File:** The content is written to local storage.
10. **Update Progress:** The download task provides progress information.
11. **Display Status:** The GUI displays the latest progress and download status.

### Workflow Diagram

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
       Execute Download Task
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

### 1. MainGui

Responsible for the graphical user interface.

**Responsibilities:**
- Displays the main application window.
- Handles user interactions.
- Displays download information.
- Shows progress indicators.
- Presents download statuses.

### 2. DownloadManager

Responsible for coordinating download operations.

**Responsibilities:**
- Manages multiple download tasks.
- Coordinates independent download operations.
- Connects the GUI with download execution.
- Organizes download management responsibilities.

### 3. DownloadTask

Responsible for executing an individual file download.

**Responsibilities:**
- Establishes an HTTP connection.
- Reads data from the remote source.
- Writes downloaded content to local storage.
- Updates download progress information.

### 4. HTTP Connection

Handles communication between the application and remote file sources.

**Responsibilities:**
- Connects to HTTP URLs.
- Reads remote file content.
- Provides data for the download process.

### 5. File Handling

Manages downloaded files through Java I/O operations.

**Responsibilities:**
- Creates local files.
- Writes downloaded data.
- Saves content in the designated directory.

### 6. Progress Monitoring

Tracks individual download operations.

**Responsibilities:**
- Maintains progress information.
- Updates download statuses.
- Provides progress information to the graphical interface.

---

## 🧵 Concurrency Implementation

**Multithreading is the central technical concept behind Smart Download Manager.**

Traditional sequential downloading processes files one after another. This means the next download must wait until the current operation finishes.

Smart Download Manager uses multithreading to allow multiple independent download tasks to execute concurrently.

### How Multithreading Works in This Project

1. The user submits a download URL.
2. The application creates a separate download task.
3. The task executes independently.
4. Additional tasks can be started without waiting for existing downloads to finish.
5. Each task maintains its own progress information.
6. The graphical interface displays the progress of active downloads.

### Sequential vs. Concurrent Downloads

| Sequential Downloads | Concurrent Downloads |
|---|---|
| Downloads execute one after another. | Multiple downloads execute concurrently. |
| The next download waits for the previous one. | Downloads progress independently. |
| Multiple downloads require more waiting. | Multiple operations can be managed together. |
| Progress is handled one operation at a time. | Each task has separate progress information. |

### Benefits of Multithreading

- Executes multiple download operations concurrently.
- Reduces unnecessary waiting between downloads.
- Supports application responsiveness when tasks run in the background.
- Enables independent progress monitoring.
- Demonstrates practical concurrent programming in Java.

---

## 🚀 Installation and Setup

Follow these steps to run Smart Download Manager on your local machine.

### Prerequisites

Make sure you have the following installed:

- Java Development Kit (JDK).
- A Java-compatible IDE, such as IntelliJ IDEA, Eclipse, or NetBeans.
- Git (optional).

### 1. Clone the Repository

```bash
git clone <your-repository-url>
```

### 2. Navigate to the Project Directory

```bash
cd Smart-Download-Manager
```

### 3. Open the Project

Open the project directory in your preferred Java IDE.

### 4. Compile the Source Files

Compile the Java source files using your IDE or Java compiler.

### 5. Run the Application

Run the main GUI class:

```bash
java MainGui
```

**Note:** The exact compilation and execution commands may vary depending on the package structure, build configuration, and dependencies of the project.

---

## 🖥️ How to Use

Follow these steps to use the application:

1. Launch Smart Download Manager.
2. Enter the URL of the file you want to download.
3. Start the download operation.
4. Add additional URLs to start more downloads.
5. Monitor individual download progress through the graphical table.
6. Check the status of each download.
7. Access downloaded files in the designated local directory.

---

## 🧪 Testing and Validation

Testing is included to validate important parts of the application's downloading functionality.

The project includes unit tests and a dedicated API testing utility to help verify communication with remote resources and core download operations.

### Testing Areas

| Testing Area | Purpose |
|---|---|
| HTTP Communication | Validate communication with remote file sources. |
| Download Operations | Check core downloading functionality. |
| Download Tasks | Validate individual task execution. |
| File Handling | Check downloaded file creation and saving. |
| API Testing Utility | Help verify HTTP communication. |

Testing supports the validation of the application's important functionality and helps identify potential issues during development.

---

## 🧠 Technical Concepts

This project demonstrates the practical use of several software engineering and programming concepts.

| Concept | Application in Project |
|---|---|
| Object-Oriented Programming | Organizing functionality into separate classes. |
| Multithreading | Executing multiple downloads concurrently. |
| HTTP Communication | Connecting to remote file sources. |
| Java I/O | Reading and saving downloaded files. |
| GUI Programming | Developing the interface using Swing and AWT. |
| Event Handling | Processing user interactions. |
| Modular Design | Separating GUI, management, and download responsibilities. |
| Unit Testing | Validating important application operations. |

---

## 📚 Learning Outcomes

Through the development of Smart Download Manager, the following practical skills and concepts were explored:

- Understanding multithreading and concurrent execution in Java.
- Managing multiple independent tasks.
- Developing desktop applications using Java Swing and AWT.
- Establishing HTTP connections with remote resources.
- Performing file input and output operations.
- Handling GUI events and user interactions.
- Designing modular and maintainable software components.
- Testing and validating application functionality.
- Applying object-oriented programming principles.
- Understanding how networking and concurrency work together in a desktop application.

---

## 🔮 Future Improvements

The application can be extended with additional features to improve download management, reliability, and user experience.

| Enhancement | Description |
|---|---|
| Pause and Resume | Allow users to pause and continue downloads where supported by the remote server. |
| Cancel Downloads | Stop individual download operations. |
| Retry Mechanism | Automatically retry failed downloads. |
| Download Speed Monitoring | Display the current downloading speed. |
| Estimated Time Remaining | Show the estimated time required to complete a download. |
| Download History | Maintain a record of previous downloads. |
| Download Queue | Organize downloads in a managed queue. |
| Configurable Storage | Allow users to choose download locations. |
| Improved Error Handling | Handle connection failures and invalid URLs more effectively. |
| Additional Protocol Support | Extend downloading support beyond HTTP where appropriate. |

---

## 👨‍💻 Project Information

Smart Download Manager was developed as part of the **Software Construction & Development** course.

The project focuses on practical Java development and demonstrates how multithreading, HTTP communication, file handling, and GUI programming can be combined to develop a functional desktop application.

### Project Details

| Detail | Description |
|---|---|
| Project Name | Smart Download Manager |
| Category | Java Desktop Application |
| Programming Language | Java |
| GUI Framework | Java Swing |
| GUI Toolkit | Java AWT |
| Main Concept | Multithreading and Concurrency |
| Networking | HTTP Communication |
| File Handling | Java I/O |
| Development Focus | Concurrent File Downloads |
| Course | Software Construction & Development |

---

<div align="center">

### Built with Java, Swing, AWT, and Multithreading.

**Exploring concurrent programming through practical software development.**

</div>
