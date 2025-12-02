**How we created our Google database**

For our project we used Google Firestore because it is easy to connect with a Node.js backend and works well with JSON data. Our teammate created the Firestore database inside our Google Cloud project, and we added a collection to store all of the analysis results from our app.

Each time the user analyzes a photo, we save one document in this collection. The document includes the image information, the Google Vision output, the Gemini explanation, and a timestamp. This lets us keep a history of all past analyses.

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