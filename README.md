# 🗣️ Text-to-Voice App | Day 3 of 30

A simple, elegant web application that converts text into speech using vanilla JavaScript and the Web Speech API. Built as part of my 30-day JavaScript learning journey.

## 🚀 Live Demo
Check out the app here: [Live Link](https://stellar-dango-112512.netlify.app/)

## ✨ Features
- **Instant Speech:** Converts text to audio with a single click.
- **Custom UI:** A vibrant, user-friendly interface with a modern gradient design.
- **Pure JavaScript:** No external libraries or dependencies required.

## 🛠️ Technologies Used
- **HTML5:** Semantic structure.
- **CSS3:** Custom styling, Flexbox/Positioning, and Transitions.
- **JavaScript (ES6):** Logic and Web Speech API integration.

## 📖 How it Works
The app utilizes the browser's built-in `window.speechSynthesis` interface. 
1. The user types text into the `textarea`.
2. When the button is clicked, a new `SpeechSynthesisUtterance` object is created.
3. The browser processes the text and speaks it using the default system voice.

## 📂 Project Structure
```text
├── index.html
├── style.css
└── script.js
