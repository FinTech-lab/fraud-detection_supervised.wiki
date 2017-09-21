# Welcome to the fraud-detection_supervised wiki!

## Background
This project has been focused on the ad hoc problem of risk management in online consumer finance stemming from the recent Chinese Internet finance market. Different from the traditional credit card banking environment, the online consumer finance utilizes the "real-time" online credit approval criteria for those who cannot apply for a credit card due to credit or age limits, or someone who just desire a bunch of quick money. The relatively loose design of such products via smart phone app target at consumers of "predator borrowing", hence it is critical for the financial insitutions to charge a super high interest rate (over 20% annually) to compensate for the potential losses, leading to "predator lending". The "predator borrowing" - "predator lending" cycle exacerbates the credit relationship between the financial institutions and consumers. Thus, risk management, especially fraud detection, is way more important within the app-based online consumer finance sector than the old school credit card retail banking sector.

## Challenges of fraud detection in online consumer finance
### 1. Concept drift
Concept drift indicates the fact that consumer behavior changes over time due to some obvious (i.e. news like a suden increase in interest rate) or obscure reasons (i.e. ad hoc personal preference change). A static model cannot catch such change so that the results might be compromised.
### 2. Skewed dataset
The amount of fraud is very few comparing with the normal users, which blinds the classifer during the supervised training process.
### 3. "Big data" prevents real-time detection
When the training data size is super large that cannot fit in the memory of a normal computer, it would take days of time to train a model. One might think that a distributed big data platform like Hadoop or Spark will solve the problem, however it might still takes quite a few time to train the model when the data size is extremely large. Moreover, it is more expensive to implement such a system.



## Methods
### Old-school fashion fraud detection system - Static framework
![](https://image.ibb.co/bDx0G5/1.png)


### EasyEnsemble - Skewed & big data? Nailed it!
![](https://image.ibb.co/d44GOk/2.png)


### Incremental learning - Update framework
![](https://image.ibb.co/hSLZ9Q/3.png)


### Incremental learning - Forget framework
![](https://image.ibb.co/mz06Ok/4.png)