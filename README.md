GroupWork.R



Dataset

* To download dataset, click on link provided in R file next to "Download:"
* Extract dataset to working directory



Working Directory

* To set working directory, type: setwd("your/path/here")



Step 1: Load required libraries

* This step allows for enhanced data manipulation using the "dplyr" package



Step 2: Set working directory and data path

* This step establishes the path that R uses to look for files and save outputs



Step 3: Load metadata files

* This step loads the data files that describe the dataset's structure



Step 4: Extract Mean and Standard Deviation Features

* This step removes extraneous data, providing only mean and standard deviation statistics from the measurements



Step 5: Load and process training data

* This step loads and combines the training data files



Step 6: Load and process test data

* This step loads and combines the test data files



Step 7: Combine training and test data sets

* This step merges the training data and test data into one dataset



Step 8: Add descriptive activity names

* This step changes the numeric activity code numbers in the combined dataset to descriptive names



Step 9: Create tidy dataset with averages

* This step reduces multiple measurement observations to a single average



Step 10: Save the tidy dataset

* This step saves the tidy dataset to a .txt file



Result Verification:

* Run the following commands to verify results:
* dim(tidy\_data)
* colnames(tidy\_data)\[1:5]
* table(tidy\_data$subject)
* table(tidy\_data$activity)
* summary(tidy\_data\[, 1:5])



Reflection Question Answers:



1. All data is being cleaned and organized, so the split in data is unnecessary.



2\. 347 302 341 317 302 325 308 281 288 294 316 320 327 323 328 366 368 364 360 354 408 22  23  24  25  26  27  28  29  30 321 372 381 409 392 376 382 344 383 



3\. Only summary statistics were needed for the project, so only mean and standard deviation were selected. These statistics tell us that the data is too extensive to keep every individual observation listed.



4\. For data to be "tidy", each variable should be in one column, each different observation of that variable should be in a different row, and each kind of variable should have one table. Our final tidy\_data dataset follows this by putting each measurement in a different column, each observation of the measurements in a different row, and each measurement gets its own table. 



5\. One row in the dataset is all of the data of a specific activity that a subject has performed and recorded. A single value in one of the measurement columns represents the mean or the standard deviation of all of the recorded observations of a subject for that particular measurement.

