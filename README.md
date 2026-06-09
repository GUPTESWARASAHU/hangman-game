# Hangman-game
A simple text-based Hangman game developed in Python.

## Features
- Random word selection
- 5 predefined words
- Maximum 6 incorrect guesses
- Input validation
- Win/Loss detection

## Concepts Used
- Python Lists
- Strings
- Loops
- Conditional Statements
- Random Module

Complete Flow 
Start
  ↓
Choose Random Word
  ↓
Display _ _ _ _ _
  ↓
Take User Input
  ↓
Valid Input?
 ├─ No → Ask Again
 └─ Yes
       ↓
Already Guessed?
 ├─ Yes → Ask Again
 └─ No
       ↓
Correct Guess?
 ├─ Yes → Reveal Letter
 └─ No → Increase Wrong Count
       ↓
Word Complete?
 ├─ Yes → Win
 └─ No
       ↓
Wrong Guesses = 6 ?
 ├─ Yes → Lose
 └─ No → Continue
