Our team used GitHub mainly to store the final code, so the repository shows only a small number of commits. Most development was done locally and shared internally.
For the same reason, we did not use the GitHub Issue Board, and it remains empty.

<img width="800" height="auto" alt="image" src="https://github.com/user-attachments/assets/f4e98cf9-9c8b-4b11-a285-8d37a7a9bedb" />

<img width="800" height="auto" alt="image" src="https://github.com/user-attachments/assets/f74a1fae-48cf-4b5e-b36c-c4438b8daf75" />

<img width="800" height="auto" alt="image" src="https://github.com/user-attachments/assets/50db8fb8-d241-4b80-9cd9-582f04ca803c" />

<img width="800" height="auto" alt="image" src="https://github.com/user-attachments/assets/f9019812-fe86-4fd0-8087-104af59d826e" />

<img width="800" height="auto" alt="image" src="https://github.com/user-attachments/assets/212b3170-a2e7-4286-afc2-17eebad9ad5b" />

<img width="800" height="auto" alt="image" src="https://github.com/user-attachments/assets/6cfd7cd7-5f8d-4887-b804-1ce9cb5034ca" />


**Backend (Node.js + Express)**

Only the core files that implement the main logic:

server.js – Starts the Express server and loads all routes.

routes/auth.js – Handles Google OAuth login and callback.

routes/photos.js – Retrieves the user’s Google Photos (metadata + image bytes).

routes/analyze.js – Core pipeline: Vision API → Gemini → save results to Firestore.

services/vision.js – Sends the image to Google Vision API and returns features.

services/gemini.js – Sends Vision features to Gemini and generates risk scoring + explanation.

services/firestore.js – Stores and retrieves analysis results in Firestore.

**Frontend (Vite + React)**

src/main.tsx – React application entry point.

src/App.tsx – Defines routing and high-level layout.

src/pages/Auth.tsx – Starts Google OAuth login flow.

src/pages/Upload.tsx – Allows user to upload/select photos for analysis.

src/pages/Analysis.tsx – Displays Vision + Gemini results.

src/pages/Dashboard.tsx – Shows history of past results.
