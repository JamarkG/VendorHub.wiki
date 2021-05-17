# Frontend URL Routes

## <code>/</code>
### Unprotected Home page (only unprotected route)
- This page displays a nav bar (logo, Sign In) & intro component
- Sign Up button displays modal with signup form
- Log In button displays a log in form page
### Protected Home page
- This page displays:
  - NavBar
    - Profile button displays: logged-in user's info as editable and meeting request list
  - Search Bar
    - Real-time filters the Public Profiles based on input. 
  - Public Profiles
    - Profile's key info and a Send Meeting Request button which displays a modal with message form and submit button. 