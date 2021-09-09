Welcome to the NotesForML wiki!
->Training data is the data based on which a hypothesis or the general line is drawn and testing data can be used for verifying the accuracy of the hypothesis

->Bias Variance Tradeoff- poor prediction result produced due to overfitting.

->Cross validation: allows to compare different ML methods and get a sense of how well they work in practice.

General practice:
Step1:estimating the parameters using some of the data, ie)deciding the shape of the curve(line) for prediction is called training the algorithm.

Step 2:Evaluating the alg using the other half of the data, to determine if the curve is predicting the right value ie)testing the algorithm.
 Ideally, 75% of data can be used for training and 25% of the data can be used for testing.


In Cross-validation, to decide which 25% and 75% of data have to be chosen for the training and test data the cross-validation mechanism used all possible combinations ie)taking the 25% from the first half, then the second half, and in the end the last half, so on. 
The above can be done across different methods and we can decide the best ML all based on this.

Dividing the data into four blocks for cross-validation is called 4 block cross-validation.

if each sample is tested individually(ie)Separate block then it is called as leave one out cross-validation.

Tuning parameter- used mainly in ridge regression can be found using 10 fold blocks.