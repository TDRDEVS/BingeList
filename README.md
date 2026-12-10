=# Binge List – Android Movie Discovery & Watchlist Application

**Discover Movies. Save Your Favourites. Build Your Watchlist.**

## 1. Project Overview

Binge List is an Android-based movie discovery and watchlist application developed as part of the **OPSC6312 Portfolio of Evidence (POE)**. The application provides users with a convenient platform to discover movies, search by title, explore different genres, view recent releases, and organise movies into personalised watchlists and favourites.

The project aims to deliver an intuitive and user-friendly mobile experience while demonstrating practical competencies in Android application development, REST API integration, database connectivity, user interface design, software testing, and collaborative development.

## 2. Application Features

Binge List incorporates several features designed to improve the movie discovery and management experience.

- **User Authentication:** Enables users to register and log in to access the application.
- **Movie Discovery:** Allows users to explore movies using external movie APIs.
- **Search Functionality:** Enables users to search for movies by title.
- **Genre Filtering:** Provides the ability to browse movies according to different genres.
- **Watchlist Management:** Allows users to save and manage movies they intend to watch.
- **Favourites:** Enables users to maintain a personalised collection of favourite movies.
- **New This Week:** Highlights recently released and trending movies.
- **Settings:** Provides access to application preferences and settings.
- **Bottom Navigation:** Offers convenient navigation between Discover, Watchlist, Favorites, and Settings.
- **REST API Integration:** Retrieves movie information from external movie services.
- **Loading and Error Handling:** Provides appropriate feedback during API requests and when errors occur.

## 3. Technologies and Development Tools

The application was developed using the following technologies and tools:

| Technology | Purpose |
|---|---|
| Kotlin | Primary programming language for Android development |
| Android Studio | Integrated development environment (IDE) |
| XML | Designing application layouts and user interfaces |
| ViewBinding | Accessing and managing UI components |
| RecyclerView | Displaying movie and genre collections |
| Retrofit | Handling REST API communication |
| Material Components | Implementing modern Android UI elements |
| ConstraintLayout | Creating responsive screen layouts |
| NestedScrollView | Supporting vertically scrollable interfaces |
| SQL / Firebase | Database and backend technologies |

## 4. API Integration

Binge List integrates external movie APIs to retrieve and display movie-related information.

The project incorporates the following services:

- **The Movie Database (TMDB):** Provides movie information and data to support discovery and browsing functionality.
- **OMDb API:** Provides additional movie-related information through REST API requests.

These services support the application's movie discovery experience by supplying the information required to populate relevant screens and movie listings.

## 5. Database and Backend

The application incorporates database and backend connectivity to support user-related functionality and movie management.

The database technologies used in the project include:

- SQL
- Firebase

These technologies form part of the application's data management and backend implementation.

## 6. Development Team

Binge List was collaboratively developed by **Group 17** as part of the OPSC6312 Portfolio of Evidence.

| Student Number | Team Member | Contribution |
|---|---|---|
| ST10441936 | Sibongile Zandile Nhlapo | Sign Up Screen |
| ST10447508 | Natasha Mvundlela | Watchlist Screen |
| ST10349188 | Molebogeng Eddiemon Thupi | Settings Screen |
| ST10445772 | Ronewa Nemubvumoni | Testing and User Interface Design |
| ST10440580 | Tshepang Ramohapi | API Integration, Favorites and Discover Screens |

Each team member contributed to the development process through their assigned responsibilities, supporting the successful implementation of the application.

## 7. Testing

Testing was conducted throughout the development process to evaluate the application's functionality, usability, reliability, and interface behaviour.

The following areas were included in the testing process:

- User registration and login functionality.
- Movie search functionality.
- Movie discovery and genre filtering.
- Adding and managing movies in the watchlist.
- Adding and managing favourite movies.
- Navigation between application screens.
- API connectivity and response handling.
- Loading indicators and error messages.
- User interface consistency and usability.

Testing helped identify issues, evaluate implemented features, and improve the overall application experience.

## 8. Getting Started

Follow the instructions below to download, configure, and run the Binge List application locally.

### 8.1 Prerequisites

Ensure that the following requirements are met before setting up the project:

- Android Studio installed and configured.
- Android SDK installed.
- Kotlin support enabled.
- An Android emulator or physical Android device.
- An active internet connection.
- Required API credentials.
- Access to the necessary backend and database services.

