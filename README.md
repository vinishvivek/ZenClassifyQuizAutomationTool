# ⚡ ZenClass Quiz Automator

A browser-based tool that lets you build a question bank once and auto-fill it into ZenClass live quizzes with a single click — no extensions, no installs, no copy-pasting every session.

---

## The Problem

Every live session on [Classify (ZenClass)](https://classify.zenclass.in), mentors have to:
1. Open `Polls & Quizzes` → select `Quiz` → name it → `Create`
2. Manually type each question
3. Click `Add an option` twice (default is 2, most questions need 4)
4. Type all 4 options
5. Click the `correct` radio button
6. Hit `Save`
7. Click `Add another question` and repeat for every question

This causes a lot of inconvenience for the mentors.
They need to copy and paste the contents of the quiz from their notepads/text tool into the zen classify portal at the beginning of the session.

Instead of focusing on the students and students questions, the first minutes of the meeting goes into copying and pasting the quiz question.

Because of this, the mentor usually chooses to use some external tool, thus rendering the entire `zen quiz` option useless due to inconvenience.

Another problem here is that some students may entirely choose NOT to participate in the External quiz tools due to technical complications.
This leads to reduced student participation in the quizzes as well.

The `ZenClass Quiz Automator` automates the entire manual entry process by eliminating steps 2–7 entirely for the mentor.

---

##  ⚙️How It Works

The tool is a single HTML file you open in your browser. It has three parts:

- **🏦 Question Bank**
  - build and save your questions with options and correct answers marked
- **🔖 Get Bookmarklet**
  - generates a one-click JavaScript bookmarklet embedded with your questions
- **📗 How to Use**
  - — step-by-step instructions

The bookmarklet runs directly in the ZenClass tab and drives the UI automatically: fills the question textarea, clicks "+ Add an option" the right number of times, fills each option, selects the correct radio button, and clicks Save — then moves to the next question.

---

## 🛄 Getting Started

### 1. Download the tool

Clone the repo or just download `zenclass-quiz-tool.html` directly:

```bash
git clone https://github.com/your-username/zenclass-quiz-automator.git
```

Then open `zenclass-quiz-tool.html` in your browser (no server needed — it's a plain HTML file).

### 2. Add your questions

- Go to the **Question Bank** tab
- Give your quiz a name (e.g. `Week 4 — Functions`)
- Click **+ Add Question** and fill in:
  - The question text (multiline supported — paste code snippets freely)
  - Up to 4 options
  - Mark the correct answer with the radio button
- Repeat for all questions

### 3. Generate the bookmarklet

- Go to the **Get Bookmarklet** tab
- **Drag** the yellow "⚡ Fill ZenClass Quiz" button to your browser's bookmarks bar

> **Opera GX:** View → Show Bookmarks Bar  
> **Chrome:** `Ctrl+Shift+B` (Windows/Linux) or `Cmd+Shift+B` (Mac)

### 4. Use it every session

1. Join your ZenClass live session
2. Open **Polls & Quizzes** → select **Quiz** → enter a name → click **Create Quiz** (the only manual step)
3. Once the question editor appears (you see the "Ask a question" textarea), click your **⚡ bookmarklet**
4. Watch it fill everything in automatically
5. Click **Launch Quiz** when done

---

## 💾 Saving Your Question Bank

Your questions live inside the bookmarklet itself, but you can also back them up:

- **Export** — saves a `quiz-questions.json` file to your computer. (For reusability)
  - Mentor can reuse the questions they created later on as well
- **Import** — loads questions back from a JSON file next time you open the tool
  - For mentors that prefer the JSON approach. 

This means you can **share question sets with other mentors** by sharing the JSON file.
Having the JSON approach also enables the GUVI HCL team to create a personalised GUVI HCL quiz that tests the students based on internal rules and regulations thus giving more control over the quizzes as well. 

Also useful for new mentors.

---

## 🌐 Browser Support

| Browser | Supported |
|---|---|
| Opera GX | ✅ |
| Google Chrome | ✅ |
| Any Chromium-based browser | ✅ |
| Firefox | ⚠️ Bookmarklets work but untested |
| Safari | ⚠️ Untested |

---

## ⚠️ Known Limitations

- **Newlines in question text** display as a single line in ZenClass's quiz preview UI. This is a rendering bug on ZenClass's side — the data is stored correctly with newlines, but their `<p>` element uses `white-space: normal` which collapses them. The question text is saved correctly and students see it fine during the quiz. Reported to the ZenClass team.

- The bookmarklet must be **regenerated and re-dragged** to the bookmarks bar whenever you update your question bank, since the questions are embedded inside the bookmarklet link itself.

- If ZenClass updates their UI structure significantly, the selectors in the bookmarklet may need updating. Open an issue if this happens.

- Currently, the tool only supports "Single Choice" quiz questions with EXACTLY 4 options
---

## 📁 Files

```
zenclass-quiz-automator/
├── zenclass-quiz-tool.html   # The entire tool — open this in your browser
└── README.md
```

---

## 👥 Contributing

Found a bug or want to add features (multiple correct answers, importing from CSV, etc.)? PRs welcome. Open an issue first to discuss bigger changes.

---
## 👤 Author

**Vinish Vivek**

AI Engineer | LLM Systems | Applied AI Development

---

## ⭐ If you found this useful

Consider starring the repo — or better, fork it and build your own version 🚀

---
## License

MIT — do whatever you want with it.
