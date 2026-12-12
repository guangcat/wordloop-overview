# WordLoop

Adaptive English reading and vocabulary review.

WordLoop is a personal English-learning web app. A reader looks up a word sense while reading, meets that same sense again in later articles, and sees mastery change from what they actually did. Progress stays in the browser. There is no account, API key, model call, or paid service.

The source repository is private. This page is only a public overview, with screenshots. It does not include the source code.

## What it does

- Click a word in the article to see its American pronunciation, part of speech, and Chinese meaning for that sense. The same spelling can be a different sense: in *Two Banks Before Breakfast*, **bank** on the street is 银行, and the muddy **bank** by the river is 河岸.
- Later unread articles are chosen so a looked-up sense can appear again in a real sentence.
- A sense moves from 未掌握 to 学习中 and then 初步掌握 only after later articles that contain it are finished without looking it up again. Looking it up again rolls the status back to 未掌握 and records the review.
- Not clicking a word is weak evidence. It never counts as 稳定掌握.
- If the words are known but the sentence is not, the reader can open a Chinese translation or a chunk-by-chunk breakdown, or look up a whole phrase.
- Each article has one comprehension question. The first attempt and a later retry are both kept. A comprehension result does not change vocabulary mastery.
- Reading difficulty has three levels: 入门, 基础, and 进阶. The next article can follow the level suggested by recent first answers, while still preferring an article that brings back a sense due for review.
- Spaced review and active recall by word sense are in progress. That work is not released.

## Screenshots

The reading page on a narrow phone width:

![WordLoop reading page at phone width](screenshots/reading-390.png)

The same page on a wider screen, with the sentence-aid controls:

![WordLoop reading page on a wider screen](screenshots/reading-1280.png)
