Hello @mentosforgithub,

Your program has some issues. I've made some comments below. I recommend you make some improvements and come to office hours so that I can improve your grade. You may find your grade on CourseWeb.

The requirements stated that the program should execute 5 visitors. The program only executes 4.

There are several issues with the messages printed to the console:
* Welcome message is not printed.
* Missing punctuation.
** Visitor type message.
** Visitor destination message.
** Visitor left message.
* "Visitor 1 did like Downtown!" should end with a period not with a exclamation point.
* An extra string is printed between the destination message and the appraisal message.

It's possible for the visitor to leave on the first iteration.

Not enough comments in either the application code or the test code.

A great opportunity to practice polymorphism with the visitor classes was missed. They could have each implemented an interface and it would have made the tests much cleaner.

Methods missing tests:
* The GeneratePlace method.
