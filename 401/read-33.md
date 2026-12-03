# Reading 33: Login and Auth

## WHY — Why Do We Need Authentication and Authorization?

Applications need to protect sensitive information and control what users can access.

- **Authentication:** Verifies who a user is.
- **Authorization:** Determines what a user is allowed to do.

Logging into an application is authentication. Determining whether that user can edit or delete information is authorization.

## WHAT — Role-Based Access Control (RBAC)

### 1. What is RBAC?

Role-Based Access Control is a security approach that assigns permissions based on a user's role.

Instead of assigning individual permissions to every user, an application assigns permissions to roles such as reader, writer, editor, and administrator.

### 2. Example of RBAC Using CRUD Operations

CRUD stands for Create, Read, Update, and Delete.

| Role | Create | Read | Update | Delete |
|---|---|---|---|---|
| Reader | No | Yes | No | No |
| Writer | Yes | Yes | No | No |
| Editor | Yes | Yes | Yes | No |
| Admin | Yes | Yes | Yes | Yes |

For example, on a movie database website, a reader can view movies, a writer can add movies, an editor can update movie information, and an administrator can delete records.

### 3. What Are the Benefits of RBAC?

- Protects sensitive information.
- Reduces unauthorized access.
- Simplifies permission management.
- Reduces administrative work.
- Improves security and regulatory compliance.

## HOW — React Cookie Libraries

Cookies allow applications to store small pieces of information in a user's browser.

### 4. Compare react-cookie and react-cookies

| Feature | react-cookie | react-cookies |
|---|---|---|
| Read cookies | Yes | Yes |
| Save cookies | Yes | Yes |
| Remove cookies | Yes | Yes |
| React Hooks | useCookies | No built-in equivalent |
| Approach | Hooks and providers | Utility functions |

### 5. What Are Some react-cookie Features?

- Provides the `useCookies` Hook.
- Allows components to read, set, and remove cookies.
- Supports a `CookiesProvider`.
- Supports cookie expiration and security options.
- Supports server-side rendering.

### 6. Which Library Would I Prefer and Why?

I would prefer `react-cookie` because it integrates with React Hooks and Context. Its approach is consistent with the React concepts we have been learning and makes cookie management easier within functional components.

## Simple Example

```jsx
import { useCookies } from 'react-cookie';

function Preferences() {
  const [cookies, setCookie, removeCookie] =
    useCookies(['theme']);

  return (
    <>
      <button onClick={() =>
        setCookie('theme', 'dark', { path: '/' })
      }>
        Dark Mode
      </button>

      <button onClick={() =>
        removeCookie('theme', { path: '/' })
      }>
        Reset Theme
      </button>

      <p>Theme: {cookies.theme || 'light'}</p>
    </>
  );
}
```

This example uses cookies to save and remove a theme preference.

Sensitive authentication cookies should generally be set by the server with appropriate HttpOnly, Secure, and SameSite attributes.

## Key Takeaway

Authentication verifies identity, authorization controls permissions, and cookies can help applications maintain information between browser sessions.

## Resources

- [Role-Based Access Control](https://digitalguardian.com/blog/what-role-based-access-control-rbac-examples-benefits-and-more)
- [react-cookie](https://www.npmjs.com/package/react-cookie)
- [react-cookies](https://www.npmjs.com/package/react-cookies)