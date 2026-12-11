# The queries

Read-only Microsoft Graph queries from the talk. None of them changes anything
in your tenant.

```
GET /servicePrincipals/{id}/appRoleAssignments
GET /oauth2PermissionGrants?$filter=consentType eq 'AllPrincipals'
GET /users?$select=displayName,accountEnabled,signInActivity
GET /beta/reports/servicePrincipalSignInActivities
```

Base URL: `https://graph.microsoft.com/v1.0` (the last query is beta only).

## What each one tells you

1. **Application permissions.** Lists the application permissions each service
   principal holds. Loop the query once per service principal and look up the
   role IDs.
2. **Delegated grants for everyone.** Lists delegated grants where an admin
   consented on behalf of every user.
3. **Enabled accounts and last sign-in.** Lists accounts with their sign-in
   activity. Read `lastSuccessfulSignInDateTime`. Enabled and silent for ninety
   days is a candidate.
4. **Service principal sign-ins (beta).** The same question for service
   principals.

## What you need

- **Scopes:** `Application.Read.All`, `Directory.Read.All`, `User.Read.All`,
  `AuditLog.Read.All`.
- **Sign-in activity** needs Entra ID P1 or P2.

## The two steps after the queries

- **What those identities can reach:** the data access governance reports in the
  SharePoint admin centre. These need SharePoint Advanced Management.
- **Keep it clean:** an access review on the groups and app consents you found.
  Access reviews need Entra ID Governance or Entra ID P2.

Licensing changes. Check what your own tenant has.
