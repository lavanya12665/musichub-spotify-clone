# MusicHub - User Guide

## a. The problem solved by your app
Music enthusiasts often struggle to organize, track, and discover their favorite songs, artists, and metadata in one centralized location. Scattered information across different platforms makes it difficult to manage a personal catalogue of music interests, and many existing solutions are either too complex or require paid subscriptions just to view and organize metadata.

## b. How your app solves the problem

### i. What functionality does it provide?
MusicHub provides a centralized, web-based platform with the following core functionalities:
*   **Comprehensive Catalogue**: A database of artists and songs with detailed metadata (album, genre, release year, duration).
*   **Search Engine**: Instant search functionality to find specific songs or artists by name.
*   **Content Management**: Tools to easily add new artists and songs to the library.
*   **Favourites Collection**: A simple "One-Click" system to mark songs as "Liked" and view them in a dedicated playlist.
*   **Visual Interface**: A clean, Spotify-inspired dark mode interface that focuses on visual hierarchy and ease of navigation.

### ii. How does that functionality solve the problem?
*   **Centralization**: By combining browsing, searching, and managing capabilities in one app, users no longer need to switch between sources to verify music details.
*   **Personalization**: The "Favourites" feature allows users to curate their own sub-library, solving the issue of losing track of preferred tracks.
*   **Accessibility**: The simple web interface ensures that organizing music metadata is accessible without a steep learning curve or financial barrier.

## c. Detailed instructions on how to use the app

### 1. Installation & Setup
1.  **Unzip** the project file to your preferred directory.
2.  Open your **Command Prompt** or Terminal and navigate to the project folder:
    ```bash
    cd path/to/SpotifyClone
    ```
3.  **Install Dependencies**:
    ```bash
    pip install -r requirements.txt
    ```
4.  **Initialize Database** (First time only):
    ```bash
    python database.py
    ```
5.  **Run the Application**:
    ```bash
    python app.py
    ```

### 2. Basic Navigation
*   **Home**: Overview of featured artists and recent uploads.
*   **Sidebar**: Use the left sidebar to access "Search", "Songs", "Artists", and "Liked Songs".

### 3. managing Content
*   **To Add an Artist**: 
    1. Click "**Add Artist**" in the sidebar.
    2. Enter the Name, Genre, Bio, and an Image URL.
    3. Click Submit.
*   **To Add a Song**:
    1. Click "**Add Song**" in the sidebar.
    2. Enter the Title, select the Artist (from the dropdown), and fill in other details.
    3. Click Submit.

### 4. Using Favourites
*   **Like a Song**: Click the **Heart Icon** (<i class="fas fa-heart"></i>) next to any song in the "Songs" list, "Search" results, or "Song Detail" page. The heart will turn Green.
*   **View Favourites**: Click "**Liked Songs**" in the sidebar to see your collection.
*   **Unlike**: Click the Green Heart icon again to remove it from your favourites.

## d. Login details
**Note**: This prototype version of MusicHub is designed for **Open Access** demonstration. It does not currently enforce user authentication.

*   **User / Admin**: No login required.
    *   All features (Adding data, Liking songs) are accessible to all visitors without a password.
    *   For testing purposes, you act as the "Admin" with full control over the database content.
