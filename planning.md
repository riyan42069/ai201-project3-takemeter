**Community**

# What community did you choose and why? Why is this community a good fit for a classification task — what makes the discourse varied enough to be interesting?

r/soccer is a global football forum with 8.7 million members covering professional club football, international tournaments, transfers, and tactics currently at peak traffic during the 2026 World Cup.
A single post match thread produces all four discourse registers simultaneously. Reaction, hot take, analysis, and banter all show up in comments that share surface features like topic, vocabulary, and length but serve completely different communicative purposes. That is the ideal classification setup: inputs that look alike but are not. The community also has its own quality vocabulary, terms like "recency merchants," "vibes based take," and "stat washing," which confirms the labels map onto distinctions regulars already make rather than being imposed from outside.

**Labels**

# What are your 2–4 labels? Define each in a complete sentence. Include 2 example posts per label.

reaction: An immediate emotional response to a specific in-game or news event that expresses a feeling rather than makes a claim.(https://www.reddit.com/r/soccer/comments/1tzj1ev/christian_eriksen_just_collapsed_on_the_field_in/)

- "Just turned it on and as soon as I figured out why the game was stopped I just prayed it wasn't Eriksen again. Please be ok" — TorkBombs

- "Absolutely awful to watch him grab his chest like that. Sick over it. I hope he's okay." — Ri-Sa-Ha-0112

hot_take: A bold, confident opinion about a player, team, or football topic stated without supporting evidence, asserting a position rather than arguing for one.(https://www.reddit.com/r/soccer/comments/1tzj1ev/christian_eriksen_just_collapsed_on_the_field_in/)

"He needs to retire. If players won't retire there has to be rules brought in around cardiac arrests that take the decision out of players hands." — Penny_Leyne

"There's no way any club will let him play now. If there is one stupid enough to allow him they need to be held to account for their complicity in his death if something were to happen." — off_piste

analysis: A structured argument supported by specific, verifiable evidence such as statistics, tactical observations with named mechanisms, or historical comparisons that would hold up even if you stripped the opinion framing.(https://www.reddit.com/r/soccer/comments/1tzj1ev/christian_eriksen_just_collapsed_on_the_field_in/)

- "If he just went into say afib and had to ATP out of it I really don't see why he'd have to retire. Now if he actually went into like a VT arrest and had to get a real shock then sure maybe it's time to call it quits." — sevaiper

- "A couple of notes. First off, he has an ICD, not a pacemaker. An ICD going off feels like being hit by a 2x4 according to doctors I've talked to. It would put you on the floor. Him going to the ground is not conclusively that he had another cardiac arrest." — pwndnoob

banter: Humor, wordplay, or communal in-jokes whose primary purpose is to entertain rather than make a football claim, such that the post loses its meaning if you remove the humor.(https://www.reddit.com/r/soccer/comments/1tzj1ev/christian_eriksen_just_collapsed_on_the_field_in/)

- "So, heart is like a computer. That means cardiologists are tech support." — orsonwellesmal

- "It's like getting two yellow cards for your career. Really, really severe yellows." — SonOfIllicitBehavior

**Hard edge cases**

# What type of post will be genuinely ambiguous between two labels? How will you handle it when you encounter it during annotation?

reaction vs. hot_take: The retirement opinion comments feel like emotional venting but are making a claim about what should happen. Tiebreaker is thread type: news thread means the user had time to form a position, so hot_take. Same sentence in a live match thread would be reaction.

analysis vs. hot_take: Some comments use clinical terminology that sounds like analysis but makes no verifiable claim. The rule is to strip the technical vocabulary and ask what remains. If a falsifiable mechanism remains it is analysis. If only an opinion remains it is hot_take.

analysis vs. reaction: First person experience posts that directly answer a factual question being discussed. If the account is specific and evidential it is analysis. If it is just "this happened to me and it was scary" it is reaction.

**Data collection plan**

# Where will you collect examples?  

r/soccer post-match threads, daily discussion threads, and standalone discussion posts collected during the 2026 World Cup. These three thread types together produce all four label types at naturally different rates.

# How many per label?

60 reaction, 60 hot_take, 50 analysis, 40 banter, totaling 210 with a small buffer.

# What will you do if a label is underrepresented after 200 examples?

For analysis, seek out top-voted comments in discussion threads since higher quality comments tend to rise there. For banter, pull from match threads during high-profile games where humor density is naturally higher. In both cases sample across multiple threads rather than going deep on one, which would skew the training set toward a single event or writing style.

**Evaluation metrics**

# Which metrics will you use to evaluate your model and why are those the right ones for this specific task? (Accuracy alone is not enough — explain what else you need and why.) 

The main metric is macro F1, which grades the model on all four labels equally. That forces it to get analysis and banter right even though there are fewer examples of them.
Per class F1 is tracked separately because getting it wrong on analysis matters more than getting it wrong on banter. A tool that surfaces bad takes when it promised good ones loses trust fast.
A full confusion matrix is required on every run, not just the final one, because the cells between reaction and hot take will show a pattern that the overall score would hide.

**Definition of success**

# What performance would make this classifier genuinely useful? What would you accept as "good enough" for deployment in a real community tool?

For the model to be worth deploying, macro F1 needs to hit at least 0.65 across all four labels. That is the point where it is doing something genuinely useful rather than just guessing well on the common ones.
For analysis specifically, precision needs to be at least 0.70. If a tool is going to surface posts as good takes, it needs to be right most of the time or people stop trusting it.
Those numbers are concrete enough that at the end of the project you can look at the results and say yes or no without any judgment calls.

# AI TOOL PLAN

**Label stress-testing**

Before annotating anything, paste the four label definitions and edge case rules into a prompt and ask Claude to generate 10 comments that sit at the boundary between two labels, focusing on reaction/hot_take, analysis/hot_take, and banter/hot_take. Try to classify each one using only the written rules. If any comment takes more than a few seconds to place, the rule for that boundary needs more work. Fix it before touching any real data.

**Annotation assistance**

Claude Sonnet will pre-label 100 examples before any manual review happens. The prompt will contain the full definitions and decision rules, and the model returns only the label. Every pre-labeled row gets an ai_prelabeled column in the CSV so it is always clear which ones the AI touched. If the AI and manual labels disagree more than 15% of the time on a batch of 50, that means the rules have a gap somewhere. Find it before moving on.

**Failure analysis**

After the model runs on the test set, collect every wrong prediction into a file with three columns: the comment, the true label, and the predicted label. Give that to Claude and ask it to find patterns in the mistakes. The things worth looking for are whether errors pile up on one specific label pair, whether short comments fail more than long ones, and whether football specific words are tricking the model into calling something analysis when it is not. For any pattern Claude spots, read at least five examples from that group yourself before doing anything about it.
