To properly protect website pages from not authorized users, I implemented ProtectedRoutes function, which redirects users trying to access protected routes to `/login` page.
### ProtectedRoute Pseudo-Code
```TS
function ProtectedRoute(roles = [], redirectTo = "/login", element) {
  // Get user authentication status and role
  isAuthenticated, user = useUser()

  // If the user is not authenticated, redirect to the login page
  if (isAuthenticated is false) {
    return Navigate to redirectTo
  }

  // If user role is not included in the allowed roles, redirect to dashboard
  if (user.roles is not empty AND user.role is not in roles) {
    return Navigate to "/dashboard"
  }

  // If all checks pass, render the element (the protected route)
  return element
}

```
This component checks if a user is authenticated (isAuthenticated). If not - the user is redirected to the login page. If authenticated but the user's role doesn't match any of the allowed roles, they are redirected to the dashboard. If all conditions are satisfied, the protected content is displayed.

---
### useUser & UserContext Pseudo-Code
To provide authorized user object to children, we use `useUser`, which uses `UserContext` to get the user object.
```TS
// Custom Hook to Access User Context
function useUser() {
  context = useContext(UserContext)  // Access User Context
  if (context is undefined) throw Error("useUser must be used within a UserProvider")
  return context  // Return user context
}

// User Context Properties (structure)
interface UserContextProps {
  user: UserDto or undefined
  isAuthenticated: boolean
  isLoading: boolean
}

// Create User Context
const UserContext = createContext<UserContextProps or undefined>(undefined)

// UserProvider Component
function UserProvider({ children }) {
  user = useState(undefined)
  isAuthenticated = useState(AuthService.isAuthenticated())
  isLoading = useState(true)

  useEffect(() => {
    async function initializeUser() {
      token = AuthService.getAuthToken()  // Get auth token
      if (token exists) {
        try {
          decoded = jwtDecode(token)
          isAuthenticated = true
          user = await AuthService.login(decoded.sub, "password")
          if (user exists) setUser(user)
        } catch (error) {
          setIsAuthenticated(false)
          setUser(undefined)
        }
      } else {
        setIsAuthenticated(false)
        setUser(undefined)
      }
      setIsLoading(false)  // Done loading
    }

    initializeUser()
  }, [])

  if (isLoading) return "Loading..."  // Loading state

  return (
    <UserContext.Provider value={ { user, isAuthenticated, isLoading } }>
      {children}  // Provide user context to children
    </UserContext.Provider>
  )
}

export default UserContext

```
