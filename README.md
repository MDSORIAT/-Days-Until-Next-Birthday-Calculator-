# 🎂 Days Until Next Birthday Calculator (次の誕生日まで、あと何日？)

A simple, interactive web application built with HTML and JavaScript that calculates the exact number of days remaining until a user's next birthday. This project was created to practice JavaScript `Date` object manipulation and DOM interaction.

## ✨ Features

* **Interactive Date Selection:** Dropdown menus (`<select>`) to choose any birth month (1–12) and day (1–31).
* **Smart Year Calculation:** Automatically detects whether the selected birthday has already passed in the current year and adjusts the countdown to the following year accordingly.
* **Instant Result Display:** Dynamically updates the DOM to display the remaining days upon clicking the calculate button.

## 🛠️ Technologies Used

* **HTML5:** Structure and form elements (`<select>`, `<button>`).
* **JavaScript (ES6+):** `Date` object handling, time difference calculation in milliseconds, and DOM manipulation.

## 🚀 How to Run

1. Clone or download this repository to your local machine.
2. Open the HTML file (`25ーシャリアト-2.html` or `index.html`) directly in any modern web browser.
3. Select your birth month and day from the dropdown menus.
4. Click **「日数を計算」 (Calculate Days)** to see how many days are left until your next birthday!

## 🧠 What I Learned

* Working with JavaScript's built-in `new Date()` constructor and methods like `.getFullYear()`, `.getTime()`, and `.setFullYear()`.
* Converting millisecond differences into days using `Math.ceil()` / `Math.floor()` and `1000 * 60 * 60 * 24`.
* Handling conditional logic when a target date has already occurred in the current calendar year.
