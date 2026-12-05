Smart Download Manager 📥

A Java-based desktop download manager designed to handle multiple downloads simultaneously through an interactive graphical interface. It features concurrent HTTP downloads, real-time progress monitoring, and automatic file management, providing an efficient and user-friendly downloading experience.

Features

Concurrent Downloads: Download multiple files, images, and videos simultaneously using HTTP connections.

Real-Time Progress Tracking: Monitor individual download progress, status, and completion through a dynamic progress table.

Graphical User Interface: Interactive desktop interface developed using Java Swing and AWT.

Automatic File Management: Automatically saves downloaded content to a designated local downloads directory.

Download Status Monitoring: Tracks the progress and current state of individual download tasks.

API Testing Utility: Includes a dedicated utility for testing and validating download API endpoints.

Unit Testing: Core downloading functionality is covered by unit tests to ensure reliability and correctness.
<p> <img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white"> </p>
Project Structure

File

Purpose

MainGui.java

Application entry point and graphical interface layout.

DownloadManager.java

Core component responsible for managing and coordinating download operations.

HttpDownloadTask.java

Handles individual HTTP download tasks.

DownloadStatus.java

Maintains the status and progress information of each download.

ProgressBarRender.java

Displays real-time download progress within the GUI table.

ApiTester.java

Utility for testing and validating download API endpoints.

DownloaderTest.java

Contains unit tests for verifying the downloader's core functionality.

Tech Stack
**About**
Built as a Software Construction & Development course project — focused on applying object-oriented design, concurrency, and GUI development to a practical multithreaded download manager.
