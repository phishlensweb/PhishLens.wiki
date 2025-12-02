**How we created our Google database**

We use Google Firestore to store user images and analysis results. Our database has three main collections: images, results, and users. When a user uploads or selects a photo, the backend creates a new document in the images collection with fields such as the image ID, user ID, source, and timestamps. After the image is processed using Google Vision and Gemini, the final analysis is saved as a new document in the results collection. We do not update or delete old records; each analysis is stored separately and later retrieved by the frontend when showing the user's history.

**How data is added, updated, removed, and queried**

Adding Data

When a user analyzes an image:

* Vision results are generated.

* Gemini reasoning results are generated.

* Both sets of results are combined into one object.

* A new Firestore document is created under the analysisResults collection.

Our app does not update or delete any entries—each analysis is simply stored as a separate record

**Querying Data**

* Fetching all results for the logged-in user

* Fetching a specific analysis result by document ID

* Aggregating data for analytics

These records are then displayed on the user dashboard through the frontend.