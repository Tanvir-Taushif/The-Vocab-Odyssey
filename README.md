# 🌌 Vocab Odyssey

> **The Ultimate Companion App for Word Smart I & II & IBA Admission**

**Vocab Odyssey** is an interactive vocabulary learning web application designed to be used **alongside Word Smart I & II and IBA admission preparation materials**. 

While studying from books is essential, revising chapters, searching for related words, and practicing active recall can be slow and repetitive. Vocab Odyssey bridges that gap by transforming traditional vocabulary lists into an interactive workflow featuring **meaning-based word clusters, one-click lookups, and context-driven chapter quizzes**.

---

# 👨‍💻 Developed By

**Tanvir Taushif**  
*Data Scientist*  
*B.Sc. in Information & Communication Engineering (ICE)*  
**Bangladesh University of Professionals (BUP)**

### 💡 The Motivation Behind Vocab Odyssey
As a student preparing with **Word Smart** for competitive exams, I constantly found myself struggling to quickly revise words, compare similar vocabulary, and flip endlessly through pages while practicing. 

I built **Vocab Odyssey** to solve this exact bottleneck—making vocabulary revision faster, more organized, and deeply interactive without replacing the book itself. It bridges raw book-reading with active, contextual exam practice.

---

# 📚 Vocabulary Sources & Scope

The application features a robust dataset containing **over 2100 words**, carefully curated from:
- 📖 **Word Smart I & II** (Princeton Review)
- 🎓 **IBA, University of Dhaka** Previous Years' Vocabulary Questions
- 📝 **SAT Writing practice** — 1,787 questions from CrackSAT's free practice tests (Sentence Completion, Improving Sentences, Sentence Errors)

---

# 🎯 How the App Works (The Student Workflow)

To get the absolute best results from Vocab Odyssey, follow this recommended study loop:

### 📖 Step 1 — Read Your Book Chapter
Study a specific chapter from **Word Smart** or your IBA vocabulary list to learn the baseline meanings and usage of the words.

⬇️

### 🔍 Step 2 — Explore Meaning-Based Clusters (Vocab Gangs)
Instead of relying on dry alphabetical lists, open the **Search** tab. Type in any word to discover:
* Its precise definition and explanation.
* **Meaning-based word groups (Vocab Gangs)** that cluster synonyms and conceptually connected words together, making it easier to retain families of words.

⬇️

### 📝 Step 3 — Take the Contextual Chapter Quiz
Go to the **Quizzes** tab, type or select your chapter number, and choose **Set A** or **Set B**. 
* Unlike standard dictionary apps that only test rote definitions, these quizzes use **contextual fill-in-the-blanks sentences** built from the quiz's word bank.
* **No manual typing is required:** Each question features a dropdown containing all the eligible words from the box, ensuring a smooth mobile-friendly test experience.
* A **30-seconds-per-question countdown timer** (with automatic submission on expiration) simulates real exam time pressure to build speed and concentration.

⬇️

### 📊 Step 4 — Review Mistakes via the Word Bank Reference
Stuck during a quiz? 
* Every quiz features an interactive **Word Bank Reference box** right at the top.
* If you forget a word or make a mistake, simply **click on any word in the Word Bank** to instantly open it in the Search section, view its cluster, and fix your knowledge gap without flipping through pages.

### 🧪 Bonus — SAT Practice (Quizzes → SAT)
Inside the **Quizzes** tab, switch between **Word Smart | IBA | SAT**. The SAT tab offers three sections:

| Section | Tests | Questions | What you do |
|---|---|---|---|
| Sentence Completion | 71 | 931 | Choose the word(s) that best fill the blanks |
| Improving Sentences | 40 | 491 | Choose the best version of the underlined part |
| Sentence Errors | 29 | 365 | Find the underlined part that contains an error |

* Take an **original full test** or a **quick round** of 10 random questions.
* **One question at a time, 45 seconds each** — when the clock runs out, the test moves on automatically.
* After submitting you see your score, the **correct answer, a full explanation, and why every wrong choice is wrong**, plus a "Missed only" filter.
* Sentence Completion answers that exist in the Vocab Gangs can be tapped to open them in Search.
* Your best score for each test is remembered in your browser.
* **Download any test as a PDF** — the questions first, then an answer key with full explanations and why every wrong choice is wrong. After a test you can also download a PDF that marks your own answers.

---

# ✨ Core Features

* **🗂️ Complete 2100+ Word Database:** Full coverage of *Word Smart I & II* and historical IBA admission questions.
* **🧠 Vocab Gangs Search:** Groups words by contextual meaning rather than rigid alphabetical order to map out synonyms and confusing terms instantly.
* **⏱️ Exam-Style Timed Quizzes:** Chapter-matched assessments featuring automated countdown clocks and instant color-coded scoring feedback.
* **🔗 Instant Word Bank Lookup:** One-click navigation linking quiz vocabulary straight to definition clusters for seamless revision.
* **🧪 SAT Writing Practice:** 1,787 timed multiple-choice questions with full explanations for every answer choice.
* **📱 Zero Friction (No Installation):** Built entirely with native web tech. No apps to download, no sign-ups required—works instantly on any mobile or desktop browser.

---

# 🛠️ Built With

- HTML5
- CSS3
- Vanilla JavaScript

✅ No frameworks  
✅ No installation  
✅ Works on desktop and mobile  

---

# 📁 Repository Structure

```text
├── index.html              # Main application
├── gangs.csv               # Word groups and meanings
├── word_smart_quizzes.json # Quiz database (Word Smart + IBA)
├── sat_questions.json      # SAT practice questions (loaded only when the SAT tab is opened)
├── landing-hero.png        # Landing page image
└── logo.svg                # App logo (also built into index.html as the favicon)

📚 Learn from the book. 🔍 Revise with Vocab Odyssey. 🎯 Master vocabulary through practice.
