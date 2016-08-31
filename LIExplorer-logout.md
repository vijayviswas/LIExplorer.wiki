There is no specific method to log out in OAuth 2.0 to invalidate the token. I would recommend to handle it in app level . See below code.

App level switch - authenticateLIExplorer = true // NSUSerdefaults

if (isValidToken && authenticateLIExplorer)
{

// Set authenticateLIExplorer as false

//Initialize the LIAuthorizationVC

}

If user clicks logout button in app then set the authenticateLIExplorer flag as true so next time the above check will be true and opens LIAuthorizationVC to enter user credentials.
