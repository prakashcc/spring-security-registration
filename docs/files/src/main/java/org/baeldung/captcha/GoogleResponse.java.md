# GoogleResponse

## Purpose
Represents the response object from Google reCAPTCHA verification API. Used to deserialize and process the JSON response returned by Google's servers when validating a CAPTCHA challenge.

## Dependencies
- `com.fasterxml.jackson.annotation.*` - Jackson annotations for JSON serialization/deserialization

## Class Structure

### Main Class: `GoogleResponse`

#### Properties
- `success` (boolean) - Indicates if CAPTCHA verification was successful
- `challengeTs` (String) - Timestamp of the challenge
- `hostname` (String) - Hostname where CAPTCHA was solved
- `errorCodes` (ErrorCode[]) - Array of error codes if verification failed

#### Methods
- `isSuccess()` / `setSuccess(boolean)` - Getter/setter for success status
- `getChallengeTs()` / `setChallengeTs(String)` - Getter/setter for challenge timestamp
- `getHostname()` / `setHostname(String)` - Getter/setter for hostname
- `getErrorCodes()` / `setErrorCodes(ErrorCode[])` - Getter/setter for error codes
- `hasClientError()` - Returns `true` if response contains client-side errors (InvalidResponse or MissingResponse)
- `toString()` - String representation of the response

### Inner Enum: `ErrorCode`

Possible error codes:
- `MissingSecret` - "missing-input-secret"
- `InvalidSecret` - "invalid-input-secret"
- `MissingResponse` - "missing-input-response"
- `InvalidResponse` - "invalid-input-response"

#### Methods
- `forValue(String)` - Converts string error code to enum value

## Usage Example

```java
// Deserialize Google reCAPTCHA API response
ObjectMapper mapper = new ObjectMapper();
GoogleResponse response = mapper.readValue(jsonResponse, GoogleResponse.class);

// Check if verification succeeded
if (response.isSuccess()) {
    System.out.println("CAPTCHA verified successfully");
    System.out.println("Hostname: " + response.getHostname());
} else {
    // Check for client errors
    if (response.hasClientError()) {
        System.out.println("Client-side error occurred");
    }
    System.out.println("Errors: " + Arrays.toString(response.getErrorCodes()));
}
```