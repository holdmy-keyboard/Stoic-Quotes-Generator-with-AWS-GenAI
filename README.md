# Stoic-Quotes-Generator-with-AWS-GenAI

## Steps to be Perfomed:
1. Deploy Bavkend with AWS Lambda + API Gateway
2. Enhance with DynamoDB 
3. Integrate Amazon Bedrock (GenAI) to make facts witty
4. Deploy Frontend with AWS Amplify 


## Service Used:
- **AWS Lambda**: Serverless backend to generate cloud fun facts.
- **Amazon DynamoDB**: Databse for storing facts.
- **Amazon Bedrock**: Generative AI to make facts witty.
- **AWS Amplify**: hosting service for the React frontend
- **AWS IAM**: Idenitityand Access Management for secure permissions.


## Architectural Diagram:


## Step 1: Baisc Version (Lambda + API Gateway)
**Goal**
Create a public **HTTP endpoint** that returns a **random stoic quote** using a fully serverless setup.

### 1. Create the Lambda function:

1. **AWS Console** -> **Lambda** -> Creaet function
2. **Author from screatch**
3. Configure:
    - **Function name**: `StoicFacts`
    - **Runtime:** `Python 3.13`
    - **Permissions:** *Create a new role with basic Lamda permissions*
4. Click **Create function**


### 2. Add the Lambda code:
In **Code source**, replace the default handler with:
[Lambda Code](lambda-code-basic.py)

Click **Deploy.**


### 3. **Test Lambda (quick sanity check)**

1. Go to **Test** -> **Create new event**
2. Name it `TestEvent` and keep `{}` as the input
3. **Invoke** -> confirm you get a `200` respoinse with a random fact


### 4. Create the API Gateway HTTP API
1. **AWS Console** -> **API Gateway** -> **Create API**
2. Choose **HTTP API**
3. Configure:
    - API name: `StoicfactAPI`
    - Integration: Lambda -> `StoicFacts`
4. Add route:
    - **Method:** `GET`
    **Path:** `/fact`
5. Click **Create**


### 5. Call the endpoint
1. In API Gateway -> **Stages** -> **default**, copy the **Invoke URL**
2. Test in browser /Postman /curl:
``` bash
curl https://xxxxxx.execute-api.us-east-1.amazonaws.com/funfact
```

Expected response:
``` json
{"fact":"Pain passes; principles remain."}
```


## Step 2: DynamoDB-Backend Stoic Fact API (DynamoDb + Lambda)
**Goal**

Move stoic facts out of hardcoded Lambda code and into **DynamoDB**, so you can add/update facts with redeploying.

### 1. Create a DynamoDB table

1. **AWS Console** -> **DynamoDB** -> **Create table**
2. Configure:
    - **Table name:** `StoicFacts`
    - **Pratition key:** `FactID` (*String*)
3. Leave defaults (On-demand capacity is fine)
4. Click **Create.**

### 2. Insert sample items
1. Open **StoicFacts** -> Explore table items -> **Create item**
2. Add items with attributes:
    - `FactID` (*String*)
    - `FactText` (*String*)

Example items:

```
{"FactID":"1","FactText":"Pain passes; principles remains."}
```


### 3. Grant Lambda read access to DynamoDB
1. **AWS Console** -> **IAM** -> **Roles**
2. Find the role used by your `StoicFacts` Lambda
3. Attach policy: **AmazonDynamoDBReadOnlyAccess**


### 4. Update Lambda code to read from DynamoDB

Replace the Lambda code to read from DynamoDB [Lamda Code for DynamoDB](lambda-function.py)


### 5. Test via API Gateway
Call the same endpoint as Stage 1:

`https://xxxxxx.execute-api.us-east-1.amazonaws.com/stoicfact`

Should now receive a fact pulled from DynamoDB, e.g.,
``` json
{"fact":"Pain passes; principles remains."}
```


## Step 3: 