
** Train Test Split **

When to Use: It can be used for classification or regression problems and can be used for any supervised learning algorithm. Used for "sufficiently large" datasets to cover all common cases and most uncommon cases in the domain.
In addition to dataset size, another reason to use the train-test split evaluation procedure is computational efficiency. 

_In machine learning, Train Test split activity is done to measure the performance of the machine learning algorithm when they are used to predict the new data which is not used to train the model._

_We can use the train_test_split() method available in the sklearn library to split the data into train test sets._

#from sklearn.model_selection import train_test_split

Train Sets – Used to fit the data into your machine learning model
Test Sets – Used to evaluate the fit in your machine learning model

-> In most cases, the common split percentages are

Train: 80%, Test: 20% ,
Train: 67%, Test: 33% ,
Train: 50%, Test: 50% 

-> Random Forest is a classifier that contains a number of decision trees on various subsets of the given dataset and takes the average to improve the predictive accuracy of that dataset. It controls over-fitting. It performs better results for classification problems

-> numpy.ravel(a, order='C')

Ravel() is a built-in function in the NumPy module that accepts an array-like element as a parameter and returns a flattened 1D view of the input array.


