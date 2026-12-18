# Hangman-in-Python
Hangman in Python
A classic Hangman game you can play in your terminal. Guess the hidden word one letter at a time before the gallows is complete!

**Features**
ASCII-art gallows that progress with each incorrect guess
Six incorrect guesses per round
No penalty for repeated or invalid guesses
An embedded list of 9,894 English words, with words of 4–8 letters selected by default
Options for custom words, word lists, word lengths and random seeds
Play again after each round

**Requirements**
Python 3.10 or newer
No third-party packages required

**Getting started**
Download hangman.py
or clone this repository and open its folder.

Open a terminal in that folder.

Run the game:

python hangman.py
On macOS or Linux, you may need to use python3 hangman.py. On Windows, py hangman.py is another option.

**How to play**
The game picks a word and displays a blank for each letter.
Type a single letter and press Enter. Correct guesses reveal all occurrences of that letter.
Win by revealing the whole word before making six incorrect guesses.
Type QUIT, exit, :q or q! to leave. The letter q is a normal guess.
After a completed round, enter y to play again or press Enter to stop.

**Command-line options**
Option	Description
--word WORD	Use a specific word for the first round.
--word-file FILE	Use a custom word list, with one word per line.
--min-length N	Set the minimum word length (default: 4).
--max-length N	Set the maximum word length (default: 8).
--seed N	Seed the random word picker for reproducible selection.
--one-round	Exit after one round.
--help	Show the built-in help message.

**Examples**
# Play a single round
python hangman.py --one-round

# Practice with a specific word
python hangman.py --word hangman --one-round

# Choose words between 6 and 10 letters long
python hangman.py --min-length 6 --max-length 10

# Use a word list from a file
python hangman.py --word-file words.txt

# Reproduce random word selection
python hangman.py --seed 42

hangman.py        # Game and embedded word list
words.txt         # Separate copy of the word list (optional)
README.md         # Project documentation

hangman.py
 is self-contained: 
words.txt
 is only needed if you choose to use it with --word-file.

