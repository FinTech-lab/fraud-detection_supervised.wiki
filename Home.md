# Welcome to the fraud-detection_supervised wiki!

## Background
This project has been focused on the ad hoc problem of risk management in online consumer finance stemming from the recent Chinese Internet finance market. Different from the traditional credit card banking environment, the online consumer finance utilizes the "real-time" online credit approval criteria for those who cannot apply for a credit card due to credit or age limits, or someone who just desire a bunch of quick money. The relatively loose design of such products via smart phone app target at consumers of "predator borrowing", hence it is critical for the financial insitutions to charge a super high interest rate (over 20% annually) to compensate for the potential losses, leading to "predator lending". The "predator borrowing" - "predator lending" cycle exacerbates the credit relationship between the financial institutions and consumers. Thus, risk management, especially fraud detection, is way more important within the app-based online consumer finance sector than the old school credit card retail banking sector.

## Challenges of fraud detection in online consumer finance
### 1. Concept drift
Concept drift indicates the fact that consumer behavior changes over time due to some obvious (i.e. national-wide news like a suden increase in interest rate) or obscure reasons (i.e. ad hoc personal preference change). A static model cannot catch such change so that the results might be compromised.
### 2. Skewed dataset
The amount of fraud is very few comparing with the normal users, which blinds the classifer during the supervised training process.
### 3. "Big data" prevents real-time detection
When the training data size is super large that cannot fit in the memory of a normal computer, it would take days of time to train a model. One might think that a distributed big data platform like Hadoop or Spark will solve the problem, however it might still takes quite a few time to train the model when the data size is extremely large. Moreover, it is more expensive to implement such a system.



## Methods
### Old-school fashion fraud detection system - Static framework
The newest _K_ data chunks are used to train the model which will be set as a "permenent" classifer to forecast the future.
![](https://image.ibb.co/bDx0G5/1.png)


### EasyEnsemble - Skewed & big data? Nailed it!
As to a rapid development online consumer finance institution, the data size is extremely large during normal intraday business. However the portion of frauds are relatively small. EasyEnsemble is a de facto oversampling method to deal with unbalanced data set. Specifically, EasyEnsemble implements boostraping technique to undersample the majority classs to the same scale as the minority class. This portion of majority class will be combined with all the available minority class to train a submodel, which is the same mechanism of a single undersample method. The process will be repeated _n_ times to generate an ensemble. In other words, the minority class has been used _n_ times when the training is done.



### Incremental learning - Update framework
The updating approach adapts to changing environment by forgetting chunks at a constant rate. The last _M_ models are stored and used in a weighted ensemble based on exponential decay. EasyEnsemble has been applied before training process.
The example below is the case of  _K_=3 and _M_=4. For each new chunk a model is trained on the _K_ latest chunks. Single models are used to predict the following chunk or can be combined into an ensemble.
![](https://image.ibb.co/hSLZ9Q/3.png)

### Incremental learning - Forget framework
For each latest available data chunk, a model is created by keeping all previous fraudulent events and a small set of genuine events from the last _K_ chunks (_K_=2 in this case). Single models are used to predict the following chunk or can be combined with previous _M_ models into an ensemble ( _M_=4 in this case) based on exponential decay.
![](https://image.ibb.co/mz06Ok/4.png)