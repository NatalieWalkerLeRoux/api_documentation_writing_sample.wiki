Welcome to the api_documentation_writing_sample wiki!

Stripe API documentation from Udemy course.
**Introduction**
-Describe the API, what can you use it for
**How to connect to the API**. to connect, you need to use the http...api.stripe.com
You also need to register for an account to get full access.
**How to authenticate to the API**
obtain the API key
types of authentication listed. give an example (use from stripe docu)
**Requests and Responses**
explain what requests you can use. what you can expect as a response
**Functionality**
what you can do with this api
You can use it to: check balances, view a dispute, create an event...

describe the steps to connect
describe the steps to authenticate
test it in postman to get the steps - select the API in postman. GET drop down shows all the operations you can perform with this API/POST/DEL
Balance/Retrieve Balance - if I send this request, you will get the balance - the intended use of the feature - you can use the balance request to find out the amount available on a credit card

GET operation is possible for this request.
Endpoint for this operation: {{baseUrl}}/v1/balance

Responses will return standard code.  response code 200 ok
{
    "object": "balance",
    "available": [
        {
            "amount": 0,
            "currency": "usd",
            "source_types": {
                "card": 0
            }
        }
    ],
    "livemode": false,
    "pending": [
        {
            "amount": 0,
            "currency": "usd",
            "source_types": {
                "card": 0
            }
        }
    ]
}


Parameters
explain these - when they should be used, the type (integer, string), is it optional or mandatory. prefixed values? enter an example. test the parameter in postman
