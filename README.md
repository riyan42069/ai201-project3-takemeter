**Section 3 Changes**

- `num_train_epochs` (3 -> 6): Loss was still decreasing at epoch 3 and validation accuracy had not plateaued, suggesting the model needed more passes through the data.
- `per_device_train_batch_size` (16 -> 8): With 140 training examples and batch size 16 the model only gets 9 gradient updates per epoch, which is too few to learn on a small dataset. Halving the batch size doubles the updates per epoch.
- `learning_rate` (2e-5 -> 3e-5): Slightly increased to compensate for the smaller batch size and help the model move faster on a small dataset.

- `Achieved`: The first run with default settings produced near-random accuracy for two epochs before jumping to 0.43, suggesting insufficient gradient updates. The adjusted settings produced steady loss decrease across all 6 epochs and peaked at 0.63 validation accuracy at epoch 5. Mild overfitting was observed from epoch 4 onward with validation loss rising while training loss continued to fall.

**Section 4**

`Error 1: The bike story`
- The comment is a long personal anecdote about falling off a bike and experiencing time dilation. It is labeled reaction because it is someone sharing a feeling triggered by the Eriksen news. The model predicted analysis with 0.70 confidence. The likely reason is length and narrative structure, the comment is several sentences long and tells a coherent story, which looks like analytical writing to the model. This suggests the model learned length as a proxy for analysis rather than asking whether the comment actually makes a verifiable claim. A long story about a bike accident is not evidence for anything.

`Error 2 — "They were the definition of mediocre"`
- The comment says Brazil did not deserve to get past Chile and did not belong in the semifinals. It is labeled hot_take because those are bold assertions with no supporting data. The model predicted analysis at 0.77 confidence. The reason is probably that the comment names specific opponents and tournament rounds, which looks like the kind of specific detail that appears in analysis. But naming a team is not the same as providing evidence. The model picked up on proper nouns and match references as a signal for analysis without checking whether an actual argument was being made.

`Error 3 — The DOGSO comment`
- The comment says the red card felt soft but was probably still correct because of the DOGSO rule. It is labeled hot_take because the core claim is an unsupported opinion about the severity of the foul. The model predicted analysis at 0.83 confidence, its highest confidence wrong prediction in the set. DOGSO is a technical term and the model learned that technical vocabulary signals analysis. But using the correct name for a rule is not the same as making an evidence-based argument. The model was fooled by jargon.

**Results**
 
The baseline model was Llama 3.3 70B prompted with the label definitions and run on the same 30 test examples. The fine-tuned model was DistilBERT trained on 140 labeled comments from r/soccer for 6 epochs. The baseline got 22 out of 30 correct, giving an accuracy of 0.73. The fine-tuned model got 16 out of 30 correct, giving an accuracy of 0.53. The baseline outperformed the fine-tuned model by a significant margin, which is discussed in the reflection below.

`Why did fine tuned model underperform`
- The fine-tuned model still learned something, climbing from near random accuracy in epoch 1 to 0.63 by epoch 5, but 140 training examples is not enough to compete with a giant pretrained model on a subtle four-way classification task. The baseline used Llama 3.3 70B, a model with 70 billion parameters, while fine-tuning trained DistilBERT which has 66 million so, the comparision is not fair.

Baseline model:
 
| Label | Precision | Recall | F1 |
|---|---|---|---|
| reaction | 0.70 | 0.88 | 0.78 |
| hot_take | 0.78 | 0.78 | 0.78 |
| analysis | 0.67 | 0.50 | 0.57 |
| banter | 0.80 | 0.80 | 0.80 |
| macro avg | 0.74 | 0.74 | 0.73 |
 
Fine-tuned model:
 
| Label | Precision | Recall | F1 |
|---|---|---|---|
| reaction | 0.44 | 0.50 | 0.47 |
| hot_take | 0.50 | 0.67 | 0.57 |
| analysis | 0.67 | 0.75 | 0.71 |
| banter | 0.00 | 0.00 | 0.00 |
| macro avg | 0.40 | 0.48 | 0.44 |

## Confusion Matrix (Fine-Tuned Model)
 
| | Predicted: reaction | Predicted: hot_take | Predicted: analysis | Predicted: banter |
|---|---|---|---|---|
| True: reaction | 4 | 3 | 1 | 0 |
| True: hot_take | 1 | 6 | 2 | 0 |
| True: analysis | 0 | 2 | 6 | 0 |
| True: banter | 4 | 1 | 0 | 0 |


## Sample Classifications
 
| Comment | True Label | Predicted | Confidence |
|---|---|---|---|
| "Please be ok" | reaction | reaction | 0.54 |
| "There's no way any club will let him play now..." | hot_take | hot_take | 0.74 |
| "It has most likely registered irregularities in the heartbeat and then shocked it to a stable one." | analysis | analysis | 0.64 |
| "For normal visitors of this post, this is one of the only OL fans that hate Endrick..." | analysis | analysis | 0.80 |
| "Screw that, no reason to keep playing football if you have collapsed twice on the pitch..." | hot_take | hot_take | 0.60 |
 
The defibrillator comment is a good example of a correct prediction. It is written in plain everyday language but it explains how something works step by step, which is what analysis is supposed to look like. The model got that right with 0.64 confidence.
 
---
 
## What the Model Actually Learned vs What I Wanted It to Learn
 
I designed the labels around what the person was trying to do. Were they sharing a feeling, making a point, backing it up with evidence, or just being funny? The model did not really pick up on any of that. It picked up on how comments look on the surface instead. Long structured comments got called analysis. Short emotional ones got called reaction. That worked some of the time but fell apart completely with banter because banter does not have a consistent look. A dry one liner and a genuine reaction can look identical on the surface. The model had no way to tell them apart so it just stopped predicting banter entirely.
 
---
 
## Spec Reflection
 
The planning document was most useful when I was collecting data. I had written down a target number for each label before I started so I knew exactly what I was aiming for. Without that I would have just grabbed whatever was easiest to find and ended up with way too many reactions and hot takes. The part that did not go to plan was banter. I wrote in the spec that comments with heavy sarcasm would be excluded because they are too hard to label consistently. In practice I did not apply that rule strictly enough and some sarcastic comments ended up in the banter class. Those turned out to be exactly the ones the model struggled with most. If I did this again I would be much stricter about that during annotation.
 
---
 
## AI Usage
 
The first time I used Claude was in Milestone 2 to stress test my label definitions. I gave it the four labels and asked it to write comments that would be genuinely hard to classify. It came up with 8 boundary cases and a few of them showed a real gap in my definitions around sarcastic comments that read like opinions. That is when I added the rule that the main point of a comment determines the label, not the tone it is written in. The second time was during this milestone. I pasted in all 14 wrong predictions and asked Claude to find patterns across them. It pointed out three things: the model treating long comments as analysis, the model treating specific names and technical words as signals for analysis, and the model absorbing banter into reaction. I checked all of those against the actual examples myself and they held up. The error writeups in this README came from that conversation with some adjustments where the explanation did not quite match what I saw in the data. 