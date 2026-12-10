Binge List – Android Movie Discovery & Watchlist App

Discover movies. Save your favourites. Build your watchlist.

Project Overview

Binge List is an Android movie discovery and watchlist application developed as part of the OPSC6312 Portfolio of Evidence (POE). The application allows users to discover movies, search by title or genre, explore new releases, and organise movies into personal watchlists and favourites.

The project focuses on delivering a user-friendly mobile experience while demonstrating practical skills in Android application development, REST API integration, database connectivity, user interface design, and collaborative software development.

Application Features
User Authentication: Allows users to register and log in to access the application.
Movie Discovery: Explore movies using external movie APIs.
Search Functionality: Search for movies by title.
Genre Filtering: Browse movies based on different genres.
Watchlist Management: Add and manage movies users intend to watch.
Favourites: Save and manage movies in a personal favourites collection.
New This Week: Discover recently released and trending movies.
Settings: Manage application preferences.
Bottom Navigation: Navigate between Discover, Watchlist, Favorites, and Settings.
API Integration: Retrieve movie information through REST API requests.
Loading and Error Handling: Provide feedback during API operations and when errors occur.
Technologies and Tools
Technology	Purpose
Kotlin	Android application development
Android Studio	Development environment
XML	User interface layouts
ViewBinding	Accessing and managing UI components
RecyclerView	Displaying movie and genre lists
Retrofit	REST API communication
Material Components	Android user interface components
ConstraintLayout	Responsive screen layouts
NestedScrollView	Scrollable user interfaces
SQL / Firebase	Database technologies
API Integration

Binge List integrates external movie APIs to retrieve movie information and support its discovery and browsing functionality.

The APIs used include:

The Movie Database (TMDB)
OMDb API

These services provide movie-related information used to populate the application's discovery and browsing interfaces.

Database and Backend

The application incorporates backend and database connectivity to support user-related functionality and movie management.

Database technologies used in the project include:

SQL
Firebase
Development Team

The application was developed collaboratively by Group 17 as part of the OPSC6312 Portfolio of Evidence.

Student Number	Team Member	Contribution
ST10441936	Sibongile Zandile Nhlapo	Sign Up Screen
ST10447508	Natasha Mvundlela	Watchlist Screen
ST10349188	Molebogeng Eddiemon Thupi	Settings Screen
ST10445772	Ronewa Nemubvumoni	Testing and User Interface Design
ST10440580	Tshepang Ramohapi	API Integration, Favorites and Discover Screens
Testing

The application was tested throughout development to evaluate its functionality, usability, and interface behaviour.

Testing focused on the following areas:

User registration and login functionality.
Movie search functionality.
Movie discovery and genre filtering.
Adding movies to the watchlist.
Adding and managing favourite movies.
Navigation between application screens.
API connectivity and response handling.
Loading indicators, error messages, and status feedback.
User interface consistency and usability.
Getting Started

Follow the instructions below to set up and run the project locally.

Prerequisites

Before running the application, ensure that you have:

Android Studio installed.
Android SDK configured.
Kotlin support enabled.
An Android emulator or physical Android device.
An active internet connection.
The required API credentials.
Installation

1. Clone the repository

bash
git clone YOUR_GITHUB_REPOSITORY_URL


2. Open the project

Launch Android Studio and open the cloned Binge List project.

3. Synchronise Gradle

Allow Android Studio to download the required dependencies and synchronise the Gradle project.

4. Configure API credentials

Add the required API configuration and credentials to your local project configuration.

Do not upload private API keys, passwords, or other sensitive credentials to the public GitHub repository.

5. Configure the backend

Ensure that the hosted API and database services are accessible and correctly configured.

6. Run the application

Select an Android emulator or connect a physical Android device. Build and run the application using Android Studio.

User Interface

Binge List was designed with simplicity, accessibility, and usability in mind. The interface provides a consistent visual experience that makes movie discovery and watchlist management straightforward.

The application includes:

A clean and visually appealing interface.
Movie cards for displaying movie information.
Rounded genre filter chips.
A search bar for discovering movies.
Consistent application colours and typography.
Bottom navigation with icons and labels.
Responsive screen layouts.
Clear loading and error feedback.
Application Screenshots

Screenshots of the application can be added below to demonstrate the implemented user interface and functionality.

Suggested screenshots:

Discover Screen
Watchlist Screen
Favorites Screen
Settings Screen
Sign Up Screen
Development Changelog
Version 1.0
Added
User registration and login functionality.
Discover screen and application branding.
Movie search functionality.
New This Week movie section.
Genre filtering functionality.
Watchlist management.
Favorites functionality.
Settings screen.
Bottom navigation.
Movie RecyclerViews.
REST API integration.
Hosted database connectivity.
Loading indicators and error messages.
Updated
Discover screen layout and styling.
Application colours and backgrounds.
Search bar appearance.
Movie cards and featured movie section.
Genre chips with rounded styling.
Bottom navigation icons and labels.
Screen spacing, typography, and rounded corners.
API loading and error states.
AI Tool Usage

ChatGPT was used as an AI-assisted development tool during the development of Binge List.

AI assistance was used for:

Improving and structuring Android XML layouts.
Troubleshooting Android layout and rendering errors.
Diagnosing InvocationTargetException errors.
Investigating font resource errors.

All AI-generated suggestions were reviewed, adapted, and integrated by the development team. AI tools supported the development process but did not replace the team's responsibility for understanding, implementing, and testing the application's functionality.

Academic Information
Category	Details
Module	OPSC6312
Assessment	Portfolio of Evidence (POE)
Assessment Component	Formative 02 – Part 02
Group	Group 17
Project Name	Binge List
Platform	Android
Project Purpose

Binge List was developed to demonstrate practical skills in Android application development, user interface design, REST API integration, database connectivity, problem-solving, and teamwork.

The project provided an opportunity to apply theoretical knowledge to a functional mobile application while gaining practical experience in collaborative software development.

Project: Binge List
Platform: Android
Development Environment: Android Studio
Programming Language: Kotlin
