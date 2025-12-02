# 3) Demonstration of Application Working

This section demonstrates the complete PhishLens workflow for two different users, including 
photo retrieval, Google Vision API processing, Google Gemini reasoning, Firestore storage, 
and the behavior when new images are added.

---

## 3.1 User 1 – Full Demonstration

### 3.1.1 User 1 Login and Photo Retrieval
User 1 logs into the application using Google Photos or Pinterest OAuth.  
The dashboard displays the images available for analysis.

**Screenshot:**  
![User1 Dashboard](images/user1_dashboard.png)

---

### 3.1.2 Vision API Results (User 1)
Google Vision API processes User 1's selected images, returning:
- Face bounding boxes  
- Facial landmarks  
- Detection confidence  
- Optional OCR and Web Entities  

**Screenshot:**  
![User1 Vision](images/user1_vision.png)

---

### 3.1.3 Gemini API Results (User 1)
Gemini receives Vision results and provides:
- Risk score (0–100)  
- Suspected manipulation types  
- Natural-language explanation  
- Recommended action (Ignore / Review / Flag)

**Screenshot:**  
![User1 Gemini](images/user1_gemini.png)

---

### 3.1.4 Firestore Storage for User 1
The complete processed result is stored in Firestore as a structured record containing:
- User ID  
- Photo URL  
- Vision API output  
- Gemini reasoning output  
- Timestamps  

**Screenshot:**  
![User1 Firestore](images/user1_firestore.png)

---

### 3.1.5 Adding a New Image for User 1
When User 1 adds a new image to their Social Network X account, PhishLens detects it as *new* (Step 3a) and triggers full processing.

**Before Adding Image:**  
![User1 Before](images/user1_before.png)

**After Adding Image:**  
![User1 After](images/user1_after.png)

---

## 3.2 User 2 – Full Demonstration

### 3.2.1 User 2 Login and Photo Retrieval
User 2 logs in with a separate account.  
A different set of personal images is retrieved and displayed.

**Screenshot:**  
![User2 Dashboard](images/user2_dashboard.png)

---

### 3.2.2 Vision API Results (User 2)
Vision API detects facial and contextual features in User 2’s photos.

**Screenshot:**  
![User2 Vision](images/user2_vision.png)

---

### 3.2.3 Gemini API Results (User 2)
Gemini generates explanations and risk evaluations for User 2's images.

**Screenshot:**  
![User2 Gemini](images/user2_gemini.png)

---

### 3.2.4 Firestore Storage for User 2
User 2's processed records are saved separately in Firestore.

**Screenshot:**  
![User2 Firestore](images/user2_firestore.png)

---

## 3.3 Summary of System Behavior
Across both users, the system correctly:
- Retrieves distinct photos per user  
- Skips already-processed images (Step 3a)  
- Runs Vision + Gemini + Storage pipeline for new images  
- Displays updated results immediately in the React SPA  

This demonstrates correct implementation of all required stages of Project 2.
