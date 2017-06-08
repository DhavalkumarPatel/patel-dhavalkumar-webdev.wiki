<b> Proof of Concept </b><br/>

I have implemented Home, User Login, User Profile and User Registration processes for the project. Along with that also started playing with APIs. I am planning to use below two APIs for the project and would like to implement the third one as well but that's optional.<br/><br/>

<b>1 Search API</b><br/>
I have implemented google custom search API for the project. Currently, I have created a web page for the search text box and search button. You can test it by entering search text in textbox and find the search results in below section of that page. <br/>
Project URL to test: https://patel-dhavalkumar-webdev.herokuapp.com/project/#!/<br/><br/>

<b>2 API for Project - VISA Authorize a Credit Card</b><br/>
I have implemented the VISA authorize a credit card API to validate the VISA credit cards from the application. The API listens to the Post request with url = "https://sandbox.api.visa.com/cybersource/payments/v1/authorizations?apikey={apikey}". And in body we must need to pass the credit card number, expiry date and cvv/address details. If the credit card is valid then it returns the status code = 200 and other parameters in json format.
There is one webpage for this api as well which takes all required details and calls the api for validating the entered credit card details. <br/>
Project URL to test: https://patel-dhavalkumar-webdev.herokuapp.com/project/#!/<br/><br/>

<b>3 Yodlee - Account Aggregation API (Optional)</b><br/>
This API fetches the transaction data from credit card account and I would like to implement it in future but I am considering it as out of scope for this project.