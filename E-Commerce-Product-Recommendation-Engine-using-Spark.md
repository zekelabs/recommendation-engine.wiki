* Collaborative Filtering with Spark - The base idea here is people who like similar items in past will like similar items in future.
* Spark MLlib implements Collaborative Filtering with ALE. We can use ALE provided by Spark to provide solution.

### Steps of development
* Load the sample data.
* Process & parse the input into the desired format for the MLlib ALS algorithm.
* Split the data into two parts - one for building the model (70%) and one for testing the model (30%).
* Run the MLlib ALS algorithm to build/train a user product matrix model.
* Predictions with the training data and store the results.
* Verify the model with the test data.

### Learning areas
* Don't have to go deep into ML for this, just the process of using it.
* This is a regular recommendation model & modeling has to be done every day compared to online recommendation model which requires processing every-time & is more ideal for very dynamic ( lot of behavior changes ) environment.   
* Designing data cleaning & doing the steps mentioned above will help us get this project done.

_Please note: Recommendation engine is mostly done using Spark MLlib or Mahout for Hadoop environment. Doing this in some other way will defeat the purpose._
  