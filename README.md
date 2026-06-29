# High-Fidelity Instagram Replica

A premium, interactive, and responsive single-page web application (SPA) replica of Instagram built from scratch using **HTML5**, **Vanilla CSS (with CSS Variables)**, and **Vanilla JavaScript**. 

This replica showcases high-fidelity styling matching Instagram's exact design language, supporting desktop and mobile views, a full dark/light theme engine, and a complete mock data ecosystem that persists user actions (likes, bookmarks, comments, new posts, profile updates, and messages) inside browser `localStorage`.

---

## 🚀 How to Run

1. **Launch Directly**: 
   - Double-click the `launch.bat` file in the root directory. This will instantly launch the replica in your default web browser.
   - Alternatively, open `index.html` directly in any modern browser (Chrome, Edge, Firefox, Safari).
2. **Launch with Local Server (Optional)**:
   - If you have Python installed, run: `python -m http.server 8080` and go to `http://localhost:8080`.
   - If you have Node.js installed, run: `npx http-server` or `npx serve` and open the local port.

---

## 🎨 Core Design & Themes

We established a flexible CSS custom properties token system to manage colors, padding, borders, shadows, and animations. The application supports a dark mode that matches Instagram's exact hex values.

- **Theme Variable Tokens**: Built dynamically using a `body.dark-mode` class in `style.css`.
- **Fonts**: Uses Google Fonts (`Outfit` for UI readability, `Playball` for the retro italic logo lettering).
- **Responsive Navigation**: 
  - **Desktop/Tablet**: Left Sidebar Navigation with smooth scaling and collapse triggers.
  - **Mobile**: Sticky Top Header and Bottom Navigation Bar.

---

## ✨ Featured Interactions

### 1. Actual Firebase Authentication & Account Sign Up
- Styled identically to the real Instagram login portal.
- Supports switching between **Log In** and **Sign Up** panels.
- Users can register using their actual Email, Full Name, Username, and Password, creating accounts in **Firebase Auth** and profiles in **Cloud Firestore**.
- Users can log in with either their **Email** or their unique **Username** (resolved dynamically via Firestore lookup).
- Features a **rotating phone screenshot slideshow** that shifts screenshots smoothly.

### 2. Stories Tray & Immersive Player
- Stories tray at the top of the Home Feed displays user avatars wrapped in the Instagram color gradient ring.
- Clicking any active story opens a **full-screen Story Viewer**:
  - Automatically loads and cycles stories using top progress bars with custom linear transitions.
  - Supports manual controls: keyboard arrow keys, left/right mouse clicks, or tapping the left/right screen zones to skip forward or backward.
  - Updates story viewed status (avatar ring shifts to gray).

### 3. Interactive Main Feed
- Rendered using custom posts containing double-tap listeners.
- **Double-Tapping/Clicking** any post image spawns a scaling red heart overlay and increments the like count instantly.
- Users can post live comments under any post. Text inputs activate "Post" submit buttons dynamically.
- Bookmarking a post immediately updates the status and places the post in your **Saved Tab** in the Profile section.

### 4. Search & Explore Grid
- Renders posts in a responsive 3-column square grid showing overlays with like and comment counts upon hover.
- Includes a live search filter. Typing in the search input instantly filters posts matching usernames, locations, or captions.

### 5. Immersive Reels View
- A vertical reel scroller that mimics the vertical snap-scrolling interface.
- Includes active audio disks that rotate dynamically.
- Action sidebar overlays allow liking reels, which increments and animates the like status.

### 6. Fully Functional Direct Messages (Chatbot)
- Select from three active users with active status dots, custom avatars, and chat histories.
- Compose and send live messages that append instantly to the conversation bubble container.
- Sending a message triggers an **AI typing indicator simulation** (`...` bouncing animation) followed by a **personalized response** matching each contact's unique personality.

### 7. Profile Workspace & Settings Wizard
- Renders user stats (Post count, Followers, Following) and handles custom tabs (**Posts**, **Saved**, **Tagged**).
- **Edit Profile**: Open the settings panel to change your Name, Username, Bio description, Website, and Profile photo URL.
- **Followers & Following Modals**: View lists of followers, remove followers, or unfollow/follow users dynamically.

### 8. Firebase Cloud Firestore & Real-Time Sync
- **Cloud Database**: Persists posts, comments, likes, notifications, and profile details to the cloud.
- **Real-Time Feed Updates**: Listeners instantly push updates (likes, double-taps, comments) to all logged-in devices.
- **Multi-User Profiles**: Clicking on any username loads their actual profile details, posts, and follow state from Firestore.
- **Live DM Chat Sync**: Message histories and chatbot responses are synced in real-time inside the `chats` collection.

---

## 📂 File Architecture

- **`index.html`**: Structured semantic markup containing page sections (feed, explore, reels, messages, profile) and pop-up modal containers.
- **`style.css`**: Styling rules, CSS themes, responsiveness media queries, custom scrollbars, animations, and keyframes.
- **`app.js`**: Database initialization, state manager, routes controller, timer trackers, chatbot response simulator, and `localStorage` synchronization.
- **`launch.bat`**: Startup script to open the application in one click.

# instagram-clone
