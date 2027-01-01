<h1 align="center">Hi, I'm Zaheer 👋</h1>

<p align="center">
  3rd-year B.Tech CSE (AI/ML) student at <b>SRM University AP</b>, building machine-learning systems that actually run live.
</p>

<p align="center">
  📧 <a href="mailto:mohammadzaheerwork6@gmail.com">mohammadzaheerwork6@gmail.com</a>
</p>

## Featured projects

### 👁️ [Argus: real-time payment fraud detection](https://github.com/iamZaheer01/argus)

Scores every payment as it happens, explains each decision, and checks itself when the truth arrives.

- **96.1%** of fraud caught at **65%** alert precision (hand-written rules: 50.1% at 18.7%)
- **p99 33 ms** per payment end to end
- Conformal error guarantees, SHAP reason codes, live drift monitoring
- **[Try the live demo](https://argus-fraud.vercel.app)**: launch an attack and watch it get caught

[![Argus](https://github.com/iamZaheer01/argus/raw/main/docs/img/banner.png)](https://github.com/iamZaheer01/argus)

### 🌊 [Undertow: how much of a laundering ring do you see?](https://github.com/iamZaheer01/undertow)

Groups suspicious accounts into cases, picks the 50 an investigator should open each day, then shows what each one missed.

- The most complete case for each ring shows **37.3%** of its accounts on average (hand-written red flags: 14.9%)
- Tested once on **28.8 million** payments it had never seen. The data is synthetic
- What it still misses: 208 of the 366 rings were never touched
- **[Try the live site](https://iamzaheer01.github.io/undertow/)**: judge five cases, laundering or ordinary?

[![Undertow: a map of one laundering case, with dashed lines to the 13 accounts it missed](images/undertow.png)](https://github.com/iamZaheer01/undertow)

### 🌾 [Mirage: when the harvest fails, does drought insurance pay?](https://github.com/iamZaheer01/mirage)

Checks a typical rainfall insurance contract against 39,217 real harvests in 24 African countries, using satellite-based rainfall maps.

- It would have paid nothing in **3,884 of 5,903** crop failures, about two in three (paying in random years would miss 80%)
- Half the countries were kept hidden for one final test. There it missed **62%**
- A satellite plant-health idea looked like a big win, then failed on the hidden countries. Published as it came out
- **[Explore the live map](https://iamzaheer01.github.io/mirage/)**: pick any region and year, and see if the insurance would have paid

[![Mirage: a map of Africa in 2011 showing where crops failed and where the insurance paid nothing](images/mirage.png)](https://github.com/iamZaheer01/mirage)

### 🫀 [Ironheart: is a drop in heart function real?](https://github.com/iamZaheer01/ironheart)

Compares two heart ultrasounds of the same patient and answers **drop**, **no drop** or **can't tell**, with a cap on how often it is wrong.

- In simulation, wrongly clears **4** of 100 patients with a big fall in heart function (simple 10-point rule: 39)
- The trade-off: about half of patients get "can't tell" instead of a guess
- Early research. The AI it relies on was tested on **500 real patients**; Ironheart itself still needs patients scanned twice

<a href="https://github.com/iamZaheer01/ironheart">
<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="https://github.com/iamZaheer01/ironheart/raw/main/images/banner-still.webp">
  <img src="https://github.com/iamZaheer01/ironheart/raw/main/images/banner.webp" width="100%" alt="Ironheart: a beating heart on ultrasound, next to a wave showing how full its main chamber is">
</picture>
</a>

### 🧠 [Blindspot: what could the AI have missed?](https://github.com/iamZaheer01/blindspot)

Plants made-up bleeds of known sizes into a brain scan an AI called clear, to find the smallest one it would reliably have caught.

- Tested with a published AI on **211 real CT scans**
- Planted bleeds pointed to a weak spot along the skull: **91 of 257** needed more than 5 ml or were never caught, against 3 of 479 inside the brain
- Then I checked that on **155 real bleeds**, and my prediction failed: 3 of 36 missed along the skull, 10 of 90 inside the brain. The result is published as it came out
- Early research, not a medical device

<a href="https://github.com/iamZaheer01/blindspot">
<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="https://github.com/iamZaheer01/blindspot/raw/main/images/banner-still.webp">
  <img src="https://github.com/iamZaheer01/blindspot/raw/main/images/banner.webp" width="100%" alt="Blindspot: two drawn brain scans with a growing planted bleed. The AI notices the deep one early and the one along the skull late">
</picture>
</a>

## More projects

### 🛒 [SmartCart: customer segmentation](https://github.com/iamZaheer01/SmartCart-Customer-Segmentation)

Groups 2,240 e-commerce customers by how they buy, so marketing can treat each group differently.

- Found three segments: Premium Shoppers are **29%** of customers but **59%** of spend
- Flags **239** premium customers who have gone quiet, worth **24%** of all spend, as a win-back list
- Compared K-Means with three other clustering algorithms, and checked the segments hold up when the data is resampled

| Project | What it does | Result |
|---|---|---|
| 🔍 [Squint](https://github.com/iamZaheer01/squint) | Recognises what's in tiny 32×32 pictures, using a CNN in PyTorch | 78.9% test accuracy, with the overfitting gap cut from 20 points to 4 |
| 🔥 [Twinfire](https://github.com/iamZaheer01/twinfire) | Two small neural networks in PyTorch: one names date fruits, the other predicts power plant output | 94.4% test accuracy on 7 fruit types; R² 0.933 on power output |
| 🩺 [NovaGen](https://github.com/iamZaheer01/NovaGen-Health-Risk-Classifier) | Classifies health risk from lifestyle data, comparing five models | Tuned Random Forest: 93.9% test accuracy, 0.985 ROC-AUC |
| 🛍️ [ShopSmart](https://github.com/iamZaheer01/ShopSmart-Purchase-Intent-Predictor) | Predicts which online shoppers will buy, using a decision tree | Catches 83% of buyers at 50% precision |
| 🏦 [RiskRadar](https://github.com/iamZaheer01/RiskRadar) | Screens loan applications, comparing three models | Logistic Regression: 88% accuracy, 0.81 F1 |
| 📏 [Plumbline](https://github.com/iamZaheer01/plumbline) | Linear regression from scratch in NumPy and SciPy | Matches certified NIST answers to 8+ digits |
| 🎟️ [Eventra](https://github.com/iamZaheer01/Eventra) (group project) | Event registration in JavaFX and MySQL, with waitlists and ticket check-in | [Live site](https://eventra-five-nu.vercel.app/) |

## Tech

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?logo=numpy&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white)
![LightGBM](https://img.shields.io/badge/LightGBM-2b6cb0)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Java](https://img.shields.io/badge/Java-E76F00?logo=openjdk&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)
