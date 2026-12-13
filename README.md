# Hotel Booking REST API Automation Testing

## Project Overview

This project demonstrates REST API functional and automation testing using Postman, JavaScript, and Newman on the Restful Booker hotel reservation API.

## Tools and Technologies

- Postman – API testing and collection management
- JavaScript – Automated response assertions
- Newman – Command-line collection execution
- HTML Extra Reporter – Test execution reporting
- GitHub – Version control and project documentation

## API Modules Tested

- Authentication and token generation
- Create hotel booking
- Retrieve all booking IDs
- Retrieve booking by ID
- Update booking using PUT
- Partially update booking using PATCH
- Delete booking using DELETE
- Verify booking deletion

## Testing Techniques

- HTTP status code validation
- JSON response and data type validation
- Request and response field comparison
- Environment variable management
- Dynamic booking ID handling
- Token-based authentication
- API request chaining
- Response time validation

## Test Execution

The Postman collection can be executed through Newman.

```bash
newman run collections/Hotel_Booking_API.postman_collection.json -e environment/Hotel_Booking_QA_ENV.example.json -r cli,htmlextra
```

Configure the environment before execution.

## Test Reports

HTML Extra reports provide test execution summaries, assertion results, response times, and failure details.

## Application Under Test

Restful Booker REST API

https://restful-booker.herokuapp.com/

## Project Type

Independent API Automation Testing Portfolio Project
