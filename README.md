# ai201-project3-takemeter
CodePath AI 201 class - Week 3 project
TakeMeter

## 1. Community Choice & Reasoning
I chose makeup community for this project because it is a community where you can find a variety of products, opinions, reviews and people of different experiences. This community is also very active and has a lot of content.

---

## 2. Label Taxonomy

- `holy_grail` = a product that is highly recommended by the people who have used it, something that is a must-have for them and they would definitely buy it again.
- `product_rant` = a product that is not recommended by the people who have used it, something that caused a problem on their skin, had problems with quality, formula or generally looking bad on makeup, ruining the makeup, not being long-lasting and they wouldn't buy it again.
- `routine_help` = a review or question that asks other members of community for help with their routine, finding a product that works for them, asking a general question about differences between 2 products or just asking for help as a beginner.


---

## 3. Labeled Dataset & Collection Process
* **Data Source:** Public online makeup communities, including community discussion boards and text-based e-commerce product reviews.
* **Collection & Labeling Process:** A total of 201 raw text examples were collected. The dataset was gathered via targeted manual collection to ensure an even distribution across the target categories, avoiding noisy or completely irrelevant conversational spam. The data was annotated manually following a strict review of the text against the label taxonomy definition to ensure high label integrity before splitting.
* **Dataset Link:** [Link to Labeled Dataset CSV](./ai201-takemeter-database%20-%20Sheet1.csv)

### Label Distribution
The dataset is highly balanced, minimizing any class baseline bias during training:

| Label          |  Count  | Percentage |
| :------------- | :-----: | :--------: |
| `routine_help` |   69    |   34.33%   |
| `product_rant` |   67    |   33.33%   |
| `holy_grail`   |   65    |   32.34%   |
| **Total**      | **201** |  **100%**  |



---

## 4. Fine-Tuning Approach
* **Base Model:** `distilbert-base-uncased` (~66M parameters)
* **Training Setup:** Evaluated on a locked 70/15/15 stratified split (Train: 140 examples, Validation: 30 examples, Test: 31 examples). Training was carried out inside Google Colab utilizing a free T4 GPU tier.
* **Hyperparameter Decisions:** 
* - Changed num_of_epochs from 3 -> 8, for the model to learn better and to improve the accuracy.
* - Changed learning_rate from 2e-5 -> 3e-5 for the model to learn better and faster.

---

## 5. Baseline Description
* **Model Used:** Groq's `llama-3.3-70b-versatile`
* **Methodology:** Zero-shot classification prompt evaluated on the locked 15% test set.
* **Prompt Used:**
  ```text
  You are classifying Reddit posts, Sephora and Ulta reviews from makeup community.
  Assign each post to exactly one of the following categories.

  holy_grail: A product that is highly recommended by the people who have used it, something that is a must-have for them and they would definitely buy it again.
  Example: "This product is my go to now its a great match for anyone looking for a medium to light coverage, i do recoment to know your undertone to get the perfect match."

  product_rant: A product that is not recommended by the people who have used it, something that caused a problem on their skin, had problems with quality, formula or generally looking bad on makeup, ruining the makeup, not being long-lasting and they wouldn't buy it again
  Example: "Somehow, this blush just disappears from my face. I can't explain it because I don't touch my face but it just disappears. Not worth the money.
  "

  routine_help: A review or question that asks other members of community for help with their routine, finding a product that works for them, asking a general question about differences between 2 products or just asking for help as a beginner.
  Example: "I bought some lash clusters but I struggle so much with glueing them on. Like how do I pick them up and where do I glue them? I searched for tutorials but I just don't understand how to do it.
  "

  Respond with ONLY the label name.
  Do not explain your reasoning.

  Valid labels:
  holy_grail
  product_rant
  routine_help
  ```


---

## 6. Evaluation Report

### 1. Overall Performance Comparison
The project evaluated a massive zero-shot Large Language Model (LLM) against a specialized, lightweight fine-tuned classifier on a locked test set of 31 community posts.

==================================================
RESULTS COMPARISON
==================================================
Model                               Accuracy
---------------------------------------------
Zero-shot baseline (Groq)              0.968
Fine-tuned DistilBERT                  0.839
---------------------------------------------

Fine-tuning regression: 0.129

| Model                         | Architecture / Size            | Target Metric (Accuracy) |
| :---------------------------- | :----------------------------- | :----------------------- |
| **Zero-Shot Baseline (Groq)** | Llama-3.3-70B-Versatile        | **96.8%**                |
| **Fine-Tuned Classifier**     | DistilBERT-base-uncased (~66M) | **83.9%**                |

*Note: Fine-tuning resulted in a performance regression of **12.9%** compared to the baseline.*

---

### 2. Per-Class Metrics Breakdown

