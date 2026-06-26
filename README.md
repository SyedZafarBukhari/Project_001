# Data Analysis Quiz

This project contains a simple browser-based quiz built in a single file: `index.html`.

The quiz uses HTML5, CSS3, and JavaScript in one standalone page. It does not require login, a server, or any external library.

## What The Quiz Does

- Shows 15 basic questions related to data analysis.
- Provides 4 multiple-choice options for every question.
- Requires the user to enter their name before submitting.
- Requires the user to select one option for every question.
- Calculates the user's marks after submission.
- Shows the final score out of 15.
- Highlights correct and wrong answers after completion.
- Saves completed quiz results in the browser.
- Displays saved result history at the bottom of the page.
- Provides a reset button to clear saved result history.
- Provides a restart button to reload the page and start again.

## How To Use

1. Open `index.html` in a web browser.
2. Enter your name in the name field.
3. Answer all 15 questions.
4. Click `Submit Quiz`.
5. View your marks and answer review.
6. Check the saved score history at the bottom of the page.

## Validation Rules

The quiz cannot be submitted unless:

- The user name field is filled.
- Every question has one selected answer.

If anything is missing, the page shows an error message and highlights the missing question.

## Scoring

Each correct answer gives 1 mark.

The maximum score is 15 marks.

After submission, the page shows the user's score and percentage.

## Answer Review

After the quiz is submitted:

- Correct answers are highlighted in green.
- Wrong selected answers are highlighted in red.
- For every wrong answer, the correct answer is shown below the question.

## Saved Result History

The quiz saves completed results in the browser using `localStorage`.

Each saved result includes:

- User name
- Marks
- Total marks
- Percentage
- Completion date and time

These results are shown in a table at the bottom of the quiz page.

## Reset History

The `Reset History` button clears all saved quiz results from the browser.

This does not delete or change the quiz questions.

## Restart The Quiz

The `Restart the Quiz` button refreshes the page so the user can start a new quiz attempt.

Saved result history remains available unless the user clicks `Reset History`.

## Files

- `index.html` - The complete quiz application.
- `README.md` - Explanation of the project and how it works.

## Run the Quiz online directly from the following Link
- https://daquiz.netlify.app/
