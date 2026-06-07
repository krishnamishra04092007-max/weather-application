# Weather App

A clean, responsive, and interactive Weather Web Application built using vanilla JavaScript, HTML5, and CSS3. The application fetches real-time meteorological statistics from the OpenWeatherMap API based on user-inputted global cities.

---

## Features

- **Real-Time Data Retrieval:** Fetches live weather updates directly via asynchronous API calls.
- **Dynamic UI Rendering:** Dynamically instantiates and renders structural elements upon successful resolution of API queries without requiring page reloads.
- **Comprehensive Error Handling:** Gracefully intercepts incorrect search strings or empty submissions and displays custom alert blocks directly to the interface.
- **Intuitive Visual Cues:** Employs an internal algorithm to evaluate distinct weather condition codes (`weatherid`) and maps them to structural context emojis (e.g., ☀️, ⛈️, 🌧️, 🌨️).
- **Responsive Layout Architecture:** Styled natively utilizing CSS Flexbox to maintain typographic structural balance and centering across variable display viewpoints.

---

## Tech Stack & Architecture

- **Structure:** `HTML5` (Semantic elements including `<form>` and `<input>` fields)
- **Styling:** `CSS3` (Visual linear-gradients, `hsla` alpha transparencies, hover states, and Flexbox layouts)[cite: 3]
- **Logic Engine:** `Vanilla JavaScript` (`ES6+` Features: Destructuring, Async/Await syntax, Fetch API, Template Literals, and Event Handlers)[cite: 2]
- **Data Source:** `OpenWeatherMap API` (Current weather data endpoint)[cite: 2]

---

## Project Structure

```text
├── index.html     # Semantic structure of the search form and card layout container
├── style.css      # Custom structural styling, component layout presets, and typography 
└── index.js       # Core functional application logic, data formatting, and event handlers