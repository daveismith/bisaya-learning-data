# Bisaya Learning Data Repository

This repository contains the vocabulary, numbers, and game configuration for the Bisaya Learning Game iOS app. 

## Structure

- `vocabulary.yaml` - Bisaya vocabulary words with English translations
- `numbers.yaml` - Bisaya numbers (0-100)
- `games/wordle-config.yaml` - Configuration for the Wordle-style game
- `games/hangman-config.yaml` - Configuration for the Hangman game

## For Tutors

This repository can be customized for each student:

1. **Fork or clone this repository** for your student
2. **Edit vocabulary.yaml** to add or remove words you've covered in lessons
3. **Edit game configurations** to adjust difficulty and challenge settings
4. **In the iOS app**, enter your repository URL in Settings → Configure Data Source
5. **Tap Refresh** in the app to pull the latest content

### Example Repository URLs

If hosting on GitHub:
- `https://github.com/your-username/bisaya-learning-data-student-name`

## Vocabulary Format

Each vocabulary entry has:
- `word` - The Bisaya word
- `translation` - English translation
- `partOfSpeech` - Type of word (noun, verb, adjective, etc.)
- `difficulty` - Level (easy, medium, hard) - used by games to filter content

## Numbers Format

Numbers map Bisaya written forms to numeric values. Used in the Number Quiz game.

## Game Configuration

Each game config file controls:
- How many attempts/wrong guesses are allowed
- How many hints the player gets
- Which difficulty levels to focus on
- How many words per game session

Feel free to adjust these based on your student's learning pace!

## Sharing with Students

Students configure the app with your repository URL. They can:
- Switch between different versions (your repo URL vs other tutors' repos)
- Refresh to get latest content you've added
- Track progress within the app

The app caches content locally, so students can play offline using the last fetched data.
