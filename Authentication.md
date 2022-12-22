# Overview

This application supports signing in using a **Microsoft account only**.

The authentication protocol used is [OAuth 2.0](https://oauth.net/2/).

The authorization flow is as follows:

**Login**
1. The user indicates they want to login (clicking on the login button).
2. The application redirects to a Microsoft authentication server and the user enters their credentials.
3. If successful, the browser redirects back to the application and saves some tokens (access token, refresh token, ID token) to the browser's storage (session storage or local storage depending on configuration).
4. The application requests the user's data from the backend server by making an HTTP request with the access token as a header.
5. The backend server requests the user's identity from the Microsoft Graph API via another HTTP request with the access token as a header.
6. The API validates the token and returns the user's email and Microsoft ID.
7. The backend receives the user's identity and fetches the user's data from the application's database.
8. If the user was found in the database, the backend server returns their data to the frontend.

**Protected Endpoints**
1. The signed in user makes an HTTP request to a protected endpoint (for example navigating to a private profile).
2. The application makes the HTTP request with the access token as a header.
3. The backend server requests the user's identity from the Microsoft Graph API via another HTTP request with the access token as a header.
4. The API validates the token and returns the user's email and Microsoft ID.
5. The backend receives the user's identity and fetches the user's data from the application's database, which includes their permissions.
6. The backend checks the user's permissions to verify they have access to this data / functionality (ex. are they an admin or does the private data belong to their account?).
7. If permissions are verified, the backend performs the necessary functions and / or returns some data (ex. get the private data from the database and return it to the frontend).

**System Diagram**

![System Diagram](/images/system-diagram.jpg)

# Azure Tenant

The application uses an [Azure Active Directory](https://learn.microsoft.com/bs-latn-ba/azure/active-directory/fundamentals/active-directory-whatis) Tenant to allow users to sign in using a Microsoft account.

To manage the tenant, or create your own, log in to the [Azure Portal](https://azure.microsoft.com/en-us/get-started/azure-portal) and select `Azure Active Directory`.

The application must be registered under `App Registrations`. 

In this case it should be registered as a Single Page Application (SPA). 

All options can be left as default except for:

**Redirect URIs:**

`http://localhost:3000` (for local development)

`<The production URL> ex. https://life-research.herokuapp.com/` (for production)

These denote what URLs are allowed to be redirected from the MS authentication server. This is to prevent malicious users from hijacking access tokens.

**Supported account types:**

`Accounts in any organizational directory (Any Azure AD directory - Multitenant) and personal Microsoft accounts`

This allows emails from other tenants to sign in (ex. uottawa.ca, outlook.com).

After registering the application, we only need the `Application (client) ID` in order to allow users to sign in.

# Frontend (MSAL)

The frontend uses [Microsoft Authentication Library (MSAL) for React](https://learn.microsoft.com/en-us/azure/active-directory/develop/single-page-app-quickstart?pivots=devlang-react) to handle signing in users and managing tokens. Click the link to see the Microsoft documentation.

The `npm` package name is [`@azure/msal-react`](https://github.com/AzureAD/microsoft-authentication-library-for-js/tree/dev/lib/msal-react). Click the link to see it's documentation.

The configuration file for MSAL is located at [`auth-config.ts`](../../blob/main/auth-config.ts). This is where the client ID from the Azure Tenant is entered.

The currently signed in user, as well as the login and logout functions are held in a [React Context](https://reactjs.org/docs/context.html) at [`src/services/context/active-account-ctx.tsx`](../../blob/main/src/services/context/active-account-ctx.tsx)

The active account context returns the following object:
```js
{
  localAccount: AccountInfo | null; // User's information
  loading: boolean;  // Indicates initial loading
  refresh: () => void; // To retrieve the user's info again
  refreshing: boolean; // Indicates refreshing
  login: () => void; // Redirect to login server
  logout: () => void; // Logout and clear cache
  setLocalAccount: Dispatch<SetStateAction<AccountInfo | null>>; // Overwrites user's info - for updating using return value of a database call
}
```

To get the context within any React component ([destructuring](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Destructuring_assignment) is used to get specific properties): 
```js
const { localAccount, loading, login } = useContext(ActiveAccountCtx);
```

This context will fetch the user's information from the database when the application first loads, provided an access token exists in storage. Otherwise `localAccount` will remain `null` and `loading` will be set to `false`. Redirecting to / from the authentication server reloads the application, triggering this mechanism.

Note: MSAL also returns some identity information along with the access token, such as name and email, in the form of an identity token. However, this information cannot be trusted as the client could easily modify it. Only the access token can be trusted as it is signed by a private key.

# Backend

# Database