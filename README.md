📘 Quiz App – Interactive Web Quiz Game (HTML, CSS, JavaScript) live link here:- https://dheerajprajapati33.github.io/quiz-app-game/

A fully responsive and interactive Quiz Application built using HTML, CSS, and JavaScript, with live questions fetched from an online API (Open Trivia DB).
This project includes features like category selection, difficulty modes, timer per question, and dark/light theme toggle.

🚀 Features
✔ 1. Start Quiz Interface

Users can choose:

Category (Web Development, Math, General Knowledge, etc.)

Difficulty (Easy, Medium, Hard, or Any)

Number of questions
Then begin the quiz with a single click.

✔ 2. Fetch Questions from Online API

The app connects to the Open Trivia Database API, retrieves questions dynamically, and displays them with randomized options.

No backend required — the quiz runs fully in the browser.

✔ 3. Timer Per Question

Each question includes a 15-second countdown timer:

If the user does not answer in time → marked incorrect

Correct option is automatically highlighted

Timer resets on every question

This makes the quiz more challenging and fun.

✔ 4. Dark / Light Theme Toggle

A toggle button allows users to switch themes:

🌙 Dark Mode (default)

🌞 Light Mode

The theme is saved using localStorage, so it stays even after page reload.

✔ 5. Score Tracking

The app tracks:

Total correct answers

Current score while playing

Final score at the end

✔ 6. Responsive UI

The layout adjusts automatically for:

Mobile

Tablets

Desktop

Uses flexible CSS + modern layout techniques.

🧠 How It Works (Step-by-Step)
1️⃣ User selects quiz settings

The user selects:

Category

Difficulty

Number of questions
These preferences are used to build the API URL.
2️⃣ Fetching questions from API

JavaScript sends a request like:

https://opentdb.com/api.php?amount=10&category=18&difficulty=medium&type=multiple


The API returns:

Question text

Correct answer

Multiple incorrect answers

3️⃣ Randomizing options

The app shuffles:

Correct answer

Wrong answers
So each question feels new every time.

4️⃣ Displaying questions one-by-one

The quiz screen shows:

Question

Four options (random order)

Timer

Current score

User clicks an option → script checks if it is correct.

5️⃣ Real-time feedback

After answering:

Correct answer turns green

Wrong answer turns red

Buttons disable

Score updates

“Next Question” button becomes active

6️⃣ Auto-marking on Timeout

If time reaches zero:

Question is marked incorrect

Correct option is shown

User cannot answer anymore

7️⃣ Showing Final Results

After all questions:

Total score

Total questions

Percentage

Message based on performance
are displayed.

User can restart quiz at any time.

🛠 Technologies Used
Technology	Purpose
HTML5	Structure & layout
CSS3	Styling, responsive design, theming
JavaScript (ES6)	Logic, API handling, timer, UI control
Open Trivia DB API	Online question fetching
🧩 Key JavaScript Concepts Used

fetch() API for online data

DOM manipulation

setInterval() for timer

Event listeners

LocalStorage (theme saving)

Array shuffling algorithm

Conditional rendering

🎮 Live Demo (optional)

You can upload the project to GitHub Pages using:
Settings → Pages → Deploy from main → /root

I can help set this up if needed.

📌 Conclusion

This Quiz App is a great example of:

Working with APIs

Creating interactive UI

Managing state (score, timer, question index)

Building responsive web projects

Using JavaScript to control all logic

Anyone can run the project by simply opening index.html in a browser.
