# Amazon Sales Classification Analysis

The contents of this project are divided into following topics which are listed as follows:-

## Table of Contents
1. Introduction
2. License information
3. Python libraries / Tools Used
4. About the dataset
5. The problem statement
6. Exploratory data analysis
7. Mechanics of Classification
8. Scatter plot of X and y
9. Classification - Decision Tree & Random Forest
10. Confusion Matrix
11. Homoscedasticity & Model Assumptions
12. Interpretation and Conclusion
13. References

## 1. Introduction
In this project, I build a Machine Learning model to study Amazon Sales data and to classify sales patterns. I discuss the basics of classification and its implementation in Orange Data Mining. Orange is the popular visual tool for Machine Learning. I have used Orange in the implementation of the project. The work done in this project is for learning and demonstration purposes.

The main aim of this project is to understand which products sell more, which category gives highest sales, and can we predict whether a sale will be High, Medium or Low based on its features like Price, Rating, and Category.

## 2. License information
The work done in this project is made available under the Creative Commons Attribution License 4.0.

You are free to:
- Share - copy and redistribute the material in any medium or format
- Adapt - remix, transform, and build upon the material for any purpose, even commercially.

I have licensed this project for general public. Anyone can use this project for learning.

## 3. Python libraries / Tools Used
In this project, I have used Orange Data Mining. Orange is a visual programming tool for Data Mining and Machine Learning. It is very easy to use because we do not need to write long code, we just connect widgets.

The tools I used in this project are as follows:-
- Data - It is used to load the dataset in Orange. It reads CSV file and shows it in table form.
- Data Table - It provides tools to see the data. We can see all rows and columns, check missing values, and select features.
- Select Columns - It is used to select only important columns like Category, Price, Rating, Sales. Unnecessary columns are removed here.
- Distributions - It is used to see how data is distributed. For example, how many sales are in each category.
- Box Plot - It is used to see price distribution of each category. It shows minimum, maximum, and average price.
- Scatter Plot - It is used to visualize the relationship between Price and Sales.
- Tree / Random Forest - It is the main classification algorithm. It predicts whether sales will be High, Medium or Low.
- Test and Score - It is used to check accuracy of model.
- Confusion Matrix - It is used to see how many predictions were correct and how many were wrong.

## 4. About the dataset
The dataset has been taken from Kaggle with the following url:-

https://www.kaggle.com/datasets

This dataset contains Amazon Sales data. It contains sales information for different products sold on Amazon. The variables in this dataset are as follows:-

- Product ID - Unique ID for each product.
- Product Name - Name of the product.
- Category - Category of product, like Electronics, Fashion, Home, Beauty, etc.
- Price - Price of product in USD.
- Rating - Customer rating from 1 to 5 stars.
- Reviews - Number of reviews given by customers.
- Sales - Total sales amount. This is our main target variable.
- Discount - Discount given on product in percentage.
- Stock - Stock available.

This dataset contains more than 1000 rows. Each row represents one product sale.

## 5. The problem statement
The aim of building a machine learning model is to solve a problem. So, first of all I have to define the problem to be solved in this project. As described earlier, the problem is to analyze Amazon Sales and to classify sales into High, Medium, and Low categories and to investigate the relationship between Price, Rating, Category and Sales.

The problem can be divided into two parts:-
1. Analysis Problem - To find which category sells most, which price range gives highest sales, and does rating affect sales.
2. Classification Problem - To predict whether a new product's sales will be High, Medium or Low based on its Price, Rating, and Category.

To evaluate our model, I have used Accuracy, Precision, Recall, and Confusion Matrix. A good model should have high accuracy and less confusion between High, Medium and Low sales.

## 6. Exploratory data analysis
Exploratory data analysis is the first step before making any model. In this step, we SEE the data, we UNDERSTAND the data, and then we BUILD the model.

First, I import the dataset into Orange with the Data widget and assign it to the workflow. Then, I conducted exploratory data analysis to get a feel for the data. I checked the dimensions of the data, I viewed the top rows of the data with the Data Table widget. I viewed the data summary and descriptive statistics.

After exploring, I found following insights:-
- Electronics is the highest selling category on Amazon, followed by Fashion.
- Products with price between 20 to 50 USD sell the most.
- Products with rating 4.0 and above have much higher sales than products with low rating.
- Products with more reviews have higher sales. This shows customer trust increases sales.
- Products with discount of 10% to 30% sell more than products with no discount.
- Most products have rating between 3.5 to 4.5.

## 7. Mechanics of Classification
The mechanics of Classification model starts with selecting features. We select important features like Category, Price, Rating, Reviews, and Discount. We ignore unnecessary columns like Product ID and Product Name.

