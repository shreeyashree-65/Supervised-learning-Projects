Provides the probability of a class using sigmoid fuction.

Cost function in logestic regression problem is **log loss** [Binary Cross Entropy]
cost(pridicted, actual), when predicted and actual are same then their log = 0, BEST CASE.

cost(pridicted, actual) = actual lable of 1 class - actual lable of another class

why not mse in Logistic Regression?
it creates a non-convex cost function, meaning gradient descent can get stuck in local minima instead of finding the best solution, and it doesn't properly penalize large errors in classification

Confusion metric
- accuracy
- recall = TP/divided by actual positives
- specificity = TN/divided by actual negatives
- precision = TP/sum of predicted positives

For diabetics data which is better recall or precision?
Recall  (sensitivity) is generally more crucial than precision because missing a diabetic patient (false negative) has severe health consequences, making it vital to catch all actual cases, even if it means more false alarms (lower precision).

For Spam classificatoin?
Precision is generally more crucial because minimizing false positives (legitimate emails marked as spam) is vital to user experience
F1 score, when both are equally importanat->
  2 * precision * recall / (preecision + recall)


  
