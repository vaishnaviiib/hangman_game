# hangman_game
import random 

word_bank = ["chocolate", "dubai", "japan", "alice", "game"]
word = random.choice(word_bank)

# guessedWord is a list, list is being multiplied by length
guessedWord = ['_'] * len(word)

# guesses for user
attempts = 10

while attempts > 0:
    #joins the strings in guessedWord list 
    print ("\nCurrent word: " + " ".join(guessedWord))
    guess = input("Guess a letter: ").lower()

    # checks if guessed letter is in word
    if guess in word:
        # loops through whole word
        for i in range(len(word)):
            #position of letter in word is set to position of letter in guessedWord
            if word[i] == guess:
                guessedWord[i] = guess
                print("Correct!")
    else:
        attempts -= 1
        print("Wrong! Attempts left: " + str(attempts))

    if '_' not in guessedWord:
        print("\nCongratulations!! You guessed the word: " + word)
        break
    
    # don't need break since attempts will equal 0
    if attempts == 0 and '_' in guessedWord:
        print("\nYou've run out of attempts! The word was " + word)

