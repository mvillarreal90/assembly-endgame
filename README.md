# 🧠 Assembly: Endgame

A fun and interactive word-guessing game built with React. Your mission: guess the hidden word before you run out of attempts — or risk letting Assembly take over the programming world.

---

## 🎮 Gameplay

* You have a limited number of guesses to uncover the hidden word.
* Each incorrect guess "eliminates" a programming language.
* Win by guessing all letters correctly.
* Lose if you run out of attempts.
* Get real-time feedback after each guess.
* Celebrate victories with confetti 🎉

---

## 🚀 Features

* ⚛️ Built with React (functional components + hooks)
* 🎨 Dynamic styling using `clsx`
* 🎉 Confetti animation on win (`react-confetti`)
* 🧠 Random word generation
* 💬 Contextual farewell messages
* ♿ Accessibility-friendly (ARIA live regions)
* 🔤 Interactive on-screen keyboard

---

## 🛠️ Installation & Setup

1. Clone the repository:

```bash
git clone https://github.com/mvillarreal90/assembly-endgame.git
```

2. Install dependencies:

```bash
npm install
```

3. Run the development server:

```bash
npm run dev
```

---

## 📦 Dependencies

* React
* clsx
* react-confetti

---

## 🧩 How It Works

* The game selects a random word using a utility function.
* User guesses letters via an interactive keyboard.
* Correct and incorrect guesses update the UI dynamically.
* Game state is managed using `useState`.
* Derived values determine win/loss conditions and UI updates.