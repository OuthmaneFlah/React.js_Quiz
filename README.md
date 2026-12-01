
# React.js Quiz

Interactive React quiz application built with React 18 and `json-server`, testing core React fundamentals with timed questions, instant answer feedback, score calculation, and high-score tracking.

## Features

- Interactive multiple-choice quiz powered by `useReducer` state management.
- Real-time countdown timer, progress bar, and instant right/wrong answer feedback.
- Dynamic points calculation and high-score persistence across quiz attempts.
- Mock REST API serving quiz questions from `data/questions.json` via `json-server`.

## Project Structure

```text
React.js_Quiz/
├── data/
│   └── questions.json   # Quiz questions dataset
├── public/              # Static assets
├── src/                 # React components and quiz logic
├── .gitignore
├── package.json
└── README.md
```

## Tech Stack

- **Frontend:** JavaScript (ES6+), React 18 (`react-scripts`), HTML5, CSS3
- **Mock API:** `json-server`
- **Testing:** React Testing Library, Jest DOM

## Prerequisites

Make sure you have the following installed:

- Node.js and npm
- Git

## Run Locally

### 1. Clone the Repository

```bash
git clone https://github.com/OuthmaneFlah/React.js_Quiz.git
cd React.js_Quiz
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Start the Mock JSON Server

Start `json-server` to serve the quiz questions on port `9000`:

```bash
npm run server
```

The questions API will be available at:

```text
http://localhost:9000/questions
```

> **Note:** Keep this terminal running while using the app, otherwise the frontend will fail to fetch the questions.

### 4. Start the React App

Open a **new terminal** in the project root and start the React development server:

```bash
npm start
```

The React frontend will be available at:

```text
http://localhost:3000
```
