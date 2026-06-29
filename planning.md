## Community

I chose makeup community for this project because it is a community where you can find a variety of products, opinions, reviews and people of different experiences. This community is also very active and has a lot of content.

---

## Labels

- `holy_grail` = a product that is highly recommended by the people who have used it, something that is a must-have for them and they would definitely buy it again.
- `product_rant` = a product that is not recommended by the people who have used it, something that caused a problem on their skin, had problems with quality, formula or generally looking bad on makeup, ruining the makeup, not being long-lasting and they wouldn't buy it again.
- `routine_help` = a review or question that asks other members of community for help with their routine, finding a product that works for them, asking a general question about differences between 2 products or just asking for help as a beginner.

---

## Hard Edge Cases

### 1

**Example Text:** "I honestly hate how much I love this foundation. It makes me look flawless and lasts all day, but the pump breaks every single time I buy it. I’m on my third bottle and having to pry the top off with tweezers just to get product out is infuriating."

**Label:** `holy_grail`

**Reason:** In this case, we need to look at the how many properties does the product have to be labeled as "holy_grail" and "product_rant". The properties of `holy_grail` are: "look flawless", "lasts all day", "on my third bottle" and for `product_rant`: "pump breaks every time". I didn't include "pry the top off with tweezers" and "infuriating" because these terms are used to continue the argument of "pump breaks every time". As you can see, `holy_grail` has more properties than `product_rant` in numbers, so it should be labeled as `holy_grail`.

### 2

**Example Text:** "I’ve been testing the Elf Power Grip primer against the Milk Makeup Hydro Grip for two weeks. The Elf one leaves a weird white cast if you don't blend it fast enough, but it grips way better. Has anyone else with dry skin found a third option that balances the two?"

**Label:** `routine_help`

**Reason:** In this case, we need to look at the intent of the text. In this text, user declares the pros and cons of one product but as you can clearly see, the intent is to ASK about a third option that balances the two - not to leave a review or comment. Because of this, it should be labeled as `routine_help`.

### 3

**Example Text:** "I have used the Holy Grail status Cetaphil Daily Cleanser for literally 10 years—it was the only thing that didn't break out my sensitive skin. But I just bought a new bottle and they completely ruined the formula! It smells like cheap floral perfume now, it doesn't foam, and my face is breaking out in hives. Why do brands always have to destroy perfectly good products?! I’m so incredibly mad, I want to throw this straight into the trash."

**Label:** `product_rant`

**Reason:** In this case, we need to look at the most up-to-date experience the user has. Even though the user was pleased with the results for a very long time, what matters more is that the user wouldn't purchase the product again due to the updated formula. People will buy the newest version, because of this, it should be labeled as `product_rant`.

### 4

**Example Text:** "I’ll go first, a good tinted lip balm can save literally any tired face. What’s that one makeup product you keep rebuying no matter how many new trends show up?"

**Label:"** `routine_help`

**Reason:** "Even though the review is starting with a relevant comment that could point to "holy_grail" label, the aim/goal of the review is to ASK to people about a product they can't stop buying no matter how many times the trend changes. For these cases we need to look at the intention of the text rather than jumping to conclusion even if the general text is pointing to some other label."

### 5

**Example Text:** "The best makeup I have ever tried always came on accident. It was always a product I wasn't looking for or shopping for specifically. They always came from my MOM.

She shopped from this tv program back when people watched cable and it was geared for older women, so the products weren't always super trendy or mainstream but they were always so GOOD. (My theory is that it was because it targeted aging women, so the products were more healthy based and moisturizing.)

Anyway, the products my mom got from there ended up becoming some of my all-time favorites. Tarte and IT Cosmetics were on the show before they blew up. Other examples are Philosophy lip gloss, Bareminerals Lip Lacquer, IT Cosmetics vitality gloss, Yensa lip oil, and Nooni lip oil. None of them were as trendy as products like Tarte Maracuja (which I don't like), Maybelline lip products, Elf lip oil, or Fenty gloss bomb.

Thats honestly one of the main reasons why if a product is popular I have an initial bias against it- cause I grew up with makeup that was so much better than what you see commercials, influencers, or beauty gurus promoting. Has anyone else experienced this and if so, where are your favorite beauty products from?"

**Label:** `product_rant`

**Reason:** "Even though the review isn't completely garbaging a makeup product, it is generall talking about something that they don't think is good at all."

---

## Data Collection Plan

I will collect sample datas from reddit - r/Makeup - and sites like Sephora, Ulta where thousands of products have thousand of reviews.

The data I collect from reddit will mostly be `routine_help` labeled texts, whereas the data I collect from Sephora, Ulta will mostly be either `holy_grail` or `product_rant` labeled texts.

I will collect 70 examples per label.

---

## Evaluation Plan

After I collect 210 examples, I will hold back about 30–35 posts that the model has never seen. Those are my test posts. I will not use them for training.

**Main score: average performance across all three labels (macro F1)**

This tells me whether the model works for every label, not just the easy ones. Accuracy alone is not enough because the model could guess mostly positive reviews from Sephora and still look good while failing on Reddit help posts.

**Score for each label separately**

I will also check how often the model gets each label right:

- `holy_grail` — especially when it says “holy grail,” is it wrong?
- `product_rant` — does it miss negative reviews?
- `routine_help` — does it miss questions asking for help?

**Mistake chart (confusion matrix)**

I will look at which labels get mixed up. I expect most mistakes between `holy_grail` and `product_rant`, because some posts praise and complain at the same time.

**Compare to a dumb baseline**

I will compare my model to one that always picks the most common label. My model should do much better than that, or it is not really learning.

**Extra check on hard posts**

I will also test about 10 posts like my edge cases (mixed feelings, comparison + question, formula change). Test score can look fine while the model still fails on posts I already know are tricky.

**Why not accuracy alone?**

A model could get ~70% right by mostly guessing review labels and ignoring help posts. Checking each label separately and using the average score catches that.

---

## Definition of Success

**What I want the model to do**

Tag makeup posts so people can filter a feed: show holy grails, show rants, show help requests. The tag would be a suggestion, not the final word.

**When I would call it a success (on my ~30–35 test posts)**

- **Average score across all three labels ≥ 0.78** (roughly 78% or better on average)
- **Each label scores at least 0.70** — the model works on all three, not just two
- **When it tags something as `holy_grail`, it is right at least 4 out of 5 times** — so we do not recommend bad products too often
- **It catches at least 3 out of 4 real `routine_help` posts** — so help requests are not lost
- **It beats the “always guess the most common label” approach by a clear amount**

**Hard posts**

On my ~10 tricky edge-case posts, it should get **at least 7 right**. If it fails here, the labels or training data need work even if the main test score looks okay.

**“Good enough” but not perfect**

If the average score is around **0.72–0.77** and every label is at least **0.65**, I would only use it as a **draft tag that a person can fix** — not as automatic sorting with no review.

**Not good enough**

Average score **below 0.72**, any label **below 0.60**, or **`holy_grail` wrong more than 3 out of 10 times**. Then I would not trust it in a real community tool yet.

**How I will know at the end**

I can compare my test results to these numbers and say clearly: success, good enough with human review, or not ready.

---

## AI Tool Plan

### Label Stress-Testing

**1. Boundary: `holy_grail` vs `product_rant`**

"This lipstick color is absolutely perfect on me and I get compliments every time I wear it, but the formula dries my lips out so badly I have to layer balm underneath. I've repurchased twice anyway because nothing else looks this good on my undertone."

**My label:`holy_grail`**

**2. Boundary: `holy_grail` vs `product_rant`**

"The coverage on this concealer is incredible and it doesn't crease under my eyes at all. Unfortunately the shade range is a joke and the lightest option still pulls orange on me. I finished the tube but I won't buy it again until they fix the shades."

**My label:`product_rant`**

**3. Boundary: `holy_grail` vs `product_rant`**

"I wanted to love this setting spray because everyone on TikTok swears by it, but it makes my makeup separate by noon. I gave it three weeks and different application methods and it still fails. Straight into the trash."

**My label:`product_rant`**

**4. Boundary: `product_rant` vs `routine_help`**

"Every mascara I try either smudges on my hooded lids or flakes into my contacts by lunch. I've wasted so much money. What are you all actually using that stays put without irritating sensitive eyes?"

**My label:`routine_help`**

**5. Boundary: `holy_grail` vs `routine_help`**

"I've been using the Same brand tinted moisturizer for six months and it's the only base that doesn't look cakey on my dry patches. Has anyone with similar skin tried their newer matte version—is it worth picking up or should I stick with what works?"

**My label:`routine_help`**

**6. Boundary: `product_rant` vs `holy_grail`**

"I almost returned this blush the first week because it looked patchy and clownish on me. Then I tried it with a damp sponge instead of a brush and suddenly it melts into my skin. Not sure if it's user error or a finicky formula, but I'm keeping it now."

**My label:`holy_grail`**

**7. Boundary: `routine_help` vs `product_rant`**

"I started using a new vitamin C serum before my SPF and now my cheeks are stinging and red every morning. Is this normal purging or did I ruin my barrier—and should I stop everything or just drop one product?"

**My label:`routine_help`**

**8. Boundary: `holy_grail` vs `product_rant`**

"This powder has been my ride-or-die for two years, but the last two compacts I bought feel chalkier and look gray on camera. Same packaging, same name. Did they reformulate quietly or did I get a bad batch? Either way I'm nervous about buying another."

**My label:`product_rant`**

**9. Boundary: `routine_help` vs `holy_grail`**

"I'm a total beginner and everyone says the NARS Radiant Creamy Concealer is a holy grail. For oily acne-prone skin, is it actually worth the price or is there a drugstore dupe that performs just as well?"

**My label:`routine_help`**

**10. Boundary: `product_rant` vs `routine_help`**

"The foundation shade I bought online looks nothing like the swatch—it oxidizes two shades darker and clings to every dry spot. Should I return it and exchange for a lighter shade, or is this formula just wrong for dry skin in general?"

**My label:`routine_help`**

### Annotation Assistance

I won't use an AI tool to pre-label the data. I will label the data manually.

### Failure Analysis

After I train the model, I will collect every post from my test set that it got wrong. For each one, I will save the post text, my correct label, and the label the model predicted.

I will paste that list into an AI tool and ask it to group the mistakes and describe patterns—for example, mixed positive/negative reviews, questions that look like rants, or posts about reformulated products.

I will look for these patterns myself:
- Confusion between `holy_grail` and `product_rant` on posts with both praise and complaints
- Confusion between `routine_help` and the other labels when someone describes a product and asks a question in the same post
- Mistakes on short or vague posts

To verify the AI’s suggestions, I will:
- Re-read the wrong predictions myself and check whether each pattern actually fits
- Count how many mistakes fall into each pattern (for example, “6 out of 10 wrong posts were mixed reviews”)
- Compare the patterns to my Hard Edge Cases and Label Stress-Testing posts to see if the model fails where I already expected trouble
- Only include a pattern in my final evaluation if I can confirm it with my own review—not just because the AI said so
