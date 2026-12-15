# 📥 Smart Download Manager
### Concurrent File Downloading Desktop Application

<div align="center">

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Java Swing](https://img.shields.io/badge/GUI-Java%20Swing-007396?style=for-the-badge)
![Java AWT](https://img.shields.io/badge/Toolkit-Java%20AWT-5382A1?style=for-the-badge)
![Multithreading](https://img.shields.io/badge/Concept-Multithreading-7952B3?style=for-the-badge)
![HTTP](https://img.shields.io/badge/Networking-HTTP-198754?style=for-the-badge)
![Java I/O](https://img.shields.io/badge/File%20Handling-Java%20I%2FO-ED8B00?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Developed-success?style=for-the-badge)

**A multithreaded Java desktop application designed to download and manage multiple files concurrently.**

Smart Download Manager provides a centralized graphical interface for initiating multiple HTTP downloads, monitoring individual progress, and tracking download statuses in real time.

Built to demonstrate practical software engineering concepts, including **multithreading, concurrent execution, HTTP communication, file handling, and object-oriented programming.**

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

Smart Download Manager is a Java-based desktop application developed to simplify and organize the process of downloading multiple files from HTTP URLs.

Traditional downloading approaches often require users to manage download operations individually. When multiple files need to be downloaded, handling each operation separately can become time-consuming and inconvenient.

This project addresses that limitation through **multithreading**, allowing multiple download tasks to execute concurrently rather than waiting for one download to finish before starting another.

Each download operates independently and maintains its own progress information, while a centralized graphical interface provides an organized view of active download operations.

The application combines:

- **Java Swing and AWT** for desktop GUI development.
- **Multithreading** for concurrent download execution.
- **HTTP Connections** for communication with remote file sources.
- **Java I/O** for reading and saving downloaded files.
- **Object-Oriented Programming** for modular application design.

Developed as part of the **Software Construction & Development** course, this project demonstrates how fundamental programming and software engineering concepts can be combined to build a practical desktop application.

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

Downloading multiple files individually can become inefficient when users have to wait for one operation to complete before starting another.

Managing several downloads separately also makes it difficult to monitor their progress, identify their current statuses, and organize downloaded files.

Smart Download Manager addresses these challenges by providing a centralized desktop application that supports:

- Concurrent downloading of multiple files.
- Independent execution of download tasks.
- Individual download progress monitoring.
- Visual download status indicators.
- Automatic saving of downloaded files.
- A graphical interface for managing download operations.

The main goal is to make multiple file downloads easier to manage through concurrent execution and centralized monitoring.

---

## 🎯 Project Objectives

The primary objectives of this project are:

1. Develop a functional desktop application using Java.
2. Implement multithreading to support concurrent downloads.
3. Apply object-oriented programming principles.
4. Establish HTTP connections with remote file sources.
5. Handle file downloading and local storage operations.
6. Display individual download progress through a graphical interface.
7. Organize application functionality into reusable components.
8. Test and validate important downloading operations.
9. Improve understanding of concurrent programming and desktop application development.

---

## ✨ Key Features

### 1. Concurrent File Downloads

**Core functionality:** The application allows multiple file downloads to execute independently rather than processing them sequentially.

**Key capabilities:**
- Download multiple files simultaneously.
- Execute each download as an independent task.
- Use multithreading for concurrent execution.
- Start additional downloads while existing tasks are running.
- Manage multiple download operations through one application.

### 2. Real-Time Progress Monitoring

Users can monitor individual download operations through the graphical interface.

**Key capabilities:**
- Display download information in a structured table.
- Show individual progress indicators.
- Track the progress of active downloads.
- Display download status information.
- Monitor multiple downloads independently.

### 3. Interactive Desktop Interface

The application provides a graphical user interface developed using Java Swing and AWT.

**Key capabilities:**
- Desktop-based graphical interface.
- Centralized download management.
- Structured download information table.
- Individual progress indicators.
- GUI-based interaction with download operations.

### 4. Automatic File Management

Downloaded content is saved to local storage through Java I/O operations.

**Key capabilities:**
- Create local files.
- Write downloaded data to storage.
- Save downloaded content in a designated directory.
- Handle file output operations.

### 5. Independent Download Status

Each download maintains its own progress and status information.

**Key capabilities:**
- Monitor individual download operations.
- Track progress separately.
- Display current download status.
- Identify completed download operations.
- Keep multiple download operations organized.

### 6. HTTP Communication Testing

The project includes a dedicated API testing utility to help validate communication with remote file sources.

**Key capabilities:**
- Test HTTP communication.
- Validate connections to remote resources.
- Help verify downloading functionality.

### 7. Unit Testing

The project includes tests for important parts of the downloading functionality.

**Key capabilities:**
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

Smart Download Manager follows a modular architecture in which separate components handle the graphical interface, download coordination, individual download execution, and progress monitoring.

The architecture separates user interaction from the actual downloading process, making the application easier to organize and maintain.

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
                +--------------+--------------+
                |              |              |
                v              v              v
          +-----------+  +-----------+  +-----------+
          | Download  |  | Download  |  | Download  |
          |  Task 1   |  |  Task 2   |  |  Task 3   |
          +-----+-----+  +-----+-----+  +-----+-----+
                |              |              |
                v              v              v
          +-----------+  +-----------+  +-----------+
          | HTTP      |  | HTTP      |  | HTTP      |
          | Connection|  | Connection|  | Connection|
          +-----+-----+  +-----+-----+  +-----+-----+
                |              |              |
                v              v              v
          +-----------+  +-----------+  +-----------+
          | Local     |  | Local     |  | Local     |
          | File A    |  | File B    |  | File C    |
          +-----------+  +-----------+  +-----------+
                |              |              |
                +--------------+--------------+
                               |
                               v
                    +----------------------+
                    | Progress Monitoring  |
                    |  & Status Updates    |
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

### Architecture Explanation

1. The user interacts with the application through the main GUI.
2. The GUI passes the download request to the DownloadManager.
3. The DownloadManager coordinates the creation and execution of download tasks.
4. Each DownloadTask establishes its own HTTP connection.
5. Downloaded data is written to local storage.
6. Progress information is updated and displayed through the GUI.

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

**Note:** This is an illustrative structure based on the components described in this README. Actual filenames, packages, and directories may differ depending on the repository organization.

### Main Source Files

| File | Description |
|---|---|
| `MainGui.java` | Main desktop interface. |
| `DownloadManager.java` | Coordinates multiple download operations. |
| `DownloadTask.java` | Handles individual file downloading. |

---

## 🔄 Application Workflow

The application follows a straightforward process, starting with a download URL and ending with the downloaded file being saved locally.

### Step-by-Step Workflow

1. **Launch Application:** The user starts Smart Download Manager.
2. **Display Interface:** The main graphical window appears.
3. **Enter URL:** The user provides an HTTP download URL.
4. **Create Download Task:** A new task is created for the requested file.
5. **Coordinate Task:** The DownloadManager manages the download operation.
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

The application is divided into components with separate responsibilities. Each component contributes to the overall downloading process.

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

- Java Development Kit (JDK).
- Java-compatible IDE, such as IntelliJ IDEA, Eclipse, or NetBeans.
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

Testing helps verify that the application can communicate with remote resources, execute download operations, and save files correctly.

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

The project demonstrates several important software development concepts through practical implementation.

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
- Understanding how networking and concurrency work together in a desktop application.

---

## 🔮 Future Improvements

The application can be extended with additional functionality to improve download management, reliability, and user experience.

Potential enhancements include:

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
