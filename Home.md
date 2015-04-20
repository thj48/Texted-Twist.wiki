# Welcome to Text Twist

## Summary 
Text Twist is a spin off or modern day scramble. In this game you are given seven letters and a time limit ranging from 1-3 minutes to spell as many words as fast as you can. Every time hopefully reaching a new high score. So Get Ready, Get Set, Text Twist!!

## Game & How It Works

## Start Screen

This is the first screen you will see when the program is run.
.
![home](https://bitbucket.org/repo/rMR979/images/1626914111-home.PNG)
![home.PNG](https://bitbucket.org/repo/rMR979/images/1626914111-home.PNG)

If you click the option to play, letters will automatically be generated and you will see this screen below.
![game-running.PNG](https://bitbucket.org/repo/rMR979/images/3390454044-game-running.PNG)

To submit a word you click on each letter individually then click check word, you will receive points if its correct, and a negative one point if it's incorrect unless it was a word that was valid but re-entered.
You can use undo to remove the last letter or clear to clear out to reset input.
![indicator.PNG](https://bitbucket.org/repo/rMR979/images/3694803418-indicator.PNG)

At the end of the game a message box will appear indicating the amount of words you found. 
![endofgame.PNG](https://bitbucket.org/repo/rMR979/images/2558728711-endofgame.PNG) 

You can enter your name in the box as shown below if you would like to save your score and add it to the list of highscores.

![savescores.PNG](https://bitbucket.org/repo/rMR979/images/459475675-savescores.PNG)

To view the scoreboard you click on the view menu option and click on view scoreboard and the scoreboard will appear at the bottom of the application.

![scoreboard.PNG](https://bitbucket.org/repo/rMR979/images/2685971028-scoreboard.PNG)![scoreboard.PNG](https://bitbucket.org/repo/rMR979/images/2770831692-scoreboard.PNG)

## Options

### Timer

To change the timer settings go to the menu bar under options and select a different timer option
![timer.PNG](https://bitbucket.org/repo/rMR979/images/1679796419-timer.PNG)  

To enable or disable the reuse of letters go under the menu bar options a select reuse - enable or disable
![reuse.PNG](https://bitbucket.org/repo/rMR979/images/3645935129-reuse.PNG)

*Note: If the reuse letters is chosen the amount of possible words is not shown, where as when the reuse option is not selected the number of possible words ids shown as well as the words missed at the end. 
.
![allPossibleWords.PNG](https://bitbucket.org/repo/rMR979/images/3170339550-allPossibleWords.PNG)

##Dictionary Storage & Searched
Our project used a vector of strings to hold the initial dictionary and a binary search to find if a word existed. If we were computing the amount of possible words from a set of letters we found all of the possible permutations of those letters and compared them against the dictionary. If the word was found we put it into its on dictionary specifically for that came so that the search would be even faster.

##WOW Factor
The computation of how many possible words existed amongst the combination of letters in the non-reuse mode as well as the displaying of the words that were possible that the user may not have known or missed. When computing the amount of permutations for the reuse of letters it took to long so we decided to not find the possible amount of words when the reuse option for letters is enabled.

##Missing Features
The ability to reset the highscore board does not exist.

Have fun!