### 8.2 Installation and Setup

**Step 1: Clone the repository**

Open a terminal and execute the following command:

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

**Step 2: Open the project**

Launch Android Studio and open the cloned Binge List project.

**Step 3: Synchronise Gradle**

Allow Android Studio to download the required dependencies and complete the Gradle synchronisation process.

**Step 4: Configure API credentials**

Add the required API configuration and credentials to the appropriate local project configuration files.

**Important:** Do not commit private API keys, passwords, or other sensitive credentials to the public GitHub repository.

**Step 5: Configure the backend**

Ensure that the required API services, hosted database, and backend components are accessible and correctly configured.

**Step 6: Build and run the application**

Select an Android emulator or connect a physical Android device. Build and run the application through Android Studio.

## 9. User Interface and Design

Binge List was designed with a focus on simplicity, accessibility, consistency, and ease of use.

The application's interface aims to provide a seamless experience for discovering movies and managing personal collections.

Key user interface elements include:

- A clean and visually consistent application design.
- Movie cards displaying relevant movie information.
- Rounded genre filter chips.
- An accessible movie search bar.
- Consistent application colours and typography.
- Bottom navigation with clearly identifiable icons and labels.
- Responsive layouts for different screen sizes.
- Loading indicators and informative error messages.

## 10. Application Screenshots

Screenshots can be included in this section to demonstrate the application's implemented functionality and visual design.

The recommended screenshots are:

1. **Discover Screen:** Displays movie recommendations, featured content, search functionality, and genre filters.
2. **Watchlist Screen:** Demonstrates the organisation and management of saved movies.
3. **Favorites Screen:** Displays movies added to the user's favourites collection.
4. **Settings Screen:** Shows the available application settings and preferences.
5. **Sign Up Screen:** Demonstrates the user registration interface.

Screenshots should be captured from the running application to provide an accurate representation of the implemented design.

## 11. Development Changelog

### Version 1.0

**Features Added**

- User registration and login functionality.
- Discover screen and application branding.
- Movie search functionality.
- New This Week movie section.
- Genre filtering functionality.
- Watchlist management.
- Favourites functionality.
- Settings screen.
- Bottom navigation.
- Movie RecyclerViews.
- REST API integration.
- Hosted database connectivity.
- Loading indicators and error handling.

**Improvements and Updates**

- Refined Discover screen layout and styling.
- Updated application colours and backgrounds.
- Improved search bar appearance.
- Enhanced movie cards and featured movie sections.
- Implemented rounded genre filter chips.
- Updated bottom navigation icons and labels.
- Improved screen spacing, typography, and rounded corners.
- Refined API loading states and error feedback.

## 12. AI Tool Usage and Acknowledgement

ChatGPT was used as an AI-assisted development tool during the development of Binge List.

AI assistance was utilised in the following areas:

- Improving and structuring Android XML layouts.
- Troubleshooting Android layout and rendering issues.
- Diagnosing InvocationTargetException errors.
- Investigating font resource errors.

All AI-generated suggestions were reviewed, evaluated, and adapted by the development team before being incorporated into the project.

AI tools served as supplementary development resources and did not replace the team's responsibility for understanding, implementing, validating, and testing the application's functionality.

## 13. Academic Information

| Category | Details |
|---|---|
| Module | OPSC6312 |
| Assessment | Portfolio of Evidence (POE) |
| Assessment Component | Formative 02 – Part 02 |
| Group | Group 17 |
| Project Name | Binge List |
| Platform | Android |

## 14. Project Objectives and Outcomes

Binge List was developed to demonstrate the practical application of software development principles and Android programming concepts.

The project provided the team with an opportunity to:

- Develop a functional Android mobile application using Kotlin.
- Design and implement user-friendly interfaces using XML.
- Integrate external REST APIs to retrieve movie information.
- Apply database and backend connectivity concepts.
- Implement movie search, filtering, and collection management functionality.
- Identify and resolve technical challenges through testing and debugging.
- Strengthen teamwork, communication, and collaborative software development skills.

Through this project, the team gained practical experience in translating theoretical knowledge into a functional mobile application while developing essential technical and professional competencies.

---

**Project Name:** Binge List  
**Platform:** Android  
**Programming Language:** Kotlin  
**Development Environment:** Android Studio  
**Module:** OPSC6312  
**Development Team:** Group 17
