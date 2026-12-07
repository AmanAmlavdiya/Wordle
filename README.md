//Wordle source code.
''' c++

#include <iostream>
#include <string>
#include <vector>
#include <cstdlib>
#include <ctime>
#include <cctype>

using namespace std;

const int WORD_LENGTH = 5;
const int MAX_ATTEMPTS = 6;

// Function to convert word to uppercase
string toUpperCase(string word)
{
    for (int i = 0; i < word.length(); i++)
    {
        word[i] = toupper(word[i]);
    }

    return word;
}

// Function to display feedback
void checkWord(string secret, string guess)
{
    string result(WORD_LENGTH, ' ');
    bool used[WORD_LENGTH] = {false};

    // Check correct positions (Green)
    for (int i = 0; i < WORD_LENGTH; i++)
    {
        if (guess[i] == secret[i])
        {
            result[i] = 'G';
            used[i] = true;
        }
    }

    // Check correct letters in wrong positions (Yellow)
    for (int i = 0; i < WORD_LENGTH; i++)
    {
        if (result[i] == 'G')
            continue;

        for (int j = 0; j < WORD_LENGTH; j++)
        {
            if (guess[i] == secret[j] && !used[j])
            {
                result[i] = 'Y';
                used[j] = true;
                break;
            }
        }

        if (result[i] == ' ')
        {
            result[i] = 'X';
        }
    }

    // Display result
    cout << "\nFeedback: ";

    for (int i = 0; i < WORD_LENGTH; i++)
    {
        cout << guess[i] << "(" << result[i] << ") ";
    }

    cout << endl;
}

// Main function
int main()
{
    srand(time(0));

    vector<string> words = {
        "APPLE", "CRANE", "BRAIN",
        "HOUSE", "PLANT", "MOUSE",
        "GRAPE", "TRAIN", "WORLD",
        "STONE", "LIGHT", "SWEET"
    };

    string secret = words[rand() % words.size()];
    string guess;

    cout << "============================" << endl;
    cout << "       WORDLE GAME          " << endl;
    cout << "============================" << endl;

    cout << "\nGuess the 5-letter word.";
    cout << "\nYou have 6 attempts.";
    cout << "\nG = Green, Y = Yellow, X = Gray\n";

    for (int attempt = 1; attempt <= MAX_ATTEMPTS; attempt++)
    {
        cout << "\nAttempt " << attempt << "/6";
        cout << "\nEnter your guess: ";

        cin >> guess;
        guess = toUpperCase(guess);

        // Input validation
        if (guess.length() != WORD_LENGTH)
        {
            cout << "Please enter exactly 5 letters.";
            attempt--;
            continue;
        }

        bool valid = true;

        for (int i = 0; i < WORD_LENGTH; i++)
        {
            if (!isalpha(guess[i]))
            {
                valid = false;
                break;
            }
        }

        if (!valid)
        {
            cout << "Please enter only alphabets.";
            attempt--;
            continue;
        }

        // Display feedback
        checkWord(secret, guess);

        // Check winning condition
        if (guess == secret)
        {
            cout << "\nCongratulations! You guessed the word!";
            cout << "\nAttempts used: " << attempt << endl;

            return 0;
        }
    }

    cout << "\nGame Over!";
    cout << "\nThe correct word was: " << secret << endl;

    return 0;
}
