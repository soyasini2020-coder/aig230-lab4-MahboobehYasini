# Computer Vision – Project Proposal

## Project Proposal Form

---

**Group #:** 1

**Group Members:**
- Mahboobeh Yasini
- [Second Group Member Name]

---

**Project Title:** Object Detection for Food: Calories Counter and Meal Planning

---

**Short Description:**

This project aims to build a computer vision system that can detect and classify food items from images or real-time video frames, estimate their calorie content, and suggest basic meal plans based on the detected foods. Using a pre-trained object detection model (such as YOLOv8 or a fine-tuned model from a food dataset), the system will:

1. Accept a photo or webcam frame of a meal or individual food items.
2. Identify and localize each food item using bounding-box detection.
3. Map each detected food item to its average calorie value from a nutrition reference table.
4. Display a total calorie count for the meal shown in the image.
5. Optionally suggest a simple meal plan (breakfast / lunch / dinner) that meets a target daily calorie goal.

The two team members will divide responsibilities so that one member focuses on the detection and classification pipeline (model selection, fine-tuning, and inference) while the other focuses on the calories estimation logic, the nutrition reference database, and the meal-planning output module.

---

**References / Existing Implementations:**

1. Kawano, Y., & Yanai, K. (2014). *Automatic Expansion of a Food Image Dataset Leveraging Existing Categories with Domain Adaptation*. ECCV Workshop on Transferring and Adapting Source Knowledge in Computer Vision (TASK-CV). – A foundational paper on food image recognition using CNNs.  
   Link: https://link.springer.com/chapter/10.1007/978-3-319-16199-0_29

2. Bossard, L., Guillaumin, M., & Van Gool, L. (2014). *Food-101 – Mining Discriminative Components with Random Forests*. ECCV 2014.  
   Link: https://data.vision.ee.ethz.ch/cvl/datasets_extra/food-101/ – Widely used benchmark dataset of 101 food categories with 101,000 images.

3. Ultralytics YOLOv8 Documentation and Food Detection Example on Roboflow Universe.  
   Link (YOLOv8 docs): https://docs.ultralytics.com/  
   Link (food dataset on Roboflow): https://universe.roboflow.com/search?q=food+detection

---

## Project Timeline

| Main Component | Brief Explanation | Tentative Completion Date | Assigned To |
|---|---|---|---|
| 1. Dataset Selection & Preprocessing | Choose and download a suitable food image dataset (e.g., Food-101 or a custom Roboflow dataset). Clean, resize, and annotate images as needed. Split into training / validation / test sets. | Week 2 | Member 1 – Mahboobeh Yasini |
| 2. Model Training / Fine-Tuning | Select a base object detection model (YOLOv8 recommended). Fine-tune on the chosen food dataset. Evaluate with mAP, precision, and recall metrics. | Week 4 | Member 1 – Mahboobeh Yasini |
| 3. Calories Estimation Module | Build a nutrition reference table (food item → average calories per serving). Write logic to map detection labels to calorie values and compute a total for a given image. | Week 3 | Member 2 – [Second Member Name] |
| 4. Meal Planning Module | Implement a simple rule-based or search-based algorithm that proposes a balanced daily meal plan (breakfast, lunch, dinner) within a configurable calorie target using the detected foods. | Week 5 | Member 2 – [Second Member Name] |
| 5. Integration & Demo Application | Combine detection, calories estimation, and meal planning into a single script or simple Streamlit/Flask web app. Accept image input, display annotated output with calorie info. | Week 6 | Both Members |
| 6. Final Report & Presentation | Write the project report covering methodology, results, and lessons learned. Prepare slides and a short demo video for the class presentation. | Week 7 | Both Members |
