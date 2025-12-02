# 4) Google Database – Firestore

## Part 1: Setup and Data Structure

### Setup
- **Database**: Google Cloud Firestore (NoSQL)
- **Project ID**: `phishlens-478600`
- **Library**: `@google-cloud/firestore` v7.10.0
- **Authentication**: Service account JSON via `GOOGLE_APPLICATION_CREDENTIALS`

### Initialization
```js
import { Firestore } from '@google-cloud/firestore';
const db = new Firestore({ projectId: process.env.FIRESTORE_PROJECT_ID });
```

---

## Collections

### **1. users — User authentication data**
```json
{
  "userId": "123456789",
  "email": "user@example.com",
  "name": "John Doe",
  "googleTokens": {
    "access_token": "...",
    "refresh_token": "..."
  }
}
```

### **2. images — Image metadata**
```json
{
  "imageId": "img_1701513330123",
  "userId": "user@example.com",
  "source": "upload",
  "createdAt": "2024-12-02T10:15:30.000Z"
}
```

### **3. results — Analysis results**
```json
{
  "imageId": "img_1701513330123",
  "userId": "user@example.com",
  "vision": { "facesCount": 2 },
  "gemini": { "risk": 45, "reason": "..." }
}
```

### **4. analytics_daily — Daily metrics**
Document ID format: `YYYY-MM-DD`

---

## Part 2: Operations and Queries

### Adding Data

#### **Add User (auth.js)**
```js
await colUsers().doc(user.id).set(
  { userId, email, name, googleTokens },
  { merge: true }
);
```

#### **Add Image (analyze.js)**
```js
await colImages().doc(imageId).set(
  { imageId, userId, source, createdAt },
  { merge: true }
);
```

#### **Add Result (analyze.js)**
```js
await colResults().doc(imageId).set(
  { imageId, vision, gemini, timestamp },
  { merge: true }
);
```

---

### Updating Data
All write operations use:
```js
set(data, { merge: true })
```

This means:
- Document is created if it doesn't exist  
- Only specified fields update  
- Other fields remain unchanged  

---

### Removing Data
The application does **not** delete data.  
All stored results remain in Firestore indefinitely.

---

## Queries

### **Query 1: Get document by ID**
```js
const doc = await colUsers().doc(userId).get();
const data = doc.exists ? doc.data() : null;
```

### **Query 2: Filter by field**
```js
const snap = await colUsers()
  .where("email", "==", userEmail)
  .get();
```

### **Query 3: Get all results for a user**
```js
const snap = await colResults()
  .where("userId", "==", userId)
  .get();
```

### **Query 4: Get all with ordering**
```js
const snap = await colResults()
  .orderBy("createdAt", "desc")
  .limit(50)
  .get();
```

### **Query 5: Get specific result**
```js
const doc = await colResults().doc(imageId).get();
```

---

## Operations Summary

| Operation      | Method        | Trigger              | Collection |
|----------------|--------------|----------------------|------------|
| Create User    | set(merge)   | OAuth login          | users      |
| Create Image   | set(merge)   | Upload               | images     |
| Store Result   | set(merge)   | Analysis completed   | results    |
| Get by ID      | doc().get()  | View details         | all        |
| Filter Query   | where().get()| List data            | users/results |
| Order & Limit  | orderBy()    | Paginated list       | results    |

