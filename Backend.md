# Overview

This is a [Next.js](https://nextjs.org) application, which creates a [Node.js](https://nodejs.org) web server. 

That server will serve the frontend React application to clients, and can also execute functions using [Next.js API Routes](https://nextjs.org/docs/api-routes/introduction)

# API

Next.js  allows creating API endpoints by simply exporting a function within the [`src/pages/api`](https://github.com/ChrisHamilton91/life-research-members-portal/tree/main/src/pages/api) directory.

The endpoint is then created according to the *file name*. 

For example, exporting a function from `src/pages/api/register.tsx` creates an endpoint at `<domain root>/api/register`.

Parameterized routes can be created using square brackets in the file name. For example exporting a function from `src/pages/api/account/[id].ts` allows calling an endpoint like `<domain root>/api/account/123` where the parameter `id` is `123`.

The frontend can then make HTTP requests to these URLs.

To avoid hardcoding these URLs in multiple places, they are housed in an object at [`src/routing/api-routes.ts`](https://github.com/ChrisHamilton91/life-research-members-portal/tree/main/src/routing/api-routes.ts). **This object needs to be updated if file names are modified, added, or deleted within `src/pages/api`**

Here is a table of all API routes, their function, the expected contents of the request body, whether or not the access token needs to be passed in an authorization header, and what users are authorized to call the endpoint:

Notes:
- **These API routes were designed with a small database in mind, they do not have limits to the number of rows they return.**
- Admins are prevented from performing actions that may make their own account inaccessible. This ensures there is always at least one admin account.

|Name|Route|Function|Expected Body|Auth Header|Authorized Users|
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
|Update Account Name|/api/update-account/[id]/name|Updates first and last name of an account given the account id|{ first_name?: string; last_name?: string }|Yes|Admins|
|Update Account Email|/api/update-account/[id]/email|Updates email of an account given the account id|{ login_email: string }|Yes|Admins with account id NOT matching given id|
|Update Account Grant Admin|/api/update-account/[id]/grant-admin|Grants admin privileges to an account given the account id|None|Yes|Admins|
|Update Account Remove Admin|/api/update-account/[id]/remove-admin|Removes admin privileges of an account given the account id|None|Yes|Admins with account id NOT matching given id|
|Update Account Register Member|/api/update-account/[id]/register-member|Registers this account as a member (creates entry in member table and assigns member id)|None|Yes|Admins, Accounts with matching account id|
|Update Account Delete Member|/api/update-account/[id]/delete-member|Deletes an account's information from the member table given an account id|None|Yes|Admins|
|Update Member Public|/api/update-member/[id]/public|Updates a member's public information given a member id|{first_name?: string; last_name?: string; about_me_en: string; about_me_fr: string; faculty_id?: number \| null; type_id?: number \| null; work_email?: string; work_phone?: string; website_link?: string; twitter_link?: string; linkedin_link?: string; cv_link?: string; facebook_link?: string; tiktok_link?: string; deleteProblems?: number[]; addProblems?: {name_en: string \| null; name_fr: string \| null;}[]; deleteKeywords?: number[]; addKeywords?: number[];}|Yes|Admins, Account with matching member id|
|Update Member Private|/api/update-member/[id]/private|Updates a member's private information given a member id|{ address?: string; city?: string; province?: string; country?: string; postal_code?: string; mobile_phone?: string; date_joined?: string \| null; activate?: boolean; deactivate?: boolean;}|Yes|Admins, Account with matching member id|
|Update Member Insight|/api/update-member/[id]/insight|Updates a member's insight information given a member id|{interview_date?: string \| null; about_member?: string; about_promotions?: string; dream?: string; how_can_we_help?: string; admin_notes?: string; other_notes?: string;}|Yes|Admins, Account with matching member id|
|Update Keyword|/api/update-keyword/[id]|Updates a keyword given a keyword id|{name_en: string \| null; name_fr: string \| null;}|Yes|Admins, Members|
|Register Keyword|/api/register-keyword|Registers a new keyword|{ name_en: string; name_fr: string }|Yes|Admins, Members|
|All Keywords|/api/all-keywords|Gets all keywords|None|No|Any|
|All Faculties|/api/all-faculties|Gets all faculties|None|No|Any|
|All Member Types|/api/all-member-types|Gets all member types|None|No|Any|

# Prisma

[Prisma](https://www.prisma.io/) is an Object Relation Mapping (ORM). It is capable of automatically reading the SQL database schema and converting it into a TypeScript schema. It also provides a convenient way to communicate with the database using TypeScript.

The first step to using Prisma is to create a [schema file](https://www.prisma.io/docs/concepts/components/prisma-schema). The file for this application is located here: [`prisma/schema.prisma`](https://github.com/ChrisHamilton91/life-research-members-portal/blob/main/prisma/schema.prisma).

In this file we provide the database connection string by reading from an environment variable:

```prisma
datasource db {
  provider = "sqlserver"
  url      = env("DATABASE_URL")
}
```

This environment variable needs to be set on the production machine.

When working locally, we can add a file named `.env` to the root directory to simulate environment variables. Environment variables declared in this file are automatically made available to Prisma. Declare an environment variable using a key-value pair separated by `=`.

Example `.env` file:
```.env
DATABASE_URL="sqlserver://life-server.database.windows.net:1433;database=life-database;user=<username>;password=<password>;encrypt=true;trustServerCertificate=false;hostNameInCertificate=*.database.windows.net;loginTimeout=30;"
```

With the environment variable set, Prisma will be able to perform queries on the database.

To read the database schema: run `npx prisma db pull`. The schema will be generated / updated within [`prisma/schema.prisma`](https://github.com/ChrisHamilton91/life-research-members-portal/blob/main/prisma/schema.prisma)

Then run `npx prisma generate` to generate a Prisma Client module (within `/node_modules/.prisma/client`). This will generate TypeScript types from the schema, as well as provide an interface for performing database queries.
# Request Parameters

# Response Type