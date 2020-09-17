### My Sudoku Solver App

This is a repo holding the code for [my first application](sudoku.rociogomez.com). The application will let you upload the image of a sudoku that has not been solved yet, and it will give you a solution. The image can be taken from a magazine or newspaper with your phone and uploaded directly to the app. You can turn the image if necessary, and then press the Solve button. 

For building this application I used four differnt parts:

1.  A function that processes an image, finds the sudoku grid in the image and exctracts the digits within the grid.
2.  Building and training a CNN model that predicts digits.
3.  An answer set program that solves the sudoku given the predicted digits, and their location in the grid.
4.  A Django web application constructed using the parts above.  
5.  Deploying the Django app in heroku. [Steps here](https://github.com/Rociogomezbardon/web_sudoku_solver/wiki/deploying-django)
