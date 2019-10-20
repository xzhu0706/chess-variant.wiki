## Frontend
- [ReactJS](https://reactjs.org/)

## Backend (proposed by Xiaohong)
We can utilize a bunch of Amazon Web Serives for our backend, thus eliminating the need of writing a server on our end.
- [AWS Amplify](https://aws.amazon.com/amplify/) for Amazon Web Services configuration & deployment
- [AWS Cognito](https://aws.amazon.com/cognito/) for user authentication
- [AWS Appsync](https://aws.amazon.com/appsync/) to syncronize **real time** data with database using GraphQL
- Database: TBD

Note: 

AWS Appsync works directly with [Amazon DynamoDB](https://aws.amazon.com/dynamodb/), which is a NoSQL database. There is also an alternative way to make it work with relational database by using [AWS Lambda](https://aws.amazon.com/lambda/) as a resolver, but the steps might be more complicated than simply setting up with DynamoDB. 

For NoSQL design, most well designed applications require only one table. I'm having a hard time coming up with a one-table design for our app which involves users, game state, lobby, stored variants, leaderboards, etc. We might have to consult with the professor to see if a NoSQL or relational database is better suited for our app.