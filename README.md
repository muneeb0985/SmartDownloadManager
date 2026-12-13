# 📥 Smart Download Manager
### Concurrent File Downloading Desktop Application

<div align="center">

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Java Swing](https://img.shields.io/badge/GUI-Java%20Swing-007396?style=for-the-badge)
![AWT](https://img.shields.io/badge/Toolkit-Java%20AWT-5382A1?style=for-the-badge)
![Multithreading](https://img.shields.io/badge/Concept-Multithreading-7952B3?style=for-the-badge)
![HTTP](https://img.shields.io/badge/Networking-HTTP-198754?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Developed-success?style=for-the-badge)

**A Java-based desktop application for downloading and managing multiple files concurrently.**

Smart Download Manager provides a centralized graphical interface for starting multiple HTTP downloads, monitoring individual progress, and tracking download statuses in real time.

**Demonstrating practical applications of multithreading, concurrent execution, HTTP communication, file handling, and object-oriented programming.**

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
- [Testing and Validation](#-testing-and-validation)
- [Technical Concepts](#-technical-concepts)
- [Learning Outcomes](#-learning-outcomes)
- [Future Improvements](#-future-improvements)
- [Project Information](#-project-information)

---

## 📌 Overview

Smart Download Manager is a Java desktop application developed to simplify the process of downloading multiple files from HTTP URLs.

Traditional sequential downloading requires users to wait for one download to finish before starting another. This application addresses that limitation by using **multithreading**, allowing multiple download operations to execute independently.

Each download is handled as a separate task, making it possible to monitor individual progress and download statuses through a centralized graphical interface.

The application combines Java Swing and AWT for its user interface, HTTP connections for remote file communication, and Java I/O for saving downloaded files locally.

Developed as part of the **Software Construction & Development** course, the project demonstrates how fundamental software engineering and programming concepts can be applied to a practical desktop application.

### What This Project Demonstrates

- Object-Oriented Programming (OOP)
- Multithreading and concurrent execution
- Java Swing and AWT GUI development
- HTTP communication and networking
- File input and output operations
- Event-driven programming
- Modular software architecture
- Unit testing and application validation

---

## 🎯 Problem Statement

Downloading multiple files individually can become time-consuming when each download must be completed before another begins.

Managing several downloads separately also makes it difficult to monitor their progress, identify their statuses, and organize downloaded files.

Smart Download Manager addresses these challenges through a centralized desktop application that provides:

- Concurrent downloading of multiple files.
- Independent execution of download tasks.
- Individual progress monitoring.
- Visual download status indicators.
- Automatic saving of downloaded files to local storage.
- A graphical interface for managing download operations.

---

## 🎯 Project Objectives

The primary objectives of this project are:

1. Develop a functional desktop application using Java.
2. Implement multithreading to support concurrent downloads.
3. Apply object-oriented programming principles.
4. Establish HTTP connections with remote file sources.
5. Handle file downloading and local storage operations.
6. Display download progress through a graphical interface.
7. Organize application functionality into reusable components.
8. Test and validate important downloading operations.

---

## ✨ Key Features

### 1. Concurrent File Downloads

<badge color="success">Core Feature</badge>

The application supports multiple download operations running independently instead of processing files one after another.

**Capabilities:**
- Download multiple files simultaneously.
- Execute each download as an independent task.
- Use multithreading for concurrent execution.
- Start additional downloads while existing tasks are running.

### 2. Real-Time Progress Monitoring

Users can monitor the progress of individual download operations through the graphical interface.

**Capabilities:**
- Display download information in a structured table.
- Show individual progress indicators.
- Track the progress of active downloads.
- Display download status information.

### 3. Interactive Desktop Interface

The application provides a graphical user interface developed using Java Swing and AWT.

**Capabilities:**
- Desktop-based graphical interface.
- Centralized download management.
- Structured download information table.
- Individual progress indicators.
- GUI-based interaction with download operations.

### 4. Automatic File Management

Downloaded content is saved to local storage using Java I/O operations.

**Capabilities:**
- Create local files.
- Write downloaded data to storage.
- Save downloaded content in a designated directory.
- Manage file output operations.

### 5. Independent Download Status

Each download maintains its own progress and status information.

**Capabilities:**
- Monitor individual download operations.
- Track download progress separately.
- Display completion and current status information.
- Keep multiple download operations organized.

### 6. HTTP Communication Testing

The project includes a dedicated API testing utility to help validate communication with remote file sources.

**Capabilities:**
- Test HTTP communication.
- Validate connections to remote resources.
- Help verify downloading functionality.

### 7. Unit Testing

The project includes tests for important parts of the downloading functionality.

**Capabilities:**
- Validate core download operations.
- Test important application functionality.
- Support application reliability through automated testing.

---

## 🛠️ Technology Stack

The application combines Java desktop development, networking, file handling, and concurrent programming.

| Technology | Category | Purpose |
|---|---|---|
| Java | Programming Language | Core application development |
| Java Swing | GUI Framework | Building the desktop interface |
| Java AWT | GUI Toolkit | GUI components and rendering |
| HTTP Connections | Networking | Communicating with remote file sources |
| Multithreading | Concurrency | Running multiple download tasks |
| Java I/O | File Handling | Reading and saving downloaded files |
| Unit Testing | Testing | Validating core functionality |

### Core Technical Concepts

- Object-Oriented Programming
- Multithreading and concurrency
- HTTP communication
- File input and output
- Event-driven programming
- GUI development
- Modular software design
- Unit testing

---

## 🏗️ System Architecture

Smart Download Manager follows a modular architecture in which different components handle the user interface, download coordination, individual download execution, and progress monitoring.

The `MainGui` provides the graphical interface and receives user interactions.

The `DownloadManager` coordinates multiple download operations, while individual `DownloadTask` instances handle their respective HTTP connections, file transfers, and progress updates.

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
          | HTTP      | | HTTP      | | HTTP      |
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
                   | Progress Monitoring |
                   |  & Status Updates   |
                   +----------+-----------+
                              |
                              v
                   +----------------------+
                   |      MainGui         |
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

---

## 📂 Project Structure

The project separates its main GUI, download management, and download execution responsibilities into individual components.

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

**Note:** This is an illustrative structure. Actual filenames, packages, and directories may differ depending on the repository organization.

### Main Source Files

| File | Description |
|---|---|
| `MainGui.java` | Main desktop interface. |
| `DownloadManager.java` | Coordinates multiple download operations. |
| `DownloadTask.java` | Handles individual file downloading. |

---

## 🔄 Application Workflow

The application follows a straightforward process, from receiving a download URL to saving the file and displaying its progress.

### Step-by-Step Workflow

1. **Launch Application:** The user starts Smart Download Manager.
2. **Display Interface:** The main graphical window appears.
3. **Enter URL:** The user provides an HTTP download URL.
4. **Create Download Task:** A new task is created for the requested file.
5. **Coordinate Task:** The `DownloadManager` manages the download operation.
6. **Execute Download:** The individual task starts independently.
7. **Establish Connection:** The application connects to the remote file source.
8. **Read File Data:** Downloaded content is received through the HTTP connection.
9. **Save File:** The content is written to local storage.
10. **Update Progress:** The download task provides progress information.
11. **Display Status:** The GUI displays the latest progress and status.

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

The application is divided into components with separate responsibilities.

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

## 🧵 Concurrency Design

Multithreading is the central technical concept behind Smart Download Manager.

Instead of executing download operations sequentially, the application allows multiple independent download tasks to execute concurrently.

Each task handles its own download operation, allowing users to monitor several downloads through one interface.

### How Concurrency Works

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
| Managing multiple downloads takes more waiting time. | Multiple downloads can be managed together. |
| Progress is handled one operation at a time. | Each task has separate progress information. |

### Benefits of Multithreading

- Allows multiple download operations to execute concurrently.
- Reduces unnecessary waiting between downloads.
- Helps maintain application responsiveness when implemented with background tasks.
- Provides independent progress monitoring.
- Demonstrates practical concurrent programming in Java.

---

## 🚀 Installation and Setup

Follow these steps to run the project locally.

### Prerequisites

Make sure you have the following installed:

- Java Development Kit (JDK)
- Java-compatible IDE, such as IntelliJ IDEA, Eclipse, or NetBeans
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

Open the project directory in your preferred Java IDE.

### 4. Compile the Source Files

Compile the Java source files using your IDE or Java compiler.

### 5. Run the Application

Run the main GUI class:

```bash
java MainGui
```

**Note:** The exact compilation and execution commands may vary depending on the project's package structure, build configuration, and dependencies.

---

## 🖥️ How to Use

Follow these steps to use Smart Download Manager:

1. Launch the application.
2. Enter the URL of the file you want to download.
3. Start the download operation.
4. Add additional URLs to start more downloads.
5. Monitor individual download progress through the graphical table.
6. Check the status of each download.
7. Access downloaded files in the designated local directory.

---

## 🧪 Testing and Validation

The project includes testing for important parts of its downloading functionality.

### Testing Areas

| Testing Area | Purpose |
|---|---|
| HTTP Communication | Validate communication with remote file sources. |
| Download Operations | Check core downloading functionality. |
| Download Tasks | Validate individual task execution. |
| File Handling | Check downloaded file creation and saving. |
| API Testing Utility | Help verify HTTP communication. |

Unit tests and the dedicated API testing utility support the validation of core application functionality.

---

## 🧠 Technical Concepts

The project demonstrates several important software development concepts.

| Concept | Application in Project |
|---|---|
| OOP | Organizing application functionality into separate classes. |
| Multithreading | Executing multiple downloads concurrently. |
| HTTP Communication | Connecting to remote file sources. |
| Java I/O | Reading and saving downloaded files. |
| GUI Programming | Building the desktop interface with Swing and AWT. |
| Event Handling | Processing user interactions. |
| Modular Design | Separating GUI, management, and download responsibilities. |
| Unit Testing | Validating important application operations. |

---

## 📚 Learning Outcomes

Through this project, the following practical skills and concepts were developed:

- Understanding multithreading and concurrent execution in Java.
- Managing multiple independent tasks.
- Building desktop applications using Java Swing and AWT.
- Establishing HTTP connections with remote resources.
- Performing file input and output operations.
- Handling GUI events and user interactions.
- Designing modular and maintainable software components.
- Testing and validating application functionality.
- Applying object-oriented programming principles to a practical project.

---

## 🔮 Future Improvements

The application can be extended with additional functionality to improve download management and user experience.

Potential enhancements include:

- **Pause and Resume:** Allow users to pause and continue downloads.
- **Cancel Downloads:** Stop individual download operations.
- **Retry Mechanism:** Automatically retry failed downloads.
- **Download Speed Monitoring:** Display the current downloading speed.
- **Estimated Time Remaining:** Show the estimated time required to complete a download.
- **Download History:** Maintain a record of previous downloads.
- **Download Queue:** Organize downloads in a managed queue.
- **Configurable Storage:** Allow users to choose download locations.
- **Improved Error Handling:** Handle connection failures and invalid URLs more effectively.
- **Additional Protocol Support:** Extend downloading support beyond HTTP where appropriate.

---

## 👨‍💻 Project Information

Smart Download Manager was developed as part of the **Software Construction & Development** course.

The project focuses on practical Java development and demonstrates how multithreading, HTTP communication, file handling, and GUI programming can be combined to build a useful desktop application.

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
