# Ken Thorburn

I build tested, documented data models in dbt and Snowflake for financial reporting, and I work in SQL and Python. 

M.S. in Computer Science (Machine Learning) at Georgia Tech.
B.S. in Mechanical Engineering at University of Delaware.

## Data projects

### 📈 "What have S&P 500 companies actually been talking about for the last ten years?"
**[Earnings Call Theme Explorer](https://github.com/kthorburn/CSE6242_Final_Project)**: a topic modeling pipeline over a decade of earnings calls. *Georgia Tech CSE 6242 team project.*

- **Sources and volume:** 20,523 earnings call transcripts for S&P 500 companies, 2014 to 2024, pulled from the API Ninjas transcript API using dated index constituent lists and tagged with GICS sector and sub-industry.
- **Processing:** pandas flattens the nested JSON to one row per call. Cleaning keeps alphabetic words, drops common first names and short sentences, and lemmatizes with spaCy before building a 1,000-term unigram and bigram document-term matrix.
- **Modeling:** LDA, NMF and BERTopic compared at 50 to 200 topics on coherence and topic diversity. The final 100-topic LDA model is grouped into 4 clusters and subclusters with hierarchical clustering on cosine distance, then labeled and regrouped with GPT-4.1.
- **Outputs:** document-topic and topic-word tables, averaged by sector and year, feeding a Tableau workbook and a zoomable D3.js circle-packing chart with year and sector filters.

`Python` `NLP` `LDA` `LLMs` `D3.js` `Tableau`

## Small tools I built for myself

### 🔔 "My AI agent has been waiting for me to click Run for 40 minutes."
**[Cursor Approval Alert](https://github.com/kthorburn/Cursor-Screenviewer-Notifications)**: a repeating chime whenever Cursor's Agent is waiting on an Allow or Run approval. It's built for workplaces where auto-run is off and a human has to approve every command. It never clicks anything for you and never phones home. You can use a multi-monitor screen watcher (pure-NumPy template matching) or a Cursor hooks integration with no dependencies.

`Python` `NumPy` `Computer Vision` `Cursor Hooks`

### 🚫 "I opened YouTube to watch one video and lost an hour to Shorts."
**[Shorts Blocker](https://github.com/kthorburn/shorts-blocker)**: a Chrome extension that hard-blocks Shorts, Reels, TikTok, Reddit video, and Spotlight. The rest of each site keeps working. You can toggle each platform separately, and it keeps a running count of everything it blocked.

`JavaScript` `Chrome Extension` `Manifest V3`

### 🚦 "The instructions say: ON 8 seconds, OFF 2 seconds, repeat 5 times, then ON."
**[Cync Reset Stoplight](https://github.com/kthorburn/cync-reset-stoplight)**: a stoplight timer for factory-resetting Cync / C by GE smart bulbs. Green means flip it on, red means off, and yellow means get ready. No more counting Mississippis at a light switch. [Try it in your browser →](https://kthorburn.github.io/cync-reset-stoplight/)

`HTML` `JavaScript` `Python` `GitHub Pages`

### 🎲 "I wanted a board game night where the TV is the board and every phone is a hand of cards."
**[Kentan](https://github.com/kthorburn/Kentan)**: a settle-and-trade board game for 2 to 6 people. A laptop runs the game and shows a 3D island on the TV, and each player joins from their phone by scanning a code on the same Wi-Fi, with nothing to install. It has computer players, and every move is saved to disk so you can stop and pick a game back up later.

`JavaScript` `Node.js` `Three.js` `WebSockets`

## Tools

SQL · Python · dbt · Snowflake · JavaScript · TypeScript · D3.js

## Connect

[LinkedIn](https://www.linkedin.com/in/kenthorburn/)