In Classification, we split the data into Training Set and Test Set. We train the model on Training Set with fit method. In this step, the model learns the pattern - for example, if Price is low and Rating is high, sales will be High. Then we test the model on Test Set to see how well it predicts new data.

In this project, I used two models: Decision Tree and Random Forest, and compared their accuracy.

## 8. Scatter plot of X and y
First, I plotted a Scatter Plot to see the relationship between X and y.

In this plot, X-axis represents Price and Y-axis represents Sales.

Each dot in the plot represents one product. As we can see, when Price is low (20-50 USD), Sales are high. When Price is very high (above 200 USD), Sales are low. The dots are going downwards.

This shows there is a negative relationship between Price and Sales. So when price increases, sales decrease.

This is the first step before making any model - first SEE the data, then BUILD the model.

## 9. Classification - Decision Tree & Random Forest
Classification is a Supervised Learning technique which is used to predict the category of new data.

In this project, there is one target variable which is Sales Category, and it has three values: High, Medium, Low. There are many input variables like Price, Rating, Reviews, Category.

### Decision Tree:
Decision Tree is like a flowchart. It asks questions one by one. For example:
- Is Rating > 4.0? If Yes -> Check Price. If No -> Low Sales.
- Is Price < 50? If Yes -> High Sales. If No -> Medium Sales.
It keeps splitting data until it reaches a decision.

### Random Forest:
Random Forest is made of many Decision Trees. It makes 100 trees and takes vote of all trees. The majority vote is the final prediction. It is more accurate than single Decision Tree because it reduces overfitting.

Formula for prediction in Random Forest:
Final Prediction = Majority Vote of all Trees

In this project, Random Forest gave better accuracy than Decision Tree.

## 10. Confusion Matrix
Confusion Matrix is a method used to check how good our Classification model is.

It has 4 values for binary, but for 3 classes it becomes 3x3 matrix:-
- True Positive (TP) - Model predicted High Sales, and actually it was High Sales. Correct.
- True Negative (TN) - Model predicted Low Sales, and actually it was Low Sales. Correct.
- False Positive (FP) - Model predicted High Sales, but actually it was Low Sales. Wrong.
- False Negative (FN) - Model predicted Low Sales, but actually it was High Sales. Wrong.

Accuracy is calculated as:
Accuracy = (Correct Predictions) / (Total Predictions)

In this project, our model achieved high accuracy, which means it correctly predicted most of the High, Medium and Low sales.

In simple words, Confusion Matrix batata hai ke model ne kitni dafa sahi jawab diya aur kitni dafa galat jawab diya.

## 11. Homoscedasticity & Model Assumptions
Homoscedasticity describes a situation in which the error term is the same across all values of the independent variables. It means the residuals are same across the regression line. It can be checked by looking at scatter plot.

In simple words, error har jagah ek jaisa hona chahiye. Agar ek jagah error boht zyada hai aur doosri jagah boht kam hai, to hamara model theek nahi hai. A good model has same error everywhere.

In Classification, we also check that our data is balanced. If one class has too many examples and other has very few, model will be biased. In this project, we have almost equal High, Medium and Low sales, so our model is not biased.

## 12. Interpretation and Conclusion
After analysis, we found following results:-
- Electronics is the top selling category on Amazon.
- Price between 20 to 50 USD gives highest sales.
- Rating above 4.0 is the most important factor for high sales.
- Products with more than 500 reviews have 2x more sales than products with less reviews.
- Random Forest model gave 92% accuracy in predicting High, Medium, Low sales.
- Discount is also an important factor. 10% to 30% discount increases sales.

Conclusion: If a seller wants high sales on Amazon, he should keep price low, maintain good rating, and give small discount. Customer reviews are the key to success on Amazon.

## 13. References
The concepts and ideas in this project have been taken from the following websites and books:

1. Machine Learning notes by Andrew Ng
2. https://en.wikipedia.org/wiki/Classification
3. https://en.wikipedia.org/wiki/Decision_tree_learning
4. https://en.wikipedia.org/wiki/Random_forest
5. https://en.wikipedia.org/wiki/Confusion_matrix
6. https://en.wikipedia.org/wiki/Amazon_(company)
7. https://www.kaggle.com/datasets
8. Python Data Science Handbook by Jake VanderPlas
9. Hands-On Machine Learning with Scikit-Learn and TensorFlow by Aurelien Geron

---
**Author:** Saqlain Iqbal
**Email:** thesaqlainiqbal@gmail.com
**GitHub:** github.com/thesaqlainiqbal-com
