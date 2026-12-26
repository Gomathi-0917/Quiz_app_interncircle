# Quiz App (Flutter)

A colourful 10-question multiple-choice quiz built with Flutter. It covers the full game loop: ask, answer, score, finish and restart. The topic is Flutter and Dart basics.

## Features
- 10 multiple-choice questions, kept in a separate list
- Progress bar showing the current question
- Green for the correct answer and red for a wrong choice
- Further taps are ignored once a question is answered, so no double scoring
- Next button, which becomes "See results" on the last question
- Results screen with the score out of 10 and a message
- Try again button that resets the quiz
- Curved gradient headers and colourful option cards

## How it works
- A `Question` class stores the text, the options and the correct answer index.
- The state keeps the current index, the score and the selected option (`int?`, where null means not answered yet).
- After a tap, the correct option turns green and a wrong choice turns red.
- After the last question, the results screen shows the score.
- Try again resets the index, score and selection.

## Run it
1. Open [dartpad.dev](https://dartpad.dev)
2. Create a new Flutter snippet and paste the code from `main.dart`
3. Click **Run**

## Testing
Played through with all correct answers (10/10), all wrong answers (0/10) and a mix, and checked that the score is correct each time.

## What I learned
- Modelling data with a class and a list
- Tracking state with setState
- Conditional UI for feedback
- Resetting state to restart the app

## Built with
Flutter and Dart
