

# Smart Download Manager

A Java-based desktop application designed to manage multiple file downloads simultaneously using multithreading and concurrent processing.

## Project Overview

The **Smart Download Manager** is a desktop application developed using Java Swing and AWT. It allows users to download multiple files at the same time while monitoring the progress of each download independently.

The application uses Java multithreading to handle multiple download tasks concurrently. It also uses HTTP networking and Java I/O operations to retrieve files from the internet and save them to the local system.

This project was developed as part of the **Software Construction & Development** course.

## Features

- **Multiple Downloads:** Download multiple files simultaneously.
- **Multithreading:** Uses Java threads to perform downloads concurrently.
- **Individual Progress Tracking:** Each download task maintains its own progress.
- **Download Management:** Centralized management of download tasks.
- **HTTP Networking:** Connects to online resources to retrieve files.
- **File Handling:** Saves downloaded files to the local system.
- **Desktop Interface:** Provides a graphical user interface using Java Swing and AWT.
- **Testing:** Includes unit testing and a dedicated API testing utility.

## Technologies Used

| Technology            | Purpose                             |
| --------------------- | ----------------------------------- |
| Java                  | Core application development        |
| Java Swing            | Graphical user interface            |
| Java AWT              | Desktop UI components               |
| Multithreading        | Concurrent download processing      |
| HTTP Networking       | Communication with online resources |
| Java I/O              | File reading and writing            |
| JUnit / Testing Tools | Unit testing                        |

## Project Architecture

The application follows a modular structure in which different components handle the user interface, download management, and individual download operations.

```text
              +----------------------+
              |       MainGui        |
              |   Graphical Interface |
              +----------+-----------+
                         |
                         v
              +----------------------+
              |   DownloadManager    |
              |  Manages Download    |
              |       Tasks          |
              +----------+-----------+
                         |
                         v
              +----------------------+
              |    HttpDownloadTask  |
              | Individual Download  |
              |     Processing       |
              +----------+-----------+
                         |
                         v
              +----------------------+
              |    Local Storage     |
              |   Downloaded Files   |
              +----------------------+
```

### Main Components

**1. MainGui.java**

Handles the graphical user interface of the application using Java Swing and AWT. It provides the interface through which users interact with the download manager.

**2. DownloadManager.java**

Responsible for managing download tasks. It coordinates multiple downloads and helps organize their execution.

**3. HttpDownloadTask.java**

Handles individual file download operations using HTTP networking and Java I/O. Each task can run independently through multithreading.

## How It Works

1. The user interacts with the application through the graphical interface.
2. A download task is created for the requested file.
3. The DownloadManager manages the download task.
4. The application uses a separate thread to execute the download operation.
5. HttpDownloadTask retrieves the file from the online resource.
6. Java I/O operations save the downloaded file to local storage.
7. The application tracks the progress of individual download tasks.

## Project Structure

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

*Note: The project structure is illustrative. Adjust the file and folder names according to your actual project.*

## Installation and Setup

### Prerequisites

Before running the project, make sure you have:

- Java Development Kit (JDK) installed.
- A Java IDE such as IntelliJ IDEA, Eclipse, or NetBeans.
- Git installed (optional).

### Clone the Repository

```bash
git clone <repository-url>
```

### Open the Project

1. Open your Java IDE.
2. Import or open the project folder.
3. Make sure the JDK is properly configured.
4. Check the source files and project structure.

### Compile and Run

If your Java files use the default package and have no additional dependencies, you can compile and run the project using:

```bash
javac -d out src/*.java
```

Run the application:

```bash
java -cp out MainGui
```

Alternatively, run `MainGui.java` directly from your Java IDE.

## Testing

Testing is an important part of the project to check whether the download components work correctly.

The project includes:

- **Unit Testing:** Used to test individual application components.
- **API Testing Utility:** Used to test API-related functionality.
- **Download Testing:** Used to check file downloading and saving operations.
- **Concurrent Execution Testing:** Used to examine multiple download tasks running at the same time.

## Key Concepts Implemented

### 1. Multithreading

Multithreading allows multiple download operations to execute concurrently instead of processing every download one by one.

### 2. Concurrent Processing

The application manages multiple download tasks while allowing each task to perform its work independently.

### 3. HTTP Networking

HTTP networking is used to communicate with online resources and retrieve files.

### 4. File Handling

Java I/O operations are used to write downloaded data into files on the local system.

### 5. Graphical User Interface

Java Swing and AWT provide the desktop interface through which users interact with the application.

## Learning Outcomes

Through this project, I gained practical experience in:

- Developing desktop applications using Java.
- Understanding multithreading and concurrent execution.
- Working with HTTP networking.
- Performing file handling using Java I/O.
- Designing graphical interfaces using Swing and AWT.
- Organizing application components using modular programming.
- Understanding software testing and debugging.

## Future Improvements

Possible future improvements include:

- Adding pause and resume functionality.
- Adding download cancellation.
- Supporting download speed monitoring.
- Improving the graphical user interface.
- Adding download history.
- Supporting download categories and file organization.
- Improving error handling and download reliability.

## Course Information

**Course:** Software Construction & Development

**Project:** Smart Download Manager

**Status:** Developed

---

## About Me

I am a Software Engineering student interested in building practical software applications and exploring modern technologies.

My areas of interest include:

- Artificial Intelligence and Machine Learning
- Deep Learning and Generative AI
- Computer Vision
- Full-Stack Development
- Software Engineering
- Java Development

##

