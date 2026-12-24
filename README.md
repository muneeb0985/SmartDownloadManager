# 📥 Smart Download Manager

### Java Desktop Application | Multithreading | Concurrent File Downloads

<p align="center">
  <img src="https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java">
  <img src="https://img.shields.io/badge/Java_Swing-GUI-007396?style=for-the-badge" alt="Java Swing">
  <img src="https://img.shields.io/badge/Multithreading-Concurrency-2E8B57?style=for-the-badge" alt="Multithreading">
  <img src="https://img.shields.io/badge/Java_AWT-Desktop_UI-4479A1?style=for-the-badge" alt="Java AWT">
</p>

<p align="center">
  <strong>Concurrent Downloads • Progress Tracking • HTTP Networking • File Management</strong>
</p>

---

## 📌 Overview

The **Smart Download Manager** is a Java-based desktop application developed using Java Swing and AWT. It allows users to download multiple files simultaneously while monitoring the progress of each download independently.

The application uses **multithreading and concurrent processing** to execute multiple download operations without requiring each task to wait for another. HTTP networking is used to retrieve files from online resources, while Java I/O handles saving downloaded files to the local system.

The project focuses on applying core Java programming concepts, particularly multithreading, networking, file handling, and graphical user interface development.

This project was developed as part of the **Software Construction & Development** course.

---

## ✨ Key Features

| Feature | Description |
|---|---|
| Multiple Downloads | Allows multiple files to be downloaded simultaneously. |
| Multithreading | Executes download operations using separate threads. |
| Individual Progress Tracking | Tracks the progress of each download independently. |
| Download Management | Provides centralized management of download tasks. |
| HTTP Networking | Connects to online resources to retrieve files. |
| File Handling | Saves downloaded files to the local storage system. |
| Desktop Interface | Provides a graphical interface using Java Swing and AWT. |
| Testing Support | Includes unit testing and a dedicated API testing utility. |

---

## 🛠️ Technology Stack

### Core Technologies

<p align="center">
  <img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white" alt="Java">
  <img src="https://img.shields.io/badge/Swing-GUI-007396?style=flat-square" alt="Swing">
  <img src="https://img.shields.io/badge/AWT-Desktop_UI-4479A1?style=flat-square" alt="AWT">
  <img src="https://img.shields.io/badge/JUnit-Testing-25A162?style=flat-square&logo=junit5&logoColor=white" alt="JUnit">
</p>

| Technology | Purpose |
|---|---|
| Java | Core application development and business logic. |
| Java Swing | Development of the graphical user interface. |
| Java AWT | Provides desktop UI components and functionality. |
| Multithreading | Executes multiple download operations concurrently. |
| HTTP Networking | Communicates with online resources to retrieve files. |
| Java I/O | Handles file creation, reading, and writing operations. |
| JUnit / Testing Tools | Supports unit testing and application testing. |

---

## 🏗️ System Architecture

The application follows a modular architecture that separates the graphical interface, download management, and individual download processing.

```text
                  SMART DOWNLOAD MANAGER
                            |
                            v
                  +----------------------+
                  |       MainGui        |
                  |  Graphical Interface |
                  +----------+-----------+
                             |
                             v
                  +----------------------+
                  |   DownloadManager    |
                  |                      |
                  |  Manages Download    |
                  |       Tasks          |
                  +----------+-----------+
                             |
                   +---------+---------+
                   |         |         |
                   v         v         v
                Thread 1  Thread 2  Thread 3
                   |         |         |
                   v         v         v
              +--------------------------+
              |     HttpDownloadTask     |
              |                          |
              |  Individual HTTP and     |
              |  File Download Handling  |
              +------------+-------------+
                           |
                           v
                  +----------------------+
                  |    Local Storage     |
                  |                      |
                  |   Downloaded Files   |
                  +----------------------+
```

### Main Components

**1. MainGui.java**

Responsible for the graphical interface using Java Swing and AWT. It provides the interface through which users interact with the download manager.

**2. DownloadManager.java**

Manages download tasks and coordinates their execution. It helps organize multiple download operations within the application.

**3. HttpDownloadTask.java**

Handles individual file download operations using HTTP networking and Java I/O. Each download task can execute independently through multithreading.

---

## ⚙️ How It Works

The application follows a simple download workflow:

1. The user interacts with the application through the graphical interface.
2. A download request is created for the selected file.
3. The `DownloadManager` receives and manages the download task.
4. A separate thread executes the download operation.
5. `HttpDownloadTask` connects to the online resource and retrieves the file.
6. Java I/O operations write the downloaded data to local storage.
7. The application tracks the progress of individual download tasks.

This process allows multiple downloads to run concurrently rather than waiting for each download to finish before starting another.

---

## 📂 Project Structure

