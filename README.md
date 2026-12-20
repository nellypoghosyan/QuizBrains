# QuizBrains — Flashcards & Quiz Generator

A Python command-line study tool for creating flashcards and practicing active recall. It stores flashcards and quiz history in plain text files, with no external packages or database required.

## Features

- Create, update, delete and list flashcards.
- Practice with shuffled multiple-choice questions or written answers.
- Receive immediate feedback and an automatic quiz score.
- Save and reload flashcards and record quiz attempt history.
- Validate empty flashcard entries and menu selections.

## Quick start

Install Python 3, open the **project root** in Terminal or VS Code, and run:

**macOS / Linux**

```bash
python3 source/main.py
```

**Windows**

```powershell
python source/main.py
```

The app opens an interactive menu. A small sample deck of countries and capitals is included so you can try the quizzes immediately.

```text
=== Flashcards & Quiz Generator ===
1. Add flashcard
2. Edit flashcard
3. Delete flashcard
4. List flashcards
5. Quiz (multiple choice)
6. Quiz (open answer)
7. Show quiz history
8. Save and exit
```

## Project structure

| File | Purpose |
|---|---|
| `source/main.py` | Main menu and application flow |
| `source/flashcards_functions.py` | Add, edit, delete and display cards |
| `source/quiz_functions.py` | Randomized quizzes, feedback and scoring |
| `source/file_manager.py` | Load and save cards and quiz history |
| `data/flashcards.txt` | Sample deck, stored as term/definition pairs |
| `data/quiz_stats.txt` | Local history, automatically generated when a quiz is completed |

## Data format

Flashcard example:

```text
Armenia | Yerevan
Japan | Tokyo
```

Quiz history records the score, percentage and timestamp. Local history is ignored by Git to avoid publishing personal study activity.

## Implementation

The program uses Python dictionaries, list operations, functions, loops, input validation, file handling, and random sampling. Written answers are matched without regard to capitalization or surrounding whitespace. Multiple-choice options are sampled from the existing cards; cards with identical definitions may produce repeated options.

## Author

Nelli Poghosyan — originally developed as a university coursework project.
