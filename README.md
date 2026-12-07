Wordle Game Using C++
Mini Project Report / README
Project Title: Wordle -- A Word Guessing Game Using C++
Language: C++
Recommended Standard: C++17
Project Type: Console-based mini project
Submitted by: ____________________
Semester: B.Tech -- 3rd Semester
Submitted to: ____________________

1. Introduction
Wordle is a word-guessing game in which the player tries to identify a secret five-letter word selected by the computer. The player has a maximum of six attempts.
After each guess, the program provides feedback for each letter:
G (Green): The letter is correct and is in the correct position.
Y (Yellow): The letter exists in the secret word, but it is in a different position.
X (Gray): The letter does not match any unused letter in the secret word.
The purpose of this project is to implement the basic Wordle game using C++ programming concepts such as strings, loops, arrays, functions, conditions, vectors, and random number generation.

2. Objectives
Develop a simple interactive word-guessing game.
Practice C++ fundamentals through a practical application.
Use strings to store and compare words.
Use loops and conditional statements to control the game.
Implement feedback for exact and misplaced letter matches.
Validate user input and limit the number of attempts.

3. How to Play
Run the program.
The computer selects a random five-letter word from its word list.
Enter a guess containing exactly five alphabetic letters.
The program displays feedback for each letter:
G means correct letter and correct position.
Y means correct letter but wrong position.
X means the letter is not present (or has no remaining matching occurrence).
Continue guessing until the word is found or six valid guesses have been used.
If the word is guessed correctly, the player wins. Otherwise, the game reveals the secret word.
Note: Invalid inputs, such as words that are not five letters long or contain non-alphabetic characters, are rejected and do not consume an attempt.

4. Features
Random secret-word selection from a predefined word list.
Maximum of six valid guesses.
Case-insensitive input (guesses are converted to uppercase).
Letter-by-letter feedback using G, Y, and X.
Input length and alphabet validation.
Win and loss messages.
Console-based interface requiring no graphics library.

5. Source Code Structure and Explanation
The program is organized into the following parts:
5.1 Header Files
The program includes standard C++ headers:
iostream --- for console input and output using cin and cout.
string --- for storing and manipulating words.
vector --- for storing the list of possible secret words.
cstdlib --- for random-number functions.
ctime --- for seeding the random-number generator using the current time.
cctype --- for character operations such as converting to uppercase and checking alphabetic characters.

5.2 Constants
const int WORD_LENGTH = 5;
const int MAX_ATTEMPTS = 6;
These constants define the length of the secret word and the maximum number of attempts.

5.3 toUpperCase() Function
This function accepts a string, converts each character to uppercase using toupper(), and returns the converted string. This allows guesses such as crane and CRANE to be treated alike.

5.4 checkWord() Function
This function compares the player's guess with the secret word and displays the feedback.
It works in two passes:
It first checks exact-position matches and marks them as G.
It then searches for remaining matching letters in different positions and marks them as Y. A used array prevents the same letter occurrence in the secret word from being matched more than once.
Letters with no remaining match are marked as X.

5.5 main() Function
The main() function controls the overall game:
Initializes random selection.
Creates a predefined vector of five-letter words.
Selects one word at random as the secret word.
Displays the instructions.
Repeats input, validation, and feedback for up to six valid attempts.
Checks whether the guess matches the secret word.
Displays the win message or reveals the word after the attempts are exhausted.

6. C++ Concepts Used
Concept                    Use in the project
Variables                  Store the secret word, guess, and attempt number Constants                  Define word length and attempt limit Strings                    Store and compare words Vector                     Store the predefined word list Arrays                     Track matched letter occurrences Functions                  Separate conversion and feedback logic for loops                Iterate through letters and attempts if-else statements       Validate input and decide feedback Random number generation   Select the secret word Input/output               Read guesses and display results

7. Algorithm
Start the program.
Initialize the random number generator.
Store a list of five-letter words.
Select one word randomly as the secret word.
Set the attempt counter to one.
Ask the player to enter a five-letter guess.
Convert the guess to uppercase.
Validate the length and characters.
If invalid, ask again without using an attempt.
Compare the guess with the secret word.
Display G, Y, or X feedback for each letter.
If the guess equals the secret word, display a winning message and end.
If six valid attempts have been used, display the game-over message and reveal the word.
Otherwise, continue from Step 6.
End the program.

8. Sample Output
============================
       WORDLE GAME
============================

Guess the 5-letter word.
You have 6 attempts.
G = Green, Y = Yellow, X = Gray

Attempt 1/6
Enter your guess: START

Feedback: S(X) T(X) A(Y) R(Y) T(X)

Attempt 2/6
Enter your guess: CRANE

Feedback: C(G) R(G) A(G) N(G) E(G)

Congratulations! You guessed the word!
Attempts used: 2
The secret word and feedback shown in this sample are illustrative; the actual word is selected randomly.

9. Compilation and Execution
The program is intended for a standard C++ compiler supporting C++17.
Example using GCC:
g++ -std=c++17 wordle.cpp -o wordle
./wordle
On Windows, run the generated executable:
wordle.exe

10. Limitations
The word list is predefined in the source code.
The game is console-based and does not use graphical tiles.
The game is single-player.
The program does not maintain a persistent leaderboard or save game history.

11. Future Enhancements
Possible improvements include:
Displaying actual colored tiles in a terminal that supports ANSI colors.
Adding a larger word dictionary.
Adding difficulty levels.
Maintaining a score or statistics system.
Creating a graphical user interface.
Saving player results to a file.

12. Conclusion
The Wordle Game project demonstrates how fundamental C++ programming concepts can be combined to create an interactive application. It provides practice with strings, arrays, vectors, loops, functions, conditional statements, input validation, and random number generation. The project is suitable as a basic B.Tech C++ mini project and can be extended with additional features.

End of README