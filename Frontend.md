# Overview

This document relates to all files within the [`src`](https://github.com/ChrisHamilton91/life-research-members-portal/tree/main/src) directory, excluding those covered in [[Backend|Backend]] and [[Authentication|Authentication]]. Please see those sections before reading this one, as some of the concepts discussed are used here.

The [Ant Design](https://ant.design/) UI library was used for some pre-made components.

# Services

This section relates to the files within [`src/services`](https://github.com/ChrisHamilton91/life-research-members-portal/tree/main/src/services).

These files contain functions for communicating with the backend. These functions perform HTTP requests, add the correct headers, handle errors, and create notifications. Some functions are wrapped in a [React Hook](https://reactjs.org/docs/hooks-intro.html) for single fetches, like fetching profile data. Some functions are wrapped in a [React Context](https://reactjs.org/docs/context.html) to make data accessible to all components, like the list of all keywords.

The [`src/services/notifications/notifications.ts`](https://github.com/ChrisHamilton91/life-research-members-portal/blob/main/src/services/notifications/notification.ts) file contains a thin wrapper for [Ant Design Messages](https://ant.design/components/message). These are used to notify the user of loading, success, and errors.


## Simple service function

Here's an example of the function to register an account:

[`src/services/register-account.ts`](https://github.com/ChrisHamilton91/life-research-members-portal/blob/main/src/services/register-account.ts)
```typescript
import type { RegisterAccountParams, RegisterAccountRes } from "../pages/api/register-account";
import ApiRoutes from "../routing/api-routes";
import { en } from "./context/language-ctx";
import getAuthHeader from "./headers/auth-header";
import { contentTypeJsonHeader } from "./headers/content-type-headers";
import Notification from "./notifications/notification";

export default async function registerAccount(
  params: RegisterAccountParams
): Promise<RegisterAccountRes | null> {
  const authHeader = await getAuthHeader();
  if (!authHeader) return null;

  const notification = new Notification();
  try {
    notification.loading(en ? "Registering Account..." : "Compte d'enregistrement...");
    const res = await fetch(ApiRoutes.registerAccount, {
      method: "PUT",
      headers: { ...authHeader, ...contentTypeJsonHeader },
      body: JSON.stringify(params),
    });
    if (!res.ok) throw await res.text();
    notification.success();
    return await res.json();
  } catch (e: any) {
    notification.error(e);
    return null;
  }
}
```

This function does the following:

- Defines the correct parameter type and return type (imported from the backend file).
- Gets the authorization header containing the access token
- Displays a "registering account" notification
- Makes the HTTP request with the correct method, headers, and stringified body.
- Checks the return status of the request (`res.ok` means status is 200)
- If successful: displays a success notification and returns the result
- If not successful: displays an error notification and returns `null` (`notification.error` also logs the error to the console)

## Service Hook

Here's an example of the hook to retrieve an account profile:

[`src/services/use-account.ts`](https://github.com/ChrisHamilton91/life-research-members-portal/blob/main/src/services/use-account.ts)
```typescript
import { useEffect, useState } from "react";
import ApiRoutes from "../routing/api-routes";
import getAuthHeader from "./headers/auth-header";
import type { AccountInfo } from "./_types";

export default function useAccount(id: number) {
  const [account, setAccount] = useState<AccountInfo | null>(null);
  const [loading, setLoading] = useState(true);

  async function fetchAccount(id: number) {
    try {
      const authHeader = await getAuthHeader();
      if (!authHeader) return;
      setLoading(true);
      const result = await fetch(ApiRoutes.account(id), { headers: authHeader });
      if (!result.ok) return console.error(await result.text());
      const account = await result.json();
      setAccount(account);
    } catch (e: any) {
      console.error(e);
    } finally {
      setLoading(false);
    }
  }

  useEffect(() => {
    fetchAccount(id);
  }, [id]);

  function refresh() {
    fetchAccount(id);
  }

  return { account, setAccount, loading, refresh };
}
```

The hook wraps a simple service function, but provides a state variable for React components to use, which will re-render the UI on change. 

The hook also provides a mechanism to let components know if the data is loading. 

It also provides a mechanism to overwrite the account in local memory, in the case we have updated the account using another service function, which returned the new value.

And finally it provides a method to re-fetch the account data.

The syntax for using the hook is just:

```typescript
const { account, setAccount, loading, refresh } = useAccount(id);
```

You can see this hook in use in [`src/components/accounts/account-profile.tsx`](https://github.com/ChrisHamilton91/life-research-members-portal/blob/main/src/components/accounts/account-profile.tsx)

## Service Contexts

[React Contexts](https://reactjs.org/docs/context.html) provide a way to easily cache data and share it between components. This is useful for immediately fetching tables that are not expected to change, such as the list of all faculties, and the list of all member types. 

As this application was designed with a small database in mind, the list of all members, list of all keywords, and the list of all accounts (if the user is an admin) are also fetched and cached on application load, to make the experience faster for the user.

A context is also responsible for managing the current user, as discussed in [[Authentication|Authentication]].

There is also a context that manages the user's preferred language, and stores the value in local storage to ensure it remains the same across sessions. [`src/services/context/language-ctx.tsx`](https://github.com/ChrisHamilton91/life-research-members-portal/blob/main/src/services/context/language-ctx.tsx)

Finally there is a context that manages if the user has unsaved changes, and prevents navigation with a save changes prompt. [`src/services/context/save-changes-ctx.tsx`](https://github.com/ChrisHamilton91/life-research-members-portal/blob/main/src/services/context/save-changes-ctx.tsx)

Here's the context that fetches the list of faculties [`src/services/context/faculties-ctx.tsx`](https://github.com/ChrisHamilton91/life-research-members-portal/blob/main/src/services/context/faculties-ctx.tsx):

First we create the simple service function, no need for loading or success notifications since this will be happening in the background:

```typescript
async function fetchAllFaculties(): Promise<faculty[]> {
  try {
    const res = await fetch(ApiRoutes.allFaculties);
    if (!res.ok) throw await res.text();
    return await res.json();
  } catch (e: any) {
    new Notification().error(e);
    return [];
  }
}
```

Then we create a context that defines what data and functions are exposed:

```typescript
export const FacultiesCtx = createContext<{
  faculties: faculty[];
  refresh: () => void;
}>(null as any);
```

You can provide a default value instad of `null`, but there's not much point as the default value should never be accessible.

Then we create a provider, which is a React component that will manage the context and provide it to all of it's children.

```typescript
export const FacultiesCtxProvider: FC<PropsWithChildren> = ({ children }) => {
  const [faculties, setFaculties] = useState<faculty[]>([]);
  const { en } = useContext(LanguageCtx);

  async function getFaculties() {
    setFaculties((await fetchAllFaculties()).sort(en ? enSorter : frSorter));
  }

  useEffect(() => {
    getFaculties();
  }, []);

  useEffect(() => {
    setFaculties((prev) => [...prev].sort(en ? enSorter : frSorter));
  }, [en]);

  function refresh() {
    getFaculties();
  }

  return <FacultiesCtx.Provider value={{ faculties, refresh }}>{children}</FacultiesCtx.Provider>;
};
```

To integrate the context into the application, we simply wrap the entire app in this component. But since there are quite a few contexts, we bundle them into a single component in [`src/services/context/_ctx-bundler.tsx`](https://github.com/ChrisHamilton91/life-research-members-portal/blob/main/src/services/context/_ctx-bundler.tsx)

```typescript
const AllContextProviders: FC<PropsWithChildren> = [
  ActiveAccountCtxProvider,
  LanguageCtxProvider,
  MemberTypesCtxProvider,
  FacultiesCtxProvider,
  SaveChangesCtxProvider,
  AllKeywordsCtxProvider,
  AllAccountsCtxProvider,
  AllMembersCtxProvider,
].reduceRight((Accumulator, Parent) => {
  const Provider: FC<PropsWithChildren> = ({ children }) => (
    <Parent>
      <Accumulator>{children}</Accumulator>
    </Parent>
  );
  return Provider;
});

export default AllContextProviders;
```

Now we just need to wrap the entire app with `AllContextProviders`, which is done in [`src/pages/_app.tsx`](https://github.com/ChrisHamilton91/life-research-members-portal/blob/main/src/pages/_app.tsx), [the file that renders Next.js pages](https://nextjs.org/docs/advanced-features/custom-app).

```tsx
        <AllContextProviders>
          <Navbar />
          <div className="next-page-container">
            <Component {...pageProps} />
          </div>
        </AllContextProviders>
```

Now any component can access a context with the following syntax:

```typescript
const { faculties } = useContext(FacultiesCtx);
```

# Pages

[Next.js Pages](https://nextjs.org/docs/basic-features/pages) are how Next.js handles routing.

Routes are generated based on the *file names* within [`src/pages`](https://github.com/ChrisHamilton91/life-research-members-portal/tree/main/src/pages). For example, `pages/register.tsx` generates a route at `<domain root>/register`. 

The file name `index` will resolve to the path of the parent directory. For example, `pages/members/index.tsx` generates a route at `<domain root>/members`

You can also include parameters in routes with square brackets. For example `pages/members/[id]/public` will generate a route that accepts any string in place of `[id]`, such as `<domain root>/members/123/public`.

Each of these files should have a React component as their default export. When a user travels to one of these routes, that component gets rendered.

Its best not to have too much logic in these files, and just use this directory to render a single component from `src/components`. Routing paths can be subject to change, and you don't want to be moving around a lot of code when that happens.

For example, here's the file for a member's public profile:

[`src/pages/members/[id]/public.tsx`](https://github.com/ChrisHamilton91/life-research-members-portal/blob/main/src/pages/members/%5Bid%5D/public.tsx)

```typescript
import { useRouter } from "next/router";
import type { NextPage } from "next/types";
import PublicMemberProfile from "../../../components/members/member-public-profile";

const PublicMemberPage: NextPage = () => {
  const router = useRouter();
  const { id } = router.query;
  if (!(typeof id === "string")) return null;
  return <PublicMemberProfile id={parseInt(id)} />;
};

export default PublicMemberPage;
```

All we're doing is parsing the route parameter and rendering another component, passing the id through.

To avoid hardcoded strings during navigation, routes for every page are stored in [`src/routing/page-routes.ts`](https://github.com/ChrisHamilton91/life-research-members-portal/blob/main/src/routing/page-routes.ts).

Navigation can be performed using the [`Next.js Router`](https://nextjs.org/docs/api-reference/next/router)

```typescript
router.push(PageRoutes.accountProfile(id));
```

# Auth Guards


# Components

[React Components](https://reactjs.org/docs/components-and-props.html) are what make up the user interface. All of the components in this application are Function Components, as opposed to Class Components.

These UI components are located in [`src/components`](https://github.com/ChrisHamilton91/life-research-members-portal/tree/main/src/components).

Here is a list of each component and it's purpose:

## [components/](https://github.com/ChrisHamilton91/life-research-members-portal/tree/main/src/components/)
|Name|File|Purpose|
|---|---|---|
|Greeting|greeting.tsx||
|RegisterAccount|register-accont.tsx||

## [components/accounts](https://github.com/ChrisHamilton91/life-research-members-portal/tree/main/src/components/accounts)
|Name|File|Purpose|
|---|---|---|
|AccountProfile|account-profile.tsx||
|AllAccounts|all-accounts.tsx||
|DeleteAccountButton|delete-account-button||
|DeleteMemberButton|delete-member-button.tsx||
|GrantAdminButton|grant-admin-button.tsx||
|RegisterMemberButton|register-member-button.tsx||
|RemoveAdminButton|remove-admin-button.tsx||
|UpdateEmailButton|update-email-button.tsx||
|UpdateNameButton|update-name-button.tsx||

## [components/filters](https://github.com/ChrisHamilton91/life-research-members-portal/tree/main/src/components/filters)
|Name|File|Purpose|
|---|---|---|
|FacultyFilter|faculty-filter.tsx||
|KeywordFilter|keyword-filter.tsx||
|MemberNameFilter|member-name-filter.tsx||
|MemberTypeFilter|member-type-filter.tsx||

## [components/keywords](https://github.com/ChrisHamilton91/life-research-members-portal/tree/main/src/components/keywords)
|Name|File|Purpose|
|---|---|---|
|EditKeywordModal|edit-keyword-modal.tsx||
|KeywordPreview|keyword-preview.tsx||
|KeywordSelector|keyword-selector.tsx||
|KeywordTag|keyword-tag.tsx||
|NewKeywordModal|new-keyword-modal.tsx||

## [components/link](https://github.com/ChrisHamilton91/life-research-members-portal/tree/main/src/components/link)
|Name|File|Purpose|
|---|---|---|
|FacultyLink|faculty-link.tsx||
|MemberTypeLink|member-type-link.tsx||
|SafeLink|safe-link.tsx||

## [components/loading](https://github.com/ChrisHamilton91/life-research-members-portal/tree/main/src/components/loading)
|Name|File|Purpose|
|---|---|---|
|CardSkeleton|||
|CenteredSpinner|||

## [components/members](https://github.com/ChrisHamilton91/life-research-members-portal/tree/main/src/components/members)
|Name|File|Purpose|
|---|---|---|
||||
||||
||||
||||
||||
||||
||||
||||
||||
||||
||||

## [components/navbar](https://github.com/ChrisHamilton91/life-research-members-portal/tree/main/src/components/navbar)
|Name|File|Purpose|
|---|---|---|
||||

# Styles

This application using [SCSS](https://sass-lang.com/documentation/syntax) which is a superset of CSS, so all vanilla CSS is still valid.

All SCSS files are located in [`src/styles`](https://github.com/ChrisHamilton91/life-research-members-portal/tree/main/src/styles).

Only [`src/styles/_globals.scss`](https://github.com/ChrisHamilton91/life-research-members-portal/blob/main/src/styles/_globals.scss) is imported into the application (in [`src/pages/_app.tsx`](https://github.com/ChrisHamilton91/life-research-members-portal/blob/main/src/pages/_app.tsx). So when creating a new stylesheet just import the new stylesheet into `_globals.scss`.

If just doing a small amount of styling somewhere specific, you can always use [React inline styling](https://reactjs.org/docs/dom-elements.html#style) instead.



