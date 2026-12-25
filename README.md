# 🏋️‍♂️ Smart Coach App

Project **Smart Coach** is an advanced web application (V8.5+) for workout management featuring cloud database integration, user authentication, and an AI assistant. With a Swiss Minimalist athletic design, this application provides an interactive experience for tracking and following your workout routines.

## 🌟 Key Features

* **Swiss Minimalist UI Design:** Clean, high-contrast athletic interface with full support for toggling between Dark Mode and Light Mode.

* **AI Integration:** Features a smart chat assistant powered by Gemini (`gemini-2.5-flash` with automatic model detection via `ListModels`), providing concise biomechanical and fitness advice based on the user's profile.

* **Progressive Overload & Smart Swap:** Automatic weight progression suggestions (`+2.5kg` / `+1.0kg`) and instant biomechanical exercise swapping when gym equipment is busy.

* **Streak Heatmap & 1RM Progression Chart:** Interactive 12-week local-timezone workout heatmap and real-data progression charts for Bench, Squat, Deadlift, and total session volume.

* **Multi-Program Catalog:** Includes 5 structured programs (`arnold_hybrid`, `pro_bodypart_split`, `workouts`, `sabaei_academy`, `complete_fiber_annihilation`) with persistent in-session set tracking, undo, and free exercise jumping.


* **Cloud Data Management (Cloud Sync):** Utilizes Google Apps Script (GAS) as a cloud backend for user authentication (login and signup) and profile synchronization.


* **Workout Management System:** Dynamically loads workout programs alongside dynamic navigation and advanced logic for circuit training, supersets, and automatic set counting.


* **Smart Timer:** Includes a rest timer widget equipped with audio cues and vibration feedback when rest is over, as well as dedicated timers for time-based exercises.


* **Profile & Physical Assessment:** Features an assessment form to record basic stats, absolute strength records (Squat, Deadlift, Bench Press), joint mobility tests, and lifestyle habits (diet status and sleep average).


* **PWA & 100% Offline Support:** Powered by `sw.js` (Service Worker) and `manifest.json`. Once loaded, it runs completely offline in gyms with poor reception. Can be installed directly on smartphones via GitHub Pages (`https://alinekoeerad.github.io/my-workout-app/`).



## 💻 Technologies Used

* **Front-end:** Developed with HTML5, CSS3 (utilizing custom variables, glass effects, and animations), and Vanilla JavaScript for state management and page routing.


* **Back-end:** Uses server-side functions on the Google Apps Script platform to handle POST/GET requests and store user data.


* **Artificial Intelligence:** Integrated with Google's generative AI service (Gemini API).



## 🛠️ Setup & Usage Guide

You do not need to install heavy frameworks to run this project; the setup process is straightforward:

1. **Run the App:** Host the project files on a local server or simply open the `index.html` file in your web browser.


2. **Connect AI:** To activate the smart assistant, click the settings icon (⚙️) located in the top navigation bar. Enter your Gemini **API Key** and click save (your key will be stored securely in the browser's `localStorage`).


3. **Authentication:** To access the workout programs, go to the login page and create a new account. After signing up, log in to access your dashboard.


4. **Personalize Profile:** Navigate to the "Assessment" section (📋) and fill in your physical details, personal records, and injury history. This ensures your data is saved to the cloud and effectively utilized by the AI.



## 🔒 Security Note

* User authentication and cloud sync rely on a Google Apps Script (GAS) endpoint. For production use, ensure the GAS backend issues and validates a per-session authentication `token` on all read/write endpoints (`getUserData`, `getAssessment`, `syncUserData`, `saveAssessment`) rather than trusting `phone` alone.
* Gemini API keys are stored locally in the browser and sent via the `x-goog-api-key` header; for multi-user public deployments, route Gemini requests through a server-side proxy.

## 📁 Project File Structure

* **`index.html`:** The main shell of the application, containing the navigation menu, settings modal, and the floating chat widget.


* **`style.css`:** The comprehensive stylesheet covering theme colors, animation codes (such as the card sheen effect), and responsive styles for mobile devices.


* **`script.js`:** The core logic of the system (JavaScript), including the page router, `fetch` requests to the GAS server, circuit training controller, timer management, and audio settings.


* **`manifest.json`:** The Progressive Web App (PWA) configuration file for defining icons and base colors for mobile installation.


* **`data/` folder:** The directory for storing workout programs in JSON format (e.g., `workouts.json`), which includes training days, exercise names, sets, times, and movement codes.


* **`views/` folder:** Contains various HTML components and pages (`login.html`, `assessment.html`, `profile.html`, `workout.html`) that are dynamically loaded into the main application tag.
