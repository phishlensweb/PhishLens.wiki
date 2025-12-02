**1. User Dashboard – Saved Analyses**

The dashboard shows all previously analyzed images for the logged-in user.  
Each card displays:
- Image thumbnail  
- Date analyzed  
- Source type (upload / Google Photos)  
- Gemini risk score (Low / High Risk)  
- Button to reopen detailed analysis  

**Screenshot:**  
![1-user_dashboard](https://github.com/user-attachments/assets/0c236716-c0b6-434e-985a-c4aaa48c1a5e)
---

**2. Uploading or Importing a New Image**

Users can analyze new images either by:
- Uploading a JPG/PNG file directly, or  
- Connecting their Google Photos library via OAuth 2.0  

Once the user selects an image, PhishLens automatically runs Vision + Gemini analysis.

**Screenshot:**  
![2-application_running_screenshot](https://github.com/user-attachments/assets/1f3aecb4-3686-4e40-b2cc-f9bb1a5b71c6)
---

**3. Firestore Database – Stored Records**

All analysis results are saved in Google Firestore.  
Each image document includes:
- `imageId`  
- `userId`  
- `source`  
- `createdAt` / `updatedAt`  

This enables Step 3a (skip already processed images).

**Screenshot:**  
![3-google-database](https://github.com/user-attachments/assets/27155c19-7a5c-4c44-9de0-911e29be8154)
---

**4. Vison API Results (Bounding Boxes)**

Google Cloud Vision detects the face region and returns:
- Bounding box coordinates  
- Facial landmarks  
- Confidence values  

PhishLens overlays the Vision detection directly on the image.

**Screenshot:**  
![4-GoogleVisionAPIResults](https://github.com/user-attachments/assets/81afed7d-9f08-435f-8aeb-c21beb570005)
---

5 Gemini Analysis Results (Deepfake Reasoning)

Gemini receives Vision’s facial landmark data and performs non-trivial reasoning to determine:
- A deepfake risk score (0–100)  
- Suspected manipulation type  
- Detailed reasoning  
- Recommended action  

In this example, Gemini assigns a **90% High Risk** score due to severe 3D facial landmark inconsistencies.

**Screenshot:**  
![5-GoogleGeminiAPIResults](https://github.com/user-attachments/assets/878d688e-42cd-45ba-8c0f-877c059c3b06)
---


**User2 Screentshot without Explainnation**
<img width="800" height="auto" alt="image" src="https://github.com/user-attachments/assets/c7a588c4-8509-4126-bd12-606e6d9bbb76" />
<img width="800" height="auto" alt="image" src="https://github.com/user-attachments/assets/c63713ef-cf11-418e-9710-0773e12312a6" />
<img width="800" height="auto" alt="image" src="https://github.com/user-attachments/assets/354f5381-73e6-4f33-b50a-1e2db8e10733" />

