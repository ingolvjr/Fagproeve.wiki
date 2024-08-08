Each individual color object is responsible for keeping track of it's own points, color (RGB value) and Color names for each language

All the values of the color object is either public or has a public ReadOnly copy.

Only the object itself can directly alter its score, but does have public methods for altering them indirectly.

The color name list has to be in the order of the initial definition of the Language enum in QuizMaster.

The Color Objects set their own color on start based on the color value field.

All Color Objects listen to the QuizMaster to tell them when to reset their position.