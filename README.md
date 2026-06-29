# ai201-project3-takemeter
CodePath AI 201 class - Week 3 project

Hyperparameter change:
- Changed num_of_epochs from 3 -> 8, for the model to learn better and to improve the accuracy.
- Changed learning_rate from 2e-5 -> 3e-5 for the model to learn better and faster.


Wrong predictions: 5 / 31

--- #1 ---
Text:      I worked at sephora and the one thing I hated the most was being asked to color match for contour because it looks so muddy. People still bought what I recommended so maybe I just don’t like the look ...
True:      product_rant
Predicted: routine_help  (confidence: 0.86)

--- #2 ---
Text:      Color is beautiful, formula is terrible. Does not blend well at all! Tried using my finger, a beauty blender and a brush: all failed. Do not waste your money!
True:      product_rant
Predicted: holy_grail  (confidence: 0.68)


--- #3 ---
Text:      I have a very dry, mature skin and like barely there, natural makeup. This works very well for me esp. now that it is extremely cold outside. I use a hydrating serum and a rich, emolient moisturizer u...
True:      holy_grail
Predicted: product_rant  (confidence: 0.50)