#### Zero-Shot Baseline (Llama-3.3-70B)
| Label          | Precision | Recall | F1-Score | Support |
| :------------- | :-------: | :----: | :------: | :-----: |
| `holy_grail`   |   1.00    |  0.90  |   0.95   |   10    |
| `product_rant` |   1.00    |  1.00  |   1.00   |   10    |
| `routine_help` |   0.92    |  1.00  |   0.96   |   11    |

#### Fine-Tuned Model (DistilBERT)
| Label          | Precision | Recall | F1-Score | Support |
| :------------- | :-------: | :----: | :------: | :-----: |
| `holy_grail`   |   0.80    |  0.80  |   0.80   |   10    |
| `product_rant` |   0.88    |  0.70  |   0.78   |   10    |
| `routine_help` |   0.85    |  1.00  |   0.92   |   11    |

---

### 3. Fine-Tuned Model Confusion Matrix

This text matrix represents the distribution of true vs. predicted labels on the 31 test examples. Rows indicate the true community classification, while columns indicate what DistilBERT predicted.

| True \ Predicted | holy_grail | product_rant | routine_help |
| :--------------- | :--------: | :----------: | :----------: |
| **holy_grail**   |   **8**    |      1       |      1       |
| **product_rant** |     2      |    **7**     |      1       |
| **routine_help** |     0      |      0       |    **11**    |

*Key Takeaway:* The model achieved perfect recall (**11/11**) on `routine_help` but struggled with the boundaries between `product_rant` and `holy_grail`.

You can find the confusion matrix in the `confusion_matrix.png` file.

---

### 4. Error Analysis (Top Failed Predictions)

#### Example 1: Industry Narrative vs. Explicit Intent
* **Text:** `"I worked at sephora and the one thing I hated the most was being asked to color match for contour because it looks so muddy. People still bought what I recommended so maybe I just don’t like the look..."`
* **True Label:** `product_rant`
* **Predicted Label:** `routine_help` *(Confidence: 0.86)*
* **Failure Analysis:** DistilBERT heavily associated explicit procedural keywords like `"color match"`, `"recommended"`, and `"contour"` with a user asking for assistance. Because the model lacks structural awareness of employee narratives versus consumer queries, it missed the overarching negative tone (`"hated the most"`, `"looks so muddy"`) and misclassified it as routine advice.

#### Example 2: Keyword Priming vs. Latent Sentiment Shift
* **Text:** `"Color is beautiful, formula is terrible. Does not blend well at all! Tried using my finger, a beauty blender and a brush: all failed. Do not waste your money!"`
* **True Label:** `product_rant`
* **Predicted Label:** `holy_grail` *(Confidence: 0.68)*
* **Failure Analysis:** This is a classic syntax trap for smaller language models. The post starts with a strong positive phrase: `"Color is beautiful"`. DistilBERT parsed this early signal heavily. Although the text instantly pivots to absolute condemnation (`"formula is terrible"`, `"failed"`, `"do not waste your money"`), the lightweight model failed to appropriately weigh the negative conclusion against the positive beginning.


#### Example 3: Historical Context vs. Disparagement Dynamics
* **Text:** `"I used to be an avid It Cosmetics fan. I have worn It Cosmetics bye-bye foundation since FOREVER, but now they have stopped carrying the fair and light shades, so I decided to try this. I have tried t..."`
* **True Label:** `product_rant`
* **Predicted Label:** `holy_grail` *(Confidence: 0.47)*
* **Failure Analysis:** The post opens with deep brand loyalty markers (`"avid It Cosmetics fan"`, `"worn... since FOREVER"`), which strongly map to positive training examples. Even though the core text shifts to a rant about discontinued shades, the low-confidence prediction ($0.47$) demonstrates that DistilBERT got tripped up by the historical praise and could not adequately isolate the final frustration.

#### Example 4: Feature Neutralization and Ambiguity Under Low Confidence
* **Text:** `"I have a very dry, mature skin and like barely there, natural makeup. This works very well for me esp. now that it is extremely cold outside. I use a hydrating serum and a rich, emolient moisturizer u..."`
* **True Label:** `holy_grail`
* **Predicted Label:** `product_rant` *(Confidence: 0.50)*
* **Failure Analysis:** The prediction confidence here is right at the borderline ($0.50$), indicating severe confusion. While the user is stating a product preference (`"works very well for me"`), they spend most of the text describing environmental challenges like `"extremely cold outside"`, `"very dry, mature skin"`, and standard troubleshooting routines. DistilBERT likely associated these contextual problem-statement phrases with the negative sentiment patterns of a product rant.

My take from these failures on what can I do to stop these wrong predictions is - having more edge case scenarios in my dataset. Everything else in the guide fits well - labels are not hard to understand, boundaries are clear, there is no labeling or prompting problem - the only thing is I don't have enough edge case scenarios in my dataset for the model to learn from.

