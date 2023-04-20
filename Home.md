Leverage NLP and Data Analysis on Public Tweet Sentiment and Crime Data
Members: Xuhan Zhao, Yiwei Wang, Omar Abu-Rub   
School: Georgia Institute of Technology, Atlanta, Georgia, USA

# Summary 
The project explored the potential of social media for crime prediction. By analyzing crime-related tweets and comparing with actual crime data, we found evidence that support positive correlation between crime-related tweets and city crime rates. The project suggests that social media can provide valuable insights to law enforcement agencies and local government which enables them to take proactive measure to prevent crime. We ran three different models on the data: Lasso Regression, Gaussian Naives Bayes, and K-Nearest Neighbors. With our evaluation, Lasso Regression model has the lowest MSE which means best performance among the three models on both the Los Angeles Dataset and the Boston Dataset.

# Results
Evaluation of models' performances is conducted using mean squared error (MSE) and accuracy when an error of $\epsilon$ is allowed, which means the predictions is considered to be true if our prediction falls in the range of [ground truth - $\epsilon$ * ground truth, ground truth + $\epsilon$ * ground truth] and false otherwise ($\epsilon = 0.05, 0.1, 0.2$).

| Los Angeles Dataset| Accuracy with $\epsilon=0.05$ | Accuracy with $\epsilon=0.1$ | Accuracy with $\epsilon=0.2$ | MSE |
| :---: | :---: | :---: | :---: | :---: |
| Lasso Regression  | 0.54794  | 0.68493  | 0.87671  | 32567.11986  |
| Gaussian Naive Bayes  | 0.52055  | 0.78082  | 0.87671  | 34938.24657  |
| K-Nearest Neighbors  | 0.41096  | 0.68493  | 0.86301  | 34196.61432  |

| Boston Dataset| Accuracy with $\epsilon=0.05$ | Accuracy with $\epsilon=0.1$ | Accuracy with $\epsilon=0.2$ | MSE  |
| :---: | :---: | :---: | :---: | :---: |
| Lasso Regression  | 0.23287  | 0.58904  | 0.90410  | 2340.16571  |
| Gaussian Naive Bayes  | 0.43836  | 0.71233  | 0.91781  | 38243.83562  |
| K-Nearest Neighbors  | 0.19178  | 0.56164  | 0.89041  | 2597.03342  |

# Write-up
link to write-up pdf: [write-up pdf](https://github.com/sherryxzhao/CSE8803IUC/blob/cc63f681a0d0cb8e5090ef0edacf9ad74d59c778/IUC_finalreport.pdf)

# Software
link to software tar-ball files: [zipped software file](https://github.com/sherryxzhao/CSE8803IUC/blob/0cb03c337e0375864414c9dd6eae0b79e4de3990/IUCProject.tar.gz)

# Presentation Material
link to poster: [poster pdf](https://github.com/sherryxzhao/CSE8803IUC/blob/45adb25cc4a8c020cc2e83b7f4ab75693389fa59/IUCProject%20Poster.pdf)