```text
Smart-Download-Manager/
│
├── src/
│   ├── MainGui.java
│   ├── DownloadManager.java
│   └── HttpDownloadTask.java
│
├── test/
│   └── Unit Testing Files
│
├── downloads/
│   └── Downloaded Files
│
└── README.md
```

| File / Directory | Description |
|---|---|
| `src/` | Contains the main Java source files. |
| `MainGui.java` | Handles the graphical user interface. |
| `DownloadManager.java` | Manages and coordinates download tasks. |
| `HttpDownloadTask.java` | Performs individual HTTP download operations. |
| `test/` | Contains unit testing files. |
| `downloads/` | Stores downloaded files. |
| `README.md` | Contains project documentation. |

*Note: The structure above is illustrative. Actual filenames and directories may vary depending on the project implementation.*

---

## 🚀 Installation and Setup

Follow these steps to set up and run the application locally.

### Prerequisites

Make sure you have the following installed:

- [Java Development Kit (JDK)](https://www.oracle.com/java/technologies/downloads/)
- [IntelliJ IDEA](https://www.jetbrains.com/idea/), [Eclipse](https://eclipseide.org/), or [NetBeans](https://netbeans.apache.org/)
- [Git](https://git-scm.com/) (optional)

### 1. Clone the Repository

```bash
git clone YOUR_REPOSITORY_URL
```

### 2. Navigate to the Project Directory

```bash
cd Smart-Download-Manager
```

### 3. Open the Project

1. Open your preferred Java IDE.
2. Import or open the project directory.
3. Configure the JDK.
4. Check the source files and project structure.

### 4. Compile the Application

If the Java files use the default package and do not require additional dependencies, compile them using:

```bash
javac -d out src/*.java
```

### 5. Run the Application

```bash
java -cp out MainGui
```

Alternatively, open `MainGui.java` in your Java IDE and run the main class directly.

---

## 🧪 Testing

Testing is used to verify the behavior of different application components and download operations.

The project includes the following testing areas:

| Testing Type | Purpose |
|---|---|
| Unit Testing | Checks individual application components. |
| API Testing Utility | Tests API-related functionality. |
| Download Testing | Checks file retrieval and saving operations. |
| Concurrent Execution Testing | Examines multiple download tasks running simultaneously. |

These testing activities help identify errors and verify that the download functionality works as expected.

---

## 🧠 Core Concepts Implemented

### 1. Multithreading

Multithreading allows multiple download operations to execute at the same time. Each download can run independently instead of blocking other download tasks.

### 2. Concurrent Processing

Concurrent processing allows the application to manage multiple download tasks during the same period of execution.

### 3. HTTP Networking

HTTP networking enables the application to communicate with online resources and retrieve files from remote servers.

### 4. File Handling

Java I/O operations are used to create files and write downloaded data into local storage.

### 5. Graphical User Interface

Java Swing and AWT are used to develop the desktop interface, allowing users to interact with the application's functionality.

### 6. Modular Programming

The application separates its responsibilities into different components, making the code easier to understand, organize, and maintain.

---

## 🎯 Project Objectives

- Develop a desktop-based file download management application.
- Implement multiple simultaneous download operations.
- Understand practical implementation of Java multithreading.
- Apply HTTP networking to retrieve online files.
- Handle file operations using Java I/O.
- Develop a graphical interface using Swing and AWT.
- Apply modular programming and software testing concepts.

---

## 📚 Learning Outcomes

Through this project, I gained practical experience in:

- Developing desktop applications using Java.
- Understanding threads and concurrent execution.
- Managing multiple background tasks.
- Working with HTTP networking.
- Reading and writing files using Java I/O.
- Designing graphical interfaces with Swing and AWT.
- Organizing application components using modular programming.
- Testing and debugging Java applications.

---

## 🔮 Future Enhancements

The following improvements can extend the application's functionality:

- [ ] Add pause and resume functionality for downloads.
- [ ] Implement download cancellation.
- [ ] Display real-time download speed.
- [ ] Add download history and activity logs.
- [ ] Support download categories and file organization.
- [ ] Improve the graphical user interface.
- [ ] Add better error handling and network failure recovery.
- [ ] Implement automatic retry for failed downloads.

---

## 🎓 Course Information

| Property | Details |
|---|---|
| Course | Software Construction & Development |
| Project Name | Smart Download Manager |
| Programming Language | Java |
| Application Type | Desktop Application |
| Project Status | Developed |

---

## 👨‍💻 About Me

I am a Software Engineering student interested in building practical software applications and exploring modern technologies.

My technical interests include:

- Artificial Intelligence and Machine Learning
- Deep Learning and Generative AI
- Computer Vision
- Full-Stack Development
- Software Engineering
- Java Development

I enjoy working on hands-on projects, exploring new technologies, and developing solutions that strengthen my programming and software engineering skills.

---

<p align="center">
  <strong>Thank you for visiting my project repository!</strong>
</p>