* 
I used Claude to identify the patterns in the wrong predictions and here is the response I got from it:

1. Mixed-sentiment texts confuse the classifier
Cases #2, #3, and #4 all contain both positive and negative signals in the same review. #2 opens with "Color is beautiful" before tearing apart the formula. #4 starts as a loyal-fan origin story before pivoting to a negative comparison. #5 is genuinely glowing but uses hedged, understated language ("works very well," "barely there") that might read as lukewarm or even critical. The classifier seems to anchor on whichever sentiment appears more prominently or early, rather than the net conclusion of the review.

1. First-person expertise framing triggers routine_help
Case #1 has a consultation-style voice — a Sephora employee giving advice. The classifier likely picks up on social/advisory framing ("has anyone had issues," "people still bought what I recommended") and routes them to routine_help. But the key distinction your labels draw is intent: #1 is venting about a job frustration (rant). The classifier isn't separating primary sentiment from conversational register.

1. Low-confidence predictions correlate with genuinely ambiguous texts
#3 (0.47) and #4 (0.50) are essentially coin-flips, and they're the two most borderline examples in the set. This is actually the classifier working somewhat correctly — it knows it's uncertain. The problem is the wrong class still wins. These cases suggest the boundary between holy_grail and product_rant is under-specified in training data for texts that are structurally mixed.

---

### 5. Final Synthesis
The **12.9% performance drop** after fine-tuning demonstrates the limitations of updating a small pre-trained encoder (66M parameters) on a lean training slice of 140 entries. While Llama-3.3-70B utilizes massive pre-existing zero-shot semantic understanding to seamlessly identify mixed sentiment and complex context, DistilBERT requires a much larger and cleaner training set to map out these complex boundary dynamics effectively.

---

### 6. High-Level Boundary Reflection & Synthesis
Reviewing the macro-level differences between my intended label definitions and what the model's decision boundary actually captured reveals several key architectural insights:

1. **Linguistic Priming and Structural Overfitting:** My taxonomic intention was for the model to classify text based on the **net conclusion or core intent** of the user. However, the fine-tuned DistilBERT model overfit heavily to structural keyword locations and localized sentiment anchors. If a post opened with strong positive syntax (e.g., *"avid fan"*, *"Color is beautiful"*), the model anchored on those early markers and failed to trace the transition into a later product critique or complaint.
2. **Failure to Isolate Register from Intent:** The model consistently failed to distinguish between conversational registers (e.g., an employee telling an anecdotal story, or a user asking a technical secondary question about a favorite item) and primary label classifications. Because the training data heavily linked vocabulary like *"color match"* and *"recommend"* to `routine_help`, the model defaulted to that class whenever those features appeared, completely missing the fact that the text was structurally a job venting session (`product_rant`) or an enthusiastic endorsement (`holy_grail`).
3. **The Clean Data / Edge-Case Gap:** The taxonomy definition and labeling guidelines are theoretically sound, clear, and easy to interpret. The breakdown occurred purely because our 140-example training set lacked complex, multi-sentence **edge case scenarios**. The model learned clean representations for straightforward examples, but because it is a lightweight encoder model, it lacks the broader systemic language capabilities required to resolve complex sentiment transitions without a significantly larger and more diverse training set.

Ultimately, the **12.9% performance drop** after fine-tuning highlights why massive LLMs like Llama-3.3-70B excel at complex, real-world text classification out of the box. Its zero-shot performance leveraged a massive semantic web capable of tracking nuanced contextual shifts, structural narrative changes, and mixed user sentiments that our small 66M parameter model could not map out given the limited training volume.

---

## 7. Spec Reflection

- One way the initial planning.md spec helped guide implementation: The spec forced me to lock down my three label categories (holy_grail, product_rant, routine_help) and write strict boundaries before collecting text. Because I had defined what constituted a "rant" versus a "routine question" early on, I was able to manually curate a perfectly balanced dataset (69 / 67 / 65) during Milestone 3 without suffering from severe class baseline bias.

- One way your actual implementation diverged from that spec and why: My original spec assumed that 3 epochs and a standard 2e-5 learning rate would be entirely sufficient for a simple 3-class task. However, during training, I noticed the model was underfitting and missing clear boundary lines, forcing me to aggressively scale up to 8 epochs and increase the learning rate to 3e-5 to give the lightweight model enough iterations to capture the vocabulary signals.

---

## 8. AI Usage

1- I used Claude to identify the patterns in the wrong predictions to be able to understand what my fine-tuning lacked and write a better README. The output can be found in ### 4 Error Analysis section.

2- I used Gemini to help me create a template for README file and help me write ### 6 High Level Boundary Reflection & Synthesis section. I filled in the template with the information in my project.



