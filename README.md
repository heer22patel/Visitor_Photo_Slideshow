Live Event Photo Sharing & Display System

Project Overview

The Live Event Photo Sharing & Display System is a web-based application developed for events and gatherings. It enables visitors to upload pictures directly from their smartphones to a central server. The uploaded images are then automatically displayed on a connected Smart TV or projector, providing a real-time photo-sharing experience for everyone at the venue.

Technologies Used

- Server-Side: Core PHP 8.x
- Database: MySQL (managed through XAMPP/phpMyAdmin)
- Client-Side: HTML5, CSS3 (custom Glassmorphism design), and Vanilla JavaScript using the Fetch API

Installation and Configuration

Requirements

Before setting up the application, ensure that you have:

- XAMPP installed on Windows or LAMPP/Apache configured on Ubuntu.
- Git installed on your system.

Steps to Configure the Project

1. Download the Project:
   
   Open your web server's root folder ("C:\xampp\htdocs" for Windows or "/var/www/html" for Ubuntu). Clone the repository using:
   
   "git clone <YOUR_GITHUB_REPO_URL> visitor_slideshow"

2. Set Up the MySQL Database:
   
   - Start the Apache and MySQL modules from your XAMPP control panel.
   - Visit "http://localhost/phpmyadmin" in your browser.
   - Create a database with the name "visitor_slideshow".
   - Select the newly created database, open the SQL section, insert the contents of "database.sql", and execute the query.

3. Configure Folder Access (Ubuntu Users Only):
   
   Create an uploads folder and grant the necessary permissions so that PHP can save incoming images:
   
   "sudo mkdir uploads && sudo chmod -R 777 uploads"

Running the Application

1. Open the Display Screen:
   
   On the computer connected to the Smart TV or projector, open a browser and visit:
   
   "http://localhost/visitor_slideshow/slideshow.php"
   
   Use F11 to switch the browser into fullscreen mode.

2. Access the Photo Upload Page:
   
   Ask visitors to connect to the same local Wi-Fi network as the server. They can access the upload page through the computer's local IP address or by opening:
   
   "http://localhost/visitor_slideshow/index.php"

3. Uploading and Displaying Photos:
   
   Visitors need to provide their name, choose the images they want to share, and accept the public display consent option. After submission, newly uploaded photos are automatically detected and shown on the presentation screen, with the slideshow changing images every three seconds.

Deployment Information

This application is intended to operate within a venue's local network using XAMPP. Running it locally helps provide faster photo uploads and avoids delays caused by internet connectivity. As a result, the project does not currently have a publicly accessible deployment URL.
