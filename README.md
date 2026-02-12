
##  Overview
Inspired by Saudi Arabian cultural heritage represented by the **Shemagh**, the **Wear It Right Challenge** is a computer vision competition focused on **Object Detection**, combining both **Classification** and **Localization** tasks.

The goal of this challenge is to train AI models to understand visual context and spatial relationships, specifically to determine whether the shemagh is worn correctly on a person’s head.

---

## Challenge Objective
build AI models capable of:

- Detecting the presence of a **person** in an image.
- Detecting the presence of a **shemagh**.
- Localizing the **person’s head**.
- Localizing the **shemagh**.
- Verifying whether the shemagh is **placed correctly on the head**.

---

## Dataset Description

The dataset contains diverse real-world scenarios.
[Click below to explore dataset](https://www.kaggle.com/competitions/dal-shemagh-detection-challenge/data)

### Images may include:

-  A person wearing a shemagh correctly  
-  A person wearing a shemagh incorrectly  
-  A person without a shemagh  
-  A shemagh without a person  
-  Neither a person nor a shemagh  


## Task Type
- Object Detection  
- Classification  
- Localization  

---

# Expected Output

Models should output:

- Bounding box for the person
- Bounding box for the head
- Bounding box for the shemagh
- Classification label:
  - `Correct`
  - `Incorrect`
  - `Not Present`


