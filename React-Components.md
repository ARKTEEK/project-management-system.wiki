Components in this project are designed with a consistent pattern: each component has a well-defined `INTERFACE` for its props and a `FUNCTION` for its behavior. The interface defines the expected properties for the component, and the function implements the component's logic and rendering based on those props. This approach helps keep components modular, reusable, and easy to understand. Additionally, the behavior of each component can vary based on hooks for state management, custom logic, and user interactions.

### NavBar Pseudo-Code
```TS
INTERFACE NavBarProps
  ATTRIBUTE isSidebarCollapsed: BOOLEAN

FUNCTION NavBar(props: NavBarProps)
  
  // Get user details and page name using custom hooks
  isAuthenticated, user = useUser()
  isDropdownOpen, setIsDropdownOpen = useState(FALSE)
  pageName = usePage()

  // Function to toggle dropdown menu visibility
  FUNCTION toggleDropdown()
    TOGGLE isDropdownOpen (previousState)

  // Function to handle user logout
  FUNCTION handleLogout()
    REMOVE auth_token from localStorage
    RELOAD the window

  // Define dynamic styles for the navigation bar based on role and sidebar state
  navStyle = {
    left: IF user.role IS "CLIENT" THEN "0" ELSE IF isSidebarCollapsed THEN "60px" ELSE "220px",
    width: IF user.role IS "CLIENT" THEN "100%" ELSE IF isSidebarCollapsed THEN "calc(100% - 60px)" ELSE "calc(100% - 220px)"
  }

  // Render the component
  RETURN (
    <div style={ navStyle }>
      <div className="navbar-left">
        <div className="brand-name">{ pageName OR "Page" }</div>
      </div>

      <div className="navbar-right">
        IF isAuthenticated IS TRUE
          IF user.role IS NOT "CLIENT"
            RENDER "Search Bar Here" (Search Bar Component)

          RENDER profile-section
            DISPLAY user profile picture
            DISPLAY fullName and email

            ADD dropdown icon to profile section
            ON click of profile section, TOGGLE dropdown menu

          IF isDropdownOpen IS TRUE
            RENDER dropdown-profile-menu with Logout option
            ON click of Logout, CALL handleLogout function

        ELSE
          RENDER login link to "/login" with icon
      </div>
    </div>
  )

```
### NavBar Usage
To use a component, we just simply call it and provide props.
```TS
<NavBar isSidebarCollapsed={ false }/>
```