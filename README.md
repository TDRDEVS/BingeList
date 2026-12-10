Binge List – Android Movie Discovery & Watchlist App

Discover movies. Save your favourites. Build your watchlist.

Binge List is an Android movie discovery and watchlist application developed as part of the OPSC6312 Portfolio of Evidence (POE). The application allows users to discover movies, search by title or genre, explore new releases, and organise movies into personal watchlists and favourites.

The project focuses on creating a user-friendly mobile experience while demonstrating practical Android development, REST API integration, database connectivity, and collaborative software development.

Application Features
User Authentication: Register and log in to access the application.
Movie Discovery: Explore movies using external movie APIs.
Search Functionality: Search for movies by title.
Genre Filtering: Browse movies based on different genres.
Watchlist: Add and manage movies you intend to watch.
Favourites: Save movies to a personal favourites collection.
New This Week: Discover recently released and trending movies.
Settings: Manage application preferences.
Bottom Navigation: Easily navigate between Discover, Watchlist, Favorites, and Settings.
API Integration: Retrieve movie information through REST API requests.
Loading and Error States: Display feedback during API operations and when errors occur.
🛠️ Technologies & Tools
Technology	Purpose
Kotlin	Android application development
Android Studio	Development environment
XML	User interface layouts
ViewBinding	Accessing UI components
RecyclerView	Displaying movie and genre lists
Retrofit	REST API communication
Material Components	Android UI components
ConstraintLayout	Responsive screen layouts
NestedScrollView	Scrollable interfaces
SQL / Firebase	Database technologies
API Integration

Binge List uses external movie APIs to retrieve movie information and support its discovery features.

The APIs used include:

The Movie Database (TMDB)
OMDb API

These services provide movie-related information used to populate the application's discovery and browsing interfaces.

Database & Backend

The application incorporates backend and database connectivity to support user-related functionality and movie management.

Database technologies used in the project include:

SQL
Firebase
Group 17 – Development Team

This application was developed collaboratively by Group 17.

Student Number	Team Member	Contribution
ST10441936	Sibongile Zandile Nhlapo	Sign Up Screen
ST10447508	Natasha Mvundlela	Watchlist Screen
ST10349188	Molebogeng Eddiemon Thupi	Settings Screen
ST10445772	Ronewa Nemubvumoni	Testing and User Interface Design
ST10440580	Tshepang Ramohapi	API Integration, Favorites and Discover Screens
Testing

The application was tested during development to evaluate its functionality, usability, and interface behaviour.

Testing focused on:

User registration and login.
Movie search functionality.
Movie discovery and genre filtering.
Adding movies to the watchlist.
Adding and managing favourite movies.
Navigation between application screens.
API connectivity and response handling.
Loading, error, and status messages.
User interface consistency and usability.
Getting Started

Follow these steps to run the project locally.

Prerequisites
Android Studio
Android SDK
Kotlin support
Android emulator or physical Android device
Internet connection
Required API credentials
Installation

1. Clone the repository

bash
git clone YOUR_GITHUB_REPOSITORY_URL


2. Open the project

Open Android Studio and select the cloned Binge List project.

3. Sync Gradle

Allow Android Studio to download the required dependencies and synchronise the project.

4. Configure API credentials

Add the required API configuration and credentials to your local project configuration.

Do not upload private API keys, passwords, or other sensitive credentials to GitHub.

5. Configure the backend

Ensure that the hosted API and database services are accessible and properly configured.

6. Run the application

Select an Android emulator or connect a physical Android device, then click Run in Android Studio.

User Interface

Binge List was designed with simplicity and usability in mind.

The application features:

A clean and visually appealing interface.
Movie cards for browsing content.
Rounded genre filter chips.
A styled search bar.
Consistent colours and typography.
Bottom navigation with icons and labels.
Responsive layouts for a better mobile experience.

Application screenshots can be added here.

Development Changelog
Version 1.0

Added

User registration and login.
Discover screen and application branding.
Movie search functionality.
New This Week movie section.
Genre filtering.
Watchlist functionality.
Favorites functionality.
Settings screen.
Bottom navigation.
Movie RecyclerViews.
REST API integration.
Hosted database connectivity.
Loading and error messages.

Updated

Discover screen layout and styling.
Application colours and backgrounds.
Search bar appearance.
Movie cards and featured movie section.
Genre chips with rounded styling.
Bottom navigation icons and labels.
Screen spacing, typography, and rounded corners.
API loading and error states.
🤖 AI Tool Usage

ChatGPT was used as an AI-assisted development tool during the development of Binge List.

AI assistance included:

Improving and structuring Android XML layouts.
Troubleshooting Android layout and rendering errors.
Diagnosing InvocationTargetException errors.
Investigating font resource errors.

All AI-generated suggestions were reviewed, adapted, and integrated by the development team. AI tools supported the development process but did not replace the team's responsibility for understanding, implementing, and testing the application.

Academic Project

Module: OPSC6312

Assessment: Portfolio of Evidence (POE) – Formative 02 Part 02

Group: 17

Project: Binge List

Platform: Android



Binge List was developed to demonstrate practical skills in Android application development, user interface design, API integration, database connectivity, problem-solving, and teamwork.

The project provided an opportunity to apply theoretical knowledge to a functional mobile application while gaining experience in collaborative software development.

⭐ If you find this project interesting, feel free to explore the repository and its implementation.
