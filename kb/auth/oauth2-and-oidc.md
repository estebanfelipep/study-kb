- Resources
	- https://www.youtube.com/watch?v=t18YB3xDfXI

OAuth 2 is an open standard protocol to let a client/application act on behalf of a resource owner/user. OIDC is a standard on top of OAuth 2 that enables the client to have identity information of the resource owner.

It is important to understand the entities involved in this protocol.

- **Resource owner**: whoever owns resources that the client wants access to. AKA a regular user.
- **Client**: the application that wants access to the owner's resources.
- **Authentication service**: the application that is able to authenticate the resource owner and hand off an access token to the client.
- **Resource service**: the application that offers an API to the resources of the owner. A lot of the time the resource server and the authentication server are the same.

It is also important to understand the different elements that are part of the flow.

- **Redirect URI**: the URI the resource owner will be directed to after successful authorization.
- **Response type**: what the client sends to the authorization server to say which flow it wants and what it expects back. The value `code` means the authorization code flow: the server returns an auth code to the redirect URI, which the client then exchanges for an access token.
- **Scope**: outlines the resources the client wants to have access to. It is sent by the client to the authentication service.
- **Consent**: what the authorization server presents to the resource owner based on what the client is requesting (based on the scope).
- **Client ID**: how the client is identified by the authentication and resource server.
- **Client secret**: what the client sends along with the authorization code to the authentication server to get the access token.
- **Auth code**: what the client gets after the resource owner has consented to the permissions on the resources the client is requesting.
- **Access token**: what the client uses to act on behalf of the resource owner.
- **ID token**: what is added on top of OAuth 2 in the OIDC standard. It is usually a JSON Web Token containing profile information (identity info) of the resource owner.

## Authorization code flow

```mermaid
sequenceDiagram
    actor Owner as Resource owner
    participant Client
    participant Auth as Authentication service
    participant Resource as Resource service

    Owner->>Client: Wants to use the app
    Client->>Owner: Redirect to the authentication service
    Owner->>Auth: Authorization request (client ID, response type, scope, redirect URI)
    Auth->>Owner: Login and consent screen (based on the scope)
    Owner->>Auth: Authenticates and consents
    Auth->>Owner: Redirect to the redirect URI with the auth code
    Owner->>Client: Delivers the auth code
    Note over Client,Auth: Token request goes directly from the client to the authentication service, not through the browser, so the client secret never reaches the browser
    Client->>Auth: Auth code + client ID + client secret
    Auth->>Client: Access token (plus ID token in OIDC)
    Client->>Resource: API request with the access token
    Resource->>Client: Owner's resources
```

## Why OIDC exists

A client could call an identity API (such as `/me`) with the access token to learn who the user is. OAuth 2 does not standardize that, and it does not prove who logged in. OIDC fills both gaps.

| | OAuth 2 alone | With OIDC |
|---|---|---|
| Identity endpoint | Each provider invents its own URL, fields and scopes, so the client needs custom code per provider | A standard UserInfo endpoint with standard claim names, called with the access token |
| What the client receives | Only an access token, which is meant for the resource service. It is opaque to the client and may not be a JWT | An access token plus an ID token, a signed JWT the client can read and verify locally |
| Proof of authentication | None. The token means "this client may call this API", not "this user just logged in" | The ID token says who the user is (`sub`), who issued it (`iss`), which client it is for (`aud`) and when it expires |
| Token substitution | A token issued to another client can be replayed, if the client treats holding a valid access token as a login | The ID token names the client as its audience, so a token issued for another client is rejected |
| How the client asks | Scopes for the resources it wants | The same, plus the `openid` scope to request the identity layer |
