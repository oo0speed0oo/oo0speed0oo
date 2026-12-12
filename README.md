# Hi, I'm Michael 👋

📍 **Saitama, Japan** | 🛠️ **PHP, Python & iOS developer** | 🎓 **B.A. Computer Science** | 🟢 **Open to work**

I'm a CS graduate and English teacher who has lived in Japan for 15 years. I build tools that solve my own problems, then share them: tools for my school, my students and myself: a student portal with real users, a voice-recording studio, a JLPT study app, and **private, local-first AI tools** that run on my own Linux box and send nothing to the cloud.

**Residence status:** Spouse of a Permanent Resident (永住者の配偶者等). No work restrictions and no visa sponsorship needed.

> 🇯🇵 **日本語での自己紹介**
> はじめまして、マイケルです。埼玉県在住で、日本に住んで15年になります。コンピューターサイエンスの学位を持つ英語講師で、自分の困りごとを解決するためのツールを作っています。最近は、Ollama（ローカルAI）を使って、データを外部に送らず自分のパソコンだけで動くツールを作っています。現在、日本でバックエンド、ツール開発、iOS開発の仕事を探しています。在留資格は「永住者の配偶者等」で、就労制限はありません。日本語はJLPT N4レベルで、N3を目指して勉強中です。

**👉 [Portfolio page with demos and screenshots](https://212english.com/portfolio/recruiter.html)** · [All projects](https://212english.com/portfolio/)

![Python](https://img.shields.io/badge/-Python-3776AB?style=flat-square&logo=python&logoColor=white) ![Swift](https://img.shields.io/badge/-Swift-FA7343?style=flat-square&logo=swift&logoColor=white) ![SwiftUI](https://img.shields.io/badge/-SwiftUI-006ED3?style=flat-square&logo=swift&logoColor=white) ![PHP](https://img.shields.io/badge/-PHP-777BB4?style=flat-square&logo=php&logoColor=white) ![Flask](https://img.shields.io/badge/-Flask-000000?style=flat-square&logo=flask&logoColor=white) ![Ollama](https://img.shields.io/badge/-Ollama-000000?style=flat-square) ![Linux](https://img.shields.io/badge/-Linux-FCC624?style=flat-square&logo=linux&logoColor=black) ![Git](https://img.shields.io/badge/-Git-F05032?style=flat-square&logo=git&logoColor=white) ![Xcode](https://img.shields.io/badge/-Xcode-147EFB?style=flat-square&logo=xcode&logoColor=white)

## ⭐ Start Here

### 🏫 [212english-website](https://github.com/oo0speed0oo/212english-website)
The student portal I built and run for my English school. About 20 students use it for homework, tests and practice, in English and Japanese. Teachers get a results page with progress, scores and mistakes.
*PHP on WordPress · JavaScript · CSV and JSON content*
**What it shows:** a real product with real users that I build, run and fix myself: roles, per-student progress rules, one-time tokens (nonces), and content that changes without code changes.

### 🎙️ [212-recording-studio](https://github.com/oo0speed0oo/212-recording-studio)
A tool for recording my own voice for the school's phonics pages. A browser teleprompter detects when I stop speaking, then the program cuts one long recording into named files, evens out the loudness, and lets me check each one before it goes on the site.
*Python · numpy · JavaScript · ffmpeg · automated tests*
**What it shows:** audio processing, settings that are saved, nothing is ever deleted, and tests that run with no microphone.

### 📚 JLPTPrep: one study app on three platforms
About 2,700 real N5 and N4 questions (vocabulary, kanji, verbs, grammar), loaded from CSV files.
- 🌐 [**JLPTPrep-Web**](https://github.com/oo0speed0oo/JLPTPrep-Web) (Flask) with unit filters and wrong-answer logging. [Try a browser copy](https://212english.com/portfolio/jlptprep-demo.html)
- 📱 [**JLPTPrep**](https://github.com/oo0speed0oo/JLPTPrep) for iPhone (Swift, SwiftUI)
- 🖥️ [**JLPTPrep-Desktop**](https://github.com/oo0speed0oo/JLPTPrep-Desktop) (Python, Tkinter), where the idea started

## 🧰 Python and Local AI Tools

These run on my own machine and use a local AI model through Ollama.

### 🎬 [reel2txt](https://github.com/oo0speed0oo/reel2txt)
Paste a video, post, web page, PDF or Reddit link. It downloads it, transcribes the speech (English and Japanese), reads on-screen text with OCR, summarizes it and files it into my projects. Private, runs over Tailscale.
*Python · yt-dlp · faster-whisper · ffmpeg · Playwright · Ollama · systemd*

### 🎯 [job-scout](https://github.com/oo0speed0oo/job-scout)
A job-search dashboard that runs on my own machine. It reads each posting with a local model and sorts jobs into Yes, Maybe and No by my own rules. It never applies or logs in for me.
*Python (standard library only) · SearXNG · Ollama*

### 🔎 [search-helper](https://github.com/oo0speed0oo/search-helper)
A local AI research helper. I approve the search queries, then it searches, reads and rates pages and writes an action plan with sources. Page text is treated as data, and pages that try to instruct the AI are flagged. It has offline tests with a fake AI and fake search.
*Python (standard library only) · Ollama · SearXNG*

### 🗂️ [web-archive-tools](https://github.com/oo0speed0oo/web-archive-tools)
Eight small tools for archiving articles and extracting text from images and PDFs, with Japanese and English OCR. They resume where they stopped.
*Python · Tkinter · Tesseract*

## 🎮 Built for My Students

- 🎒 [**ELSC Game**](https://github.com/oo0speed0oo/elsc-game): "Beat the noise, pass the test." A top-down, Zelda-style game with online high scores. [**▶ Play in your browser**](https://oo0speed0oo.github.io/elsc-game/) *(Python, pygame)*
- 🤼 [**Home Wide Wrestling**](https://github.com/oo0speed0oo/home-wide-wrestling): a NES-style wrestling game with four wrestlers, three arenas and chiptune music. [**▶ Play in your browser**](https://oo0speed0oo.github.io/home-wide-wrestling/) *(Python, pygame)*
- 👻 [**Doodle Alive**](https://github.com/oo0speed0oo/doodle-alive): draw a monster on a worksheet, snap a photo, and watch it come alive. Runs fully in the browser, and photos never leave the device. *(HTML, JavaScript)*
- 🎯 [**Bingo-Game**](https://github.com/oo0speed0oo/Bingo-Game): classroom bingo with picture cards and a text-to-speech caller, used in English classes. *(Python, Kivy)*

## 📱 More iOS

- 🏘️ [**NeighborhoodSkout**](https://github.com/oo0speed0oo/NeighborhoodSkout): map your block and remember your neighbors: houses, residents, roles, birthdays. *(Swift, SwiftUI)*
- 🌸 [**Hanako**](https://github.com/oo0speed0oo/Hanako): an early SwiftUI experiment, a friendship reminder app.

## About Me

- 🎓 B.A. Computer Science, Iona College (New York)
- 🧑‍🏫 English teacher at 212 English, Saitama (2015 to now), building learning tools for my own students
- 📈 Content creator with 400,000+ followers: managed analytics, growth and platform tools
- 🖥️ Background in IT support before moving to Japan
- 🗣️ English (native), Spanish, Japanese N4 (studying for JLPT N3)

## What I'm Looking For

I'm not looking to move to Japan. I'm already here, fully committed, and ready to contribute to a team. I'm looking for **junior backend, tools or iOS developer roles in Japan** (full-time).

## Connect

[![Email](https://img.shields.io/badge/-Email-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:mpfx01@gmail.com) · mpfx01@gmail.com

---

> "I build tools to solve my own problems, then share them."
