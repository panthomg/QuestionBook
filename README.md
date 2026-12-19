<img width="905" height="288" alt="image" src="https://github.com/user-attachments/assets/736f90e2-797b-412f-924e-cfb4632c8b05" />

# QuestionBook Studio


> A calm, distraction-free question practice studio and AI book builder designed with a **Warm Paper & Ink** editorial aesthetic.

QuestionBook Studio is a zero-build, single-file web application (`index.html`) for practicing **MCQs** and **non-MCQ Notebook problems** (derivations, math, coding, written recall) one question at a time—complete with spaced in-session repetition, per-question time analytics, KaTeX math rendering, and AI-powered Question Book generation from PDFs, images, audio/video, and notes.

---

## ✨ Features

### 🎯 Focused Practice Engine
- **One Question at a Time**: Calm, `65ch` editorial reading layout with a floating bottom dock.
- **Three Practice Modes**:
  - **Complete Round**: Work through every question in a Question Book (with optional topic filtering and shuffling).
  - **Set Amount**: Pick an exact number of questions for a quick sprint.
  - **Infinite Random**: Continuous randomized practice from your selected pool.
- **Notebook (Non-MCQ) Support**:
  - Centered, flashcard-like layout built for solving problems on physical paper.
  - Supports **Solution Reveal + Self-Grading** (`Got It` / `Missed`) as well as **Prompt-Only Questions** (no answer key—just a clean `Next →` button).
- **"Do it back" Button**: Re-queues the current question a few steps later in the active session for immediate spaced recall.
- **Mark for Review**: Flag tricky questions during a round to practice them together in a dedicated **Review Round** at the end.
- **Hide Tags Toggle**: Conceal topic tags during practice so tags don't spoil the solution method.

### ⏱️ Timed Sessions & Analytics
- **Flexible Timing**: Stopwatch, Total Session Countdown, Per-Question Countdown, or Hidden Clock (all modes silently log exact per-question time).
- **Detailed Stats Dashboard**:
  - Overall accuracy, total session duration, average time per question, fastest & slowest questions.
  - Visual per-question time breakdown bar chart.
  - Performance breakdown by tag.
  - Persistent session history stored locally in your browser.

### 🤖 AI Question Book Builder & Smart JSON
- **Multi-Provider AI Support**: Plug in your own API key for:
  - **Google Gemini** (native multimodal support for PDFs, images, audio, video, and text)
  - **OpenRouter** (any model ID, including `:free` models + vision)
  - **Groq**, **Mistral AI**, **Together AI**, or **Any Custom OpenAI-Compatible Endpoint** (Ollama, LM Studio, DeepSeek, etc.)
- **AI Inside the Book Editor**: Generate and append new questions (MCQ, Notebook with solutions, or Prompt-Only Notebook) directly while editing any book.
- **Auto-Tagging**: Automatically tag books and classify questions by topic and difficulty.
- **LaTeX-Safe JSON Importer + KaTeX Rendering**: Auto-detects common quiz JSON schemas, repairs unescaped LaTeX backslashes (like `\frac`, `\log`, `\sin`), and renders mathematical notation cleanly with KaTeX.

### 🎨 Warm Paper & Ink Design
- Light **Warm Paper** (`#f3f0ea`) and inverted **Dark Ink** (`#141413`) themes.
- Crisp `Newsreader` serif stems paired with `Inter` UI controls and smooth spring micro-animations.
- Custom animated modals and toast notifications.

---

## 🚀 Quick Start

No Node.js, bundler, or installation is required.

1. Download or clone this repository.
2. Open `index.html` directly in any modern browser (Chrome, Edge, Firefox, Safari) — or serve it locally:
   ```bash
   python3 -m http.server 8000


<img width="1915" height="1030" alt="image" src="https://github.com/user-attachments/assets/cdbccdf4-189e-4255-a56a-3fd36d1da60f" />
<img width="1917" height="1022" alt="image" src="https://github.com/user-attachments/assets/56b6bb7e-78f3-4b6e-93d3-d23dee75fc2a" />
<img width="1917" height="1025" alt="image" src="https://github.com/user-attachments/assets/09ef8592-779b-4d50-8a66-ae7229ad4ac8" />
<img width="1910" height="1022" alt="image" src="https://github.com/user-attachments/assets/61fdef58-6112-49a9-bd4d-d981d6955524" />
<img width="1910" height="1022" alt="image" src="https://github.com/user-attachments/assets/112d1bd2-7a29-4031-b175-f3e59a1a1686" />



