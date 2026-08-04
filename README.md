Smart Download Manager 📥
A desktop download manager built in Java, with a GUI, real-time progress tracking, and support for downloading files, images, and videos concurrently.
Features
Concurrent downloads — download files, images, and videos in parallel via HTTP
Live progress tracking — a progress table shows real-time status of each download
GUI interface — built with a Java Swing/AWT-based front end
Automatic file saving — downloaded content is saved directly to a local downloads folder
API testing utility — includes a dedicated tester for verifying download endpoints
Unit tested — core downloader logic is covered by tests
Tech Stack
<p> <img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white"> </p>
**Project Structure:**
**File	Purpose**
**MainGui.java**	Application entry point and GUI layout
**DownloadManager.java**	Core logic for managing and coordinating downloads
**HttpDownloadTask.java**	Handles individual file downloads over HTTP
**DownloadStatus.java**	Tracks per-download status/progress state
**ProgressBarRender.java**	Renders live progress in the download table
**ApiTester.java**	Utility for testing download API endpoints
**DownloaderTest.java**	Unit tests for the downloader logic
**About**
Built as a Software Construction & Development course project — focused on applying object-oriented design, concurrency, and GUI development to a practical multithreaded download manager.
