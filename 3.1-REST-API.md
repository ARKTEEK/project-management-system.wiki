One of the most important parts of the system was designing and implementing the REST API to handle communication between the frontend and the backend.
## Client-Server Communication
In the Project Management System the frontend and the backend communicate via HTTP requests using RESTful API. The frontend sends requests to the backend, which processes the requests and responds with relevant data.

For example, when a user logs in, the frontend sends a **POST** request to the login endpoint `/api/auth/login`, passing user credentials. The backend authenticates the users and responds with a JWT token that the frontend stores and uses to authenticate further user requests.

### Frontend Pseudo-Code
```TS
// Retrieves the authentication token from localStorage
function getAuthToken() -> string or null:
    return value stored in localStorage under 'auth_token'

// Saves the authentication token to localStorage
function setAuthToken(token: string or null):
    if token exists:
        store token in localStorage under 'auth_token'
    else:
        remove 'auth_token' from localStorage

// Checks if the user is authenticated by checking the token
function isAuthenticated() -> boolean:
    return getAuthToken() is not null

// Sends a login request to the backend, retrieves the user details, and stores the token
async function login(email: string, password: string) -> UserDto or null:
    try:
        // Send POST request with email and password to the backend
        response = send POST request to "/api/auth/login" with email and password
        
        if response status is 200 (success):
            // Extract user data and token from the response
            user = extract user data (id, email, role, token, firstName, lastName)
            
            // Store the authentication token for future use
            setAuthToken(user.token)
            
            // Return the user data
            return user
        else:
            return null
    catch error:
        log the error as "Login failed"
        return null

```
### Backend Pseudo-Code
```TS
@RestController
@RequestMapping("/api/auth")
class AuthController:

    constructor(authService, jwtProvider):
        store authService
        store jwtProvider

    // Handles user login, validates credentials, and generates JWT token
    @PostMapping("/login")
    function login(authRequest: UserDto) -> ResponseEntity<UserDto>:
        // Call authService to validate user credentials
        user = authService.login(authRequest)
        
        // Generate JWT token for the authenticated user
        user.token = jwtProvider.generateToken(user)
        
        // Return user data along with the generated token as the response
        return ResponseEntity with user data

```