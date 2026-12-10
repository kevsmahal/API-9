# API-9
API 9: Delete to verify Login
I tested the verifyLogin endpoint using the DELETE method in Postman to verify how the API handles unsupported request methods.

Endpoint: https://automationexercise.com/api/verifyLogin
Method: DELETE
Expected Result: Response code 405 with the message "This request method is not supported."

As shown in my Postman screenshot, the server returned the expected 405 response code and error message in the JSON body, confirming that the endpoint properly rejects DELETE requests.
