The QuizMaster is the central part of this application as it handles the answer validation, active language and feedback (visual and auditory)

The QuizMaster first validates that there are no duplicate color objects (in case of human error), it then goes on to choose a random color from a list of colors dynamically set by getting all the color objects in the scene to be the "correct" answer and displays the color name that corresponds to the active language.

When the user submits a color object to the designated area the QuizMaster checks whether it's the correct object (note: it does not check the color name or value of the submitted object). If it is the correct object it tells the correct object to increment it's own score or decrement the correct object's score. The QuizMaster then tells the color objects to rest their position and chooses a new correct answer.

Each time a color object reaches a score of 3 the QuizMaster.

The game is over when all color objects reach 3 points and will change the text on the billboard and play a sound to notify the player they've completed the game.

The methods for submitting an answer and setting the active language are public

The QuizMaster is a singleton so it can be called at runtime by using "QuizMaster.Instance"