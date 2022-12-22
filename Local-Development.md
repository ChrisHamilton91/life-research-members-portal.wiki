# Recommended Environment

[VS Code](https://code.visualstudio.com/) with the following extensions:

- [ESLint](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint) linter - this will give helpful warnings using the dev dependencies `eslint` and `eslint-config-next` already included in `package.json`.
- [Prettier](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode) code formatter - set this as your default formatter and enable format on save
- [Prisma](https://marketplace.visualstudio.com/items?itemName=Prisma.prisma) syntax highlighting for prisma schema files
- [SCSS Intellisense](https://marketplace.visualstudio.com/items?itemName=mrmlnc.vscode-scss) Intellisense for SCSS files (code completion, hover tooltips, signature help)
- [CSS Variable Autocomplete](https://marketplace.visualstudio.com/items?itemName=vunguyentuan.vscode-css-variables) Autocomplete for CSS variables like `var(--volcano-5)`, useful for browsing colors from [`src/styles/_antd-colors.scss`](https://github.com/ChrisHamilton91/life-research-members-portal/blob/main/src/styles/_antd-colors.scss)

[SQL Server Management Studio (SSMS)](https://learn.microsoft.com/en-us/sql/ssms/download-sql-server-management-studio-ssms?view=sql-server-ver16) For editing the database.

A minimum of two desktop browsers and one mobile browser, for manual testing.

# Recommended Documentation

- [React.js](https://reactjs.org/docs/hello-world.html)
- [Next.js](https://nextjs.org/learn/foundations/about-nextjs)
- [Prisma](https://www.prisma.io/docs/concepts/components/prisma-client/crud)

# Hosting Locally

1. Fork this repo, then clone it onto your own machine.

2. In the root directory of the application, run 

`npm i`

to install dependencies.

3. Add a file named `.env` to the root directory that contains `DATABASE_URL=<database connection string>`.

Example `.env` file:
```.env
DATABASE_URL="sqlserver://life-server.database.windows.net:1433;database=life-database;user=chami033@life-server;password={your_password_here};encrypt=true;trustServerCertificate=false;hostNameInCertificate=*.database.windows.net;loginTimeout=30;"
```

4. To run in development mode (automatic reloads on change):

`npm run dev`

5. To test a production build:

`npm run build`

`npm run start`

The app can be found at `http://localhost:3000` in a web browser either way.

# Steps to Add a Feature

1. Design new database relationships if necessary
2. Add new relationships to the database schema via SSMS
3. Pull the new schema using