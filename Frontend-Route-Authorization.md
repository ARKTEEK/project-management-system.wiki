To properly protect website pages from not authorized users, I implemented ProtectedRoutes function, which redirects users trying to access protected routes to `/login` page.
### ProtectedRoute Pseudo-Code
```TS
FUNCTION ProtectedRoute(roles: LIST, redirectTo: STRING, element)
  isAuthenticated, user = useUser()

  // Redirect to login if user is not authenticated
  IF isAuthenticated IS FALSE
    RETURN Navigate(redirectTo)

  // Redirect to dashboard if user role is not allowed
  IF user.roles IS NOT EMPTY AND user.role IS NOT IN roles
    RETURN Navigate("/dashboard")

  // If user is authenticated and has proper role, return the protected element
  RETURN element
}

```
This component checks if a user is authenticated (isAuthenticated). If not - the user is redirected to the login page. If authenticated but the user's role doesn't match any of the allowed roles, they are redirected to the dashboard. If all conditions are satisfied, the protected content is displayed.

---
### useUser & UserContext Pseudo-Code
To provide authorized user object to children, we use `useUser`, which uses `UserContext` to get the user object.
```TS

// Custom Hook to Access User Context
FUNCTION useUser() RETURNS UserContextProps
  context = useContext(UserContext)
  IF context IS UNDEFINED
    THROW Error("useUser must be used within a UserProvider")
  RETURN context

// User Context Properties Structure
STRUCTURE UserContextProps
  user: UserDto OR UNDEFINED
  isAuthenticated: BOOLEAN
  isLoading: BOOLEAN

// Create User Context
CONST UserContext = createContext<UserContextProps OR UNDEFINED>(UNDEFINED)

// UserProvider Component
FUNCTION UserProvider(children)
  user = useState(UNDEFINED)
  isAuthenticated = useState(AuthService.isAuthenticated())
  isLoading = useState(TRUE)

  useEffect(() =>
    FUNCTION initializeUser()
      token = AuthService.getAuthToken()

      IF token EXISTS
        TRY
          decoded = jwtDecode(token)
          isAuthenticated = TRUE
          user = AuthService.login(decoded.sub, "password")

          IF user EXISTS
            setUser(user)
        CATCH error
          setIsAuthenticated(FALSE)
          setUser(UNDEFINED)
      ELSE
        setIsAuthenticated(FALSE)
        setUser(UNDEFINED)

      setIsLoading(FALSE)  // Done loading

    initializeUser()
  )

  IF isLoading
    RETURN "Loading..."

  RETURN UserContext.Provider(value = { user, isAuthenticated, isLoading }, children)
```
