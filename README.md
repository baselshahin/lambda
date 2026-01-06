# mplementing a Serverless Architecture for the Café

## Task 1: Downloading the source code

In this task, the required source code for the serverless application was prepared locally.
The Lambda function files were organized and made ready for deployment in the following tasks.



#### Question 1: Why does the salesAnalysisReportDataExtractor.zip file have a package folder?



## Task 2: Creating the DataExtractor Lambda function in the VPC

### 1-Create a security group for the Lambda function with the following settings:

![serverless](./image/security1.png)

 Although the Lambda security group allows outbound traffic, inbound access remains restricted. AWS security groups are stateful, which means only response traffic to initiated connections is allowed, while unsolicited inbound connections are blocked.
![serverless](./image/security2.png)


### 2-Update the DatabaseSG security group.

![serverless](./image/security3.png)

![serverless](./image/security4.png)


### 3-Create a Lambda function.

![serverless](./image/lambda1.png)
![serverless](./image/lambda2.png)
![serverless](./image/lambda3.png)
![serverless](./image/lambda4.png)
![serverless](./image/lambda5.png)

### 4-Configure the DataExtractor Lambda function 

![serverless](./image/code1.png)
![serverless](./image/code2.png)
![serverless](./image/code3.png)
![serverless](./image/code4.png)
![serverless](./image/code5.png)
![serverless](./image/code6.png)


#### Question 2: Why must the salesAnalysisReportDataExtractor be connected to a VPC?


## Task 3: Creating the SalesAnalysisReport Lambda function

### 1-Create a second Lambda function with the following settings:

![serverless](./image/function1.png)
![serverless](./image/function2.png)



### 2-Configure the salesAnalysisReport Lambda function

![serverless](./image/function3.png)
![serverless](./image/function4.png)
![serverless](./image/function5.png)
![serverless](./image/function6.png)
![serverless](./image/function7.png)


## Task 4: Creating an SNS topic


### 1-Create a standard SNS topic

![serverless](./image/SNS1.png)


![serverless](./image/SNS2.png)

### 2-Update the salesAnalysisReport Lambda function by adding the following environment variable:

![serverless](./image/report1.png)
![serverless](./image/report2.png)
![serverless](./image/report3.png)



#### Question 3: Can the topicARN be stored as an AWS Secrets Manager parameter instead of as an environment variable (assuming that the code could be updated)?



## Task 5: Creating an email subscription to the SNS topic

![serverless](./image/email1.png)
![serverless](./image/email2.png)
![serverless](./image/email3.png)


#### Question 4: Will you receive an email message if you do not confirm the topic subscription?




## Task 6: Testing the salesAnalysisReport Lambda function

![serverless](./image/test1.png)
![serverless](./image/test2.png)
![serverless](./image/test3.png)


## Task 7: Setting up an Amazon EventBridge event to initiate the Lambda function each day


![serverless](./image/event1.png)

![serverless](./image/event2.png)

![serverless](./image/event3.png)

![serverless](./image/event4.png)

![serverless](./image/event5.png)



#### Question 5: Frank tells you that he hasn't received an email report in the last few days. What can you do to troubleshoot this issue?






## Quesion

![serverless](./image/que1.png)

![serverless](./image/que2.png)


