# Overview

This is a [Next.js](https://nextjs.org) application, which creates a [Node.js](https://nodejs.org) web server. 

That server will serve the frontend React application to clients, and can also execute functions using [Next.js API Routes](https://nextjs.org/docs/api-routes/introduction)

# Prisma



# API

Next.js  allows creating API endpoints by simply exporting a function within the [`src/pages/api`](https://github.com/ChrisHamilton91/life-research-members-portal/tree/main/src/pages/api) directory.

The endpoint is then created according to the *file name*. 

For example, exporting a function from `src/pages/api/register.tsx` creates an endpoint at `<domain root>/api/register`.

Parameterized routes can be created using square brackets in the file name. For example exporting a function from `src/pages/api/account/[id].ts` allows calling an endpoint like `<domain root>/api/account/123` where the parameter `id` is `123`.

The frontend can then make HTTP requests to these URLs.

To avoid hardcoding these URLs in multiple places, they are housed in an object at [`src/routing/api-routes.ts`](https://github.com/ChrisHamilton91/life-research-members-portal/tree/main/src/routing/api-routes.ts). **This object needs to be updated if file names are modified or added within `src/pages/api`**

**These API routes were designed with a small database in mind, they do not have limits to the number of rows they return.**

Here is a table of all API routes, their function, the expected contents of the request body, and what users are authorized to call them:

Note that admins are prevented from performing actions that may corrupt their own account.

|Name|Route|Function|Expected Body|Needs Auth Header|Authorized Users|
|---|---|---|---|---|---|
|All Members|/api/all-members|Retrieves all active members and their public info|None|No|Any|
|All Accounts|/api/all-accounts|Retrieves all accounts and all connected data|None|Yes|Admins|
|Register Account|/api/register-account|Registers an account|{ login_email: string; first_name: string; last_name: string; is_admin?: boolean; is_member?: boolean; }|Yes|Admins|
|Active Account|/api/active-account|Retrieves an account and all connected data using an access token|None|Yes|Any|
|Active Account Update Last Login|/api/active-account|Like Active Account but also updates the last login of the account to the current time|None|Yes|Any|
|Account|/api/account/[id]|Retrieves an account and all connected data given the account id|None|Yes|Admins, Account with matching account id|
|Public Member Info|/api/member/[id]/public|Retrieves public member information given a member id|None|No|Any|
|Private Member Info|/api/member/[id]/private|Retrieves private member information given a member id|None|Yes|Admins, Account with matching member id|
|Delete Account|/api/delete-account/[id]|Deletes an account given the account id|None|Yes|Admins with account id NOT matching given id|
|Update Account Name|/api/update-account/[id]/name|Updates first and last name of an account|{ first_name?: string; last_name?: string }|Yes|Admins|
|Update Account Email|/api/update-account/[id]/email|Updates email of an account|
|Update Account Grant Admin|
|Update Account Register Member|
|Update Account Delete Member|
|Update Member Public|
|Update Member Private|
|Update Member Insight|
|Update Keyword|
|Register Keyword|
|All Keywords|
|All Faculties|
|All Member Types|

# Routes

# Request Parameters

# Response Type