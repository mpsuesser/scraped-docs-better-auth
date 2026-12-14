---
url: https://better-auth.com/llms.txt/docs/plugins/passkey
title: "Passkey"
description: ""
access_date: 2026-12-14T06:38:45.128Z
current_date: 2026-12-14T06:38:45.128Z
---

Passkey

Passkeys are a secure, passwordless authentication method using cryptographic key pairs, supported by WebAuthn and FIDO2 standards in web browsers. They replace passwords with unique key pairs: a private key stored on the user's device and a public key shared with the website. Users can log in using biometrics, PINs, or security keys, providing strong, phishing-resistant authentication without traditional passwords.

The passkey plugin implementation is powered by [SimpleWebAuthn](https://simplewebauthn.dev/) behind the scenes.

## Installation

### Install the plugin

#### npm

```
npm install @better-auth/passkey
```

#### pnpm

#### yarn

#### bun

### Add the plugin to your auth config

To add the passkey plugin to your auth config, you need to import the plugin and pass it to the `plugins` option of the auth instance.

```
import { betterAuth } from "better-auth"
import { passkey } from "@better-auth/passkey"

export const auth = betterAuth({
    plugins: [ 
        passkey(), 
    ],
})
```

### Migrate the database

Run the migration or generate the schema to add the necessary fields and tables to the database.

#### migrate

#### npm

#### generate

```
npx auth migrate
```

#### pnpm

#### yarn

#### bun

See the [Schema](#schema) section to add the fields manually.

### Add the client plugin

```
import { createAuthClient } from "better-auth/client"
import { passkeyClient } from "@better-auth/passkey/client"

export const authClient = createAuthClient({
    plugins: [
        passkeyClient() 
    ]
})
```

## Configuration (Optional)

You can customize the passkey plugin to support passkey-first onboarding or WebAuthn extensions.

```
import { betterAuth } from "better-auth"
import { passkey } from "@better-auth/passkey"

export const auth = betterAuth({
  plugins: [
    passkey({
      registration: {
        // Default: true. Set false for passkey-first onboarding.
        requireSession: false,
        // Required if requireSession is false and no session exists.
        resolveUser: async ({ ctx, context }) => {
          // Validate context (e.g., a signed token), then create or load a user.
          return { id: "user-id", name: "user@example.com" }
        },
        // Optional server-defined extensions
        extensions: { credProps: true },
      },
      authentication: {
        // Optional server-defined extensions
        extensions: { credProps: true },
      },
    }),
  ],
})
```

### Passkey-first registration (pre-auth)

When `registration.requireSession` is `false`, passkey registration can be initiated without a session. You can pass an opaque `context` to the registration options endpoint; it will be forwarded to `resolveUser`.

```
await auth.api.generatePasskeyRegistrationOptions({
  context: "signed-registration-token",
})
```

When using passkey-first flows (`registration.requireSession: false`), pass the same `context` from the client when registering the passkey so the server can resolve the user during verification:

```
await authClient.passkey.addPasskey({
  name: "Primary passkey",
  context: "signed-registration-token",
  createSession: true,
})
```

When `createSession` is `true`, successful verification sets the session cookie and returns the `session` and `user` with the registered passkey. If you want to avoid creating a user before the WebAuthn ceremony succeeds, create or load the user in `registration.afterVerification` and return its `userId`.

With `registration.requireSession: false`, a registration started with a session must be verified with that same active session. A registration started without a session uses `resolveUser`.

### Stable user handle

By default, every registration uses a new random WebAuthn user handle. Password managers identify an account by its RP ID and user handle. So when a user removes a passkey and adds a new one, the password manager saves the new passkey as a separate entry.

Return a stable handle per user with `registration.getUserHandle`. A password manager can then replace the user's old passkey with the new one. The most private handle is a random value that you generate once per user and store, for example in an additional user field:

```
passkey({
  registration: {
    // Your own function: returns the random handle stored for this user,
    // and generates and stores one the first time.
    getUserHandle: ({ user }) => getStoredPasskeyHandle(user.id),
  },
})
```

The handle must be a string of 1 to 64 bytes in UTF-8. It must not contain personal information, such as an email or username, because authenticators store it and may reveal it. If `getUserHandle` returns any other value, the options request fails with a 500 `INVALID_USER_HANDLE` error, and the server logs it.

You can return `user.id` instead. However, the handle is visible in the registration options. With `registration.requireSession: false`, that includes a caller who starts a passkey-first registration without a session. A handle based on `user.id` therefore reveals your internal user ID to that caller.

In passkey-first flows, `getUserHandle` receives the user returned by `resolveUser`. If that ID is temporary, for example because you create the account in `afterVerification`, derive the handle from an identifier that stays the same across registrations instead.

The handle applies to new passkeys only. Passkeys registered before you set it keep their random handle.

## Usage

### Add/Register a passkey

To add or register a passkey make sure a user is authenticated and then call the `passkey.addPasskey` function provided by the client.

POST/passkey/add-passkey

```
const { data, error } = await authClient.passkey.addPasskey({
    name: "example-passkey-name", // An optional label for the passkey, shown when users manage their passkeys. It does not change the account name an authenticator or password manager shows, which is the user's email (or user ID), or the \`name\` from \`registration.resolveUser\` for passkey-first registration. If not provided, the passkey is stored without a name unless \`registration.afterVerification\` returns one
    authenticatorAttachment: "cross-platform", // You can also specify the type of authenticator you want to register. Default behavior allows both platform and cross-platform passkeys
    extensions, // Optional WebAuthn extensions (e.g., PRF, credProps, largeBlob)
    returnWebAuthnResponse, // Return WebAuthn response and extension results
    context, // Optional context for passkey-first registration flows. Forwarded to \`registration.resolveUser\`.
    createSession, // Create a session after successfully registering the passkey. The response includes the session and user when enabled.
});
```

Parameters

`name` string

An optional label for the passkey, shown when users manage their passkeys. It does not change the account name an authenticator or password manager shows, which is the user's email (or user ID), or the `name` from `registration.resolveUser` for passkey-first registration. If not provided, the passkey is stored without a name unless `registration.afterVerification` returns one

`authenticatorAttachment` "platform" | "cross-platform"

You can also specify the type of authenticator you want to register. Default behavior allows both platform and cross-platform passkeys

`extensions` AuthenticationExtensionsClientInputs

Optional WebAuthn extensions (e.g., PRF, credProps, largeBlob)

`returnWebAuthnResponse` boolean

Return WebAuthn response and extension results

`context` string

Optional context for passkey-first registration flows. Forwarded to `registration.resolveUser`.

`createSession` boolean

Create a session after successfully registering the passkey. The response includes the session and user when enabled.

### Handle passkey errors

`signIn.passkey` returns `AUTH_CANCELLED` when the passkey prompt is dismissed, times out, or the ceremony is aborted (for example, superseded by another passkey request). It also returns `AUTH_CANCELLED` when an error is thrown that does not come from WebAuthn, such as a browser without WebAuthn support, autofill without an `<input autocomplete="webauthn">` on the page, or a network failure while sending the response to the server, so the code does not always mean the user cancelled. A verification request that the server rejects returns the server's error code instead. Compare `error.code` against the keys of `authClient.$ERROR_CODES`.

Other WebAuthn failures, such as `ERROR_INVALID_RP_ID`, are returned with the SimpleWebAuthn code and message unchanged.

### Sign in with a passkey

To sign in with a passkey you can use the `signIn.passkey` method. This will prompt the user to sign in with their passkey.

POST/sign-in/passkey

```
const { data, error } = await authClient.signIn.passkey({
    autoFill, // Browser autofill, a.k.a. Conditional UI. Read more: https://simplewebauthn.dev/docs/packages/browser#browser-autofill-aka-conditional-ui
    extensions, // Optional WebAuthn extensions (e.g., PRF, credProps, largeBlob)
    returnWebAuthnResponse, // Return WebAuthn response and extension results
    allowCredentials, // Narrow the browser's credential picker to these base64url credential IDs, without padding. Cannot be combined with \`autoFill: true\`. Not enforced by the server.
});
```

Parameters

`autoFill` boolean

Browser autofill, a.k.a. Conditional UI. Read more: https://simplewebauthn.dev/docs/packages/browser#browser-autofill-aka-conditional-ui

`extensions` AuthenticationExtensionsClientInputs

Optional WebAuthn extensions (e.g., PRF, credProps, largeBlob)

`returnWebAuthnResponse` boolean

Return WebAuthn response and extension results

`allowCredentials` PublicKeyCredentialRequestOptionsJSON\["allowCredentials"\]

Narrow the browser's credential picker to these base64url credential IDs, without padding. Cannot be combined with `autoFill: true`. Not enforced by the server.

#### Example Usage

```
import { authClient } from "@/lib/auth-client";

// With post authentication redirect
await authClient.signIn.passkey({
    autoFill: true,
    // Optional extensions
    extensions: { credProps: true },
    fetchOptions: {
        onSuccess(context) {
            // Redirect to dashboard after successful authentication
            window.location.href = "/dashboard";
        },
        onError(context) {
            // Handle authentication errors
            console.error("Authentication failed:", context.error.message);
        }
    }
});
```

#### Scoping the credential picker

To narrow the browser's picker to credentials you already know, pass their base64url IDs, without padding, in `allowCredentials`. You can capture an ID from `webauthn.response.id` on an earlier sign-in with `returnWebAuthnResponse: true`.

```
await authClient.signIn.passkey({
    allowCredentials: [
        { id: storedCredentialId, type: "public-key" },
    ],
});
```

The list only narrows the picker. When the server already returned its own `allowCredentials` (for example, for a signed-in user), only the credentials in both lists are offered, and the call returns a `NO_MATCHING_CREDENTIAL` error if none overlap. When the server returned none, your list is used as is. If none of the listed credentials is on the user's device, the browser reports the failure the same way as a dismissed or timed-out prompt, so the call returns `AUTH_CANCELLED`, not `NO_MATCHING_CREDENTIAL`. Omit the option, or pass `[]`, to apply no extra filter.

`allowCredentials` is ignored, and a type error, when `autoFill` is `true`.

### Confirm an action with a passkey

To ask a signed-in user to confirm a sensitive action, such as closing their account, with one of their passkeys, call `passkey.stepUp` on the client. It prompts for one of the user's passkeys and returns the passkey response without signing the user in again or creating a session. Send that response with the action's request, and verify it in the server route that performs the action.

Turn confirmations on in the server plugin, and decide when a signed-in user may add their first passkey:

```
import { getSignedCookie } from "better-auth/cookies";

passkey({
  stepUp: {
    enabled: true,
    authorizeFirstPasskey: async ({ ctx, user }) => {
      // Set by your own route moments after the user re-entered their password
      const approvedFor = await getSignedCookie(ctx, "first-passkey-approval");
      return approvedFor === user.id;
    },
  },
});
```

Without `enabled`, the prompt and `verifyPasskeyStepUp` fail with `STEP_UP_NOT_ENABLED`. Enabling confirmations also [protects passkey changes](#confirmations-to-change-passkeys). As long as `authorizeFirstPasskey` refuses requests without its own proof, a session alone cannot add a passkey and then confirm with it.

POST/passkey/step-up

```
const { data, error } = await authClient.passkey.stepUp({
    action: "close-account", // The action the user is confirming. Pass the same action to \`verifyPasskeyStepUp\`.
    extensions, // Optional WebAuthn extensions
});
```

Parameters

`action` string

The action the user is confirming. Pass the same action to `verifyPasskeyStepUp`.

`extensions` AuthenticationExtensionsClientInputs

Optional WebAuthn extensions

```
const { data, error } = await authClient.passkey.stepUp({
    action: "close-account",
});
if (error) {
    // For example AUTH_CANCELLED, or NO_PASSKEYS_REGISTERED when the user has no passkeys
    return;
}
await fetch("/api/close-account", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ passkey: data.response }),
});
```

```
import { auth } from "@/lib/auth";

export async function POST(request: Request) {
    const { passkey } = await request.json();
    // Throws unless the signed-in user just confirmed this action with one of their passkeys
    const { userId } = await auth.api.verifyPasskeyStepUp({
        headers: request.headers,
        body: { response: passkey, action: "close-account" },
    });
    await closeAccount(userId);
    return Response.json({ ok: true });
}
```

`verifyPasskeyStepUp` is available only through `auth.api`, so the browser can never report a confirmation by itself. It returns `{ userId, passkeyId, userVerified }`, or throws an `APIError`. Each confirmation can be verified once, by the session that requested it, and only with one of that user's passkeys. A confirmation also cannot sign anyone in, and a sign-in prompt cannot confirm an action.

When the route passes `action`, the confirmation must have been requested for the same action, or the call throws `STEP_UP_ACTION_MISMATCH`. Use it so a confirmation for one action cannot be spent on another.

The route must receive the session cookie and the passkey challenge cookie that the prompt set. Serve it from the same host as the Better Auth handler, or enable `advanced.crossSubDomainCookies` when it runs on another subdomain. A confirmation does not make the session count as fresh, so endpoints that check session age, such as `deleteUser`, still apply `session.freshAge`.

A confirmation is only as strong as the user's control over their passkeys. That is why enabling them also [protects passkey changes](#confirmations-to-change-passkeys): someone holding the user's session, but not one of their passkeys, cannot add a passkey of their own and confirm with it.

When a user has no passkey yet, `passkey.stepUp` fails with `NO_PASSKEYS_REGISTERED`. Confirm the action with another factor instead.

### Extensions

You can use WebAuthn extensions through the client API by passing `extensions`. When `returnWebAuthnResponse` is true, the client returns `webauthn.clientExtensionResults`.

```
const result = await authClient.passkey.addPasskey({
  name: "My Passkey",
  extensions: {
    // Example extension input (generic)
    credProps: true,
  },
  returnWebAuthnResponse: true,
});

console.log(result.webauthn?.clientExtensionResults);
```

### List passkeys

You can list all of the passkeys for the authenticated user by calling `passkey.listUserPasskeys`:

GET/passkey/list-user-passkeys

```
const { data: passkeys, error } = await authClient.passkey.listUserPasskeys();
```

### Naming passkeys by authenticator

When a user registers a passkey without naming it, the stored `name` is left empty. You can show a friendly default in your UI instead, derived from the authenticator that created the credential.

Every passkey row carries an `aaguid`, the identifier of the authenticator *model* (for example Google Password Manager or 1Password). Better Auth stores it at registration and returns it from `listPasskeys`, so you resolve a label at the point you render passkeys. Because resolution happens at read time, an updated provider list applies to passkeys that already exist.

The plugin ships a small, best-effort lookup for the most common authenticators:

```
import { getAuthenticatorName } from "@better-auth/passkey";

const passkeys = await authClient.passkey.listUserPasskeys();

for (const passkey of passkeys.data ?? []) {
    const label = passkey.name || getAuthenticatorName(passkey.aaguid) || "Passkey";
}
```

The built-in list is intentionally small and not authoritative. Many authenticators are missing, and privacy-preserving platforms report an all-zero AAGUID that resolves to nothing (Apple devices do this under the default `attestation: "none"` flow). Extend it with the exported `commonAuthenticatorNames` map, or resolve against the community-maintained source for full coverage:

- [passkeydeveloper/passkey-authenticator-aaguids](https://github.com/passkeydeveloper/passkey-authenticator-aaguids)

```
import { commonAuthenticatorNames } from "@better-auth/passkey";

const names = { ...commonAuthenticatorNames, "your-aaguid": "Your Provider" };
```

To set a default label on the server at registration time, return a `name` from `registration.afterVerification`. The AAGUID is available on `verification.registrationInfo.aaguid`, and a client-supplied name always takes precedence:

```
import { betterAuth } from "better-auth";
import { passkey, getAuthenticatorName } from "@better-auth/passkey";

export const auth = betterAuth({
    plugins: [
        passkey({
            registration: {
                afterVerification: async ({ verification }) => ({
                    name: getAuthenticatorName(verification.registrationInfo?.aaguid),
                }),
            },
        }),
    ],
});
```

### Deleting passkeys

You can delete a passkey by calling `passkey.delete` and providing the passkey ID.

POST/passkey/delete-passkey

```
const { data, error } = await authClient.passkey.deletePasskey({
    id: "some-passkey-id", // required, The ID of the passkey to delete.
    stepUp, // The response from \`passkey.stepUp({ action: "delete-passkey" })\`. Required when \`stepUp.enabled\` is \`true\`.
});
```

Parameters

`id` stringrequired

The ID of the passkey to delete.

`stepUp` AuthenticationResponseJSON

The response from `passkey.stepUp({ action: "delete-passkey" })`. Required when `stepUp.enabled` is `true`.

### Confirmations to change passkeys

With `stepUp.enabled`, a passkey can be added only after the user proves something the session alone does not:

- **The first passkey** of a signed-in user needs `stepUp.authorizeFirstPasskey` to return `true`. Otherwise the registration options fail with `FIRST_PASSKEY_AUTHORIZATION_REQUIRED` before the browser prompts. Approve it only after a check the session cannot pass by itself, such as the user re-entering their password or a one-time code in this browser moments ago. Hand that proof to the function as a short-lived signed cookie, or as a signed, short-lived token bound to the user in `context` on `passkey.addPasskey`, and verify it in the function. The client sends `context`, so a raw value there proves nothing. A flag such as "signed in recently" does not work, because a stolen session has it too.
- **Every later passkey** needs a confirmation with an existing passkey. The check applies to the user who receives the passkey, so a passkey that `registration.afterVerification` assigns to a user with passkeys is rejected. Confirmations follow `stepUp.userVerification` and include `stepUp.extensions`.

Passkey-first sign-up, where `registration.resolveUser` authorizes the registration instead of a session, skips `authorizeFirstPasskey`. To accept that a session younger than `session.freshAge` can add the first passkey, return `true` unconditionally. Passkeys added before you enabled confirmations went through none of these checks.

`passkey.addPasskey` handles the confirmation itself. The registration options then include a `stepUp` challenge, so the browser first prompts for an existing passkey and then creates the new one. If you call `/passkey/verify-registration` without the client plugin, sign the `stepUp` options with an existing passkey and send the response as `stepUp` in the body.

To delete a passkey, confirm the `delete-passkey` action first and send the response with the request:

```
const { data, error } = await authClient.passkey.stepUp({
    action: "delete-passkey",
});
if (error) return;
await authClient.passkey.deletePasskey({
    id: passkeyId,
    stepUp: data.response,
});
```

Without a confirmation, both requests fail with `STEP_UP_REQUIRED`. A user who has lost every passkey cannot change them while confirmations are enabled, so give them a recovery path, such as deleting their passkeys from an admin tool after they verify another way.

### Updating passkey names

POST/passkey/update-passkey

```
const { data, error } = await authClient.passkey.updatePasskey({
    id: "id of passkey", // required, The ID of the passkey which you want to update.
    name: "my-new-passkey-name", // required, The new name which the passkey will be updated to.
});
```

Parameters

`id` stringrequired

The ID of the passkey which you want to update.

`name` stringrequired

The new name which the passkey will be updated to.

### Conditional UI

The plugin supports conditional UI, which allows the browser to autofill the passkey if the user has already registered a passkey.

There are two requirements for conditional UI to work:

#### Update input fields

Add the `autocomplete` attribute with the value `webauthn` to your input fields. You can add this attribute to multiple input fields, but at least one is required for conditional UI to work.

The `webauthn` value should also be the last entry of the `autocomplete` attribute.

```
<label for="name">Username:</label>
<input type="text" name="name" autocomplete="username webauthn">
<label for="password">Password:</label>
<input type="password" name="password" autocomplete="current-password webauthn">
```

#### Preload the passkeys

When your component mounts, you can preload the user's passkeys by calling the `authClient.signIn.passkey` method with the `autoFill` option set to `true`.

To prevent unnecessary calls, we will also add a check to see if the browser supports conditional UI.

#### React

```
useEffect(() => {
   if (!PublicKeyCredential.isConditionalMediationAvailable ||
       !PublicKeyCredential.isConditionalMediationAvailable()) {
     return;
   }

  void authClient.signIn.passkey({ autoFill: true })
}, [])
```

Depending on the browser, a prompt will appear to autofill the passkey. If the user has multiple passkeys, they can select the one they want to use.

Some browsers also require the user to first interact with the input field before the autofill prompt appears.

### Debugging

To test your passkey implementation you can use [emulated authenticators](https://developer.chrome.com/docs/devtools/webauthn). This way you can test the registration and sign-in process without even owning a physical device.

## Schema

The plugin require a new table in the database to store passkey data.

Table Name: `passkey`

Table

Field

Type

Attributes

Description

id

string

PK

Unique identifier for each passkey

name?

string

\-

The name of the passkey

publicKey

string

\-

The public key of the passkey

userId

string

FK

The ID of the user

credentialID

string

\-

The unique identifier of the registered credential

counter

number

\-

The counter of the passkey

backedUp

boolean

\-

Whether the passkey is backed up

createdAt?

Date

\-

The time when the passkey was created

aaguid?

string

\-

Authenticator's Attestation GUID indicating the type of the authenticator

## Options

**rpID**: A unique identifier for your website based on your auth server origin. `'localhost'` is okay for local dev. RP ID can be formed by discarding zero or more labels from the left of its effective domain until it hits an effective TLD. So `www.example.com` can use the RP IDs `www.example.com` or `example.com`. But not `com`, because that's an eTLD. Defaults to the hostname of `baseURL`, or `localhost` if `baseURL` is unset. To choose it per request, pass a function, as shown under `allowedRPIDs`.

**expectedRPID**: The RP ID, or list of RP IDs, that a passkey response may be bound to. Defaults to `rpID`. Set it when the RP ID hash in the authenticator data differs from the RP ID sent in the passkey options.

For example, a Chrome extension page must send its bare extension ID as the RP ID, but Chrome binds the passkey to the extension origin, `chrome-extension://<id>`:

```
const EXTENSION_ID = "abcdefghijklmnopabcdefghijklmnop";

betterAuth({
  trustedOrigins: [\`chrome-extension://${EXTENSION_ID}\`],
  plugins: [
    passkey({
      rpID: EXTENSION_ID,
      expectedRPID: \`chrome-extension://${EXTENSION_ID}\`,
    }),
  ],
});
```

`expectedRPID` changes only the RP ID check. List the extension origin exactly in `trustedOrigins` as well. Otherwise, Better Auth's origin check rejects the extension's verify request with a 403 `INVALID_ORIGIN` error before the passkey plugin runs. The passkey `origin` option cannot replace that entry. It only narrows which origins the passkey check accepts.

A list accepts a response bound to any of its RP IDs for every challenge, so list only RP IDs that your app controls. The plugin throws at startup for an empty list, or for a string or entry that is empty or only whitespace.

**allowedRPIDs**: List every RP ID your `rpID` function may return. For example, one server can choose an RP ID for a website or a Chrome extension on each options request. TypeScript and the plugin's startup checks require `allowedRPIDs` when `rpID` is a function and reject it when you use a fixed RP ID or the default.

```
const EXTENSION_ID = "abcdefghijklmnopabcdefghijklmnop";
const EXTENSION_ORIGIN = \`chrome-extension://${EXTENSION_ID}\`;

betterAuth({
  trustedOrigins: [EXTENSION_ORIGIN],
  plugins: [
    passkey({
      rpID: ({ ctx }) =>
        ctx.headers?.get("x-passkey-client") === "extension"
          ? EXTENSION_ID
          : "example.com",
      expectedRPID: ["example.com", EXTENSION_ORIGIN],
      allowedRPIDs: ["example.com", EXTENSION_ID],
    }),
  ],
});
```

Here the extension's options name the bare extension ID, and the website's options name `example.com`. `expectedRPID` lists the RP IDs that their passkeys are bound to, because Chrome binds the extension's passkeys to the extension origin.

The plugin stores the RP ID chosen for the options with the challenge. The verify request cannot switch to another one. Without `expectedRPID`, verification checks that stored RP ID. With `expectedRPID`, verification accepts any RP ID that it lists.

The plugin rejects the request with `RP_ID_NOT_ALLOWED` in these cases:

- An options request, when `rpID` returns a value that `allowedRPIDs` does not list.
- A verify request, when the challenge has no stored RP ID or `allowedRPIDs` no longer lists it. This can happen to a challenge issued before a configuration change.

When you pass the options directly to `passkey()`, TypeScript infers whether `rpID` is a string or a function. If you declare them separately, import `PasskeyOptions` for a fixed RP ID or `DynamicPasskeyOptions` for a function from `@better-auth/passkey`.

The client sets the header. Any client can therefore choose any RP ID in `allowedRPIDs`. List only RP IDs that your app controls. The browser still accepts an RP ID only on a page that the RP ID belongs to, and verification still checks the origin.

Chrome extension pages do not send an `Origin` header on `GET` requests, so the options endpoints need another signal, such as a header set in the extension's `createAuthClient({ fetchOptions: { headers } })`. Per-call `fetchOptions` passed to `signIn.passkey` or `passkey.addPasskey` reach only the verify request, not the options request.

**rpName**: Human-readable title for your website.

**origin**: The origin, or list of origins, where passkey registration and authentication run, without a trailing `/`. Defaults to the origin of `baseURL`, plus a frontend origin listed exactly in `trustedOrigins`.

```
passkey({
  origin: ["https://app.example.com", "https://admin.example.com"],
});
```

When a wildcard in `baseURL.allowedHosts` covers a set `rpID` or any RP ID in `expectedRPID` or `allowedRPIDs`, the default changes. Every host under that wildcard can create passkey responses for the shared RP ID, and the client picks the host it sends. So the plugin ignores the request host. It accepts the origin the passkey reports only when that exact origin is trusted:

- an exact entry in `baseURL.allowedHosts`, such as `example.com`
- the `baseURL.fallback` origin
- an origin listed exactly in `trustedOrigins`

A wildcard entry in either list does not count.

For tenants that you create at runtime, pass a function as `trustedOrigins` and return the origin only for tenants that your app knows:

```
betterAuth({
  baseURL: { allowedHosts: ["example.com", "*.example.com"] },
  trustedOrigins: async (request) => {
    const origin = request?.headers.get("origin");
    if (!origin) return [];
    // Look the origin up in your own tenant records.
    return (await isKnownTenantOrigin(origin)) ? [origin] : [];
  },
  plugins: [passkey({ rpID: "example.com" })],
});
```

An origin that `trustedOrigins` returns is trusted beyond passkeys, for example for CSRF checks and redirect URLs. Return only origins that your app serves, never an origin copied from the request without a lookup. Compare the full origin, including scheme and port, not only the hostname.

Better Auth calls this function on every request, so cache the lookup. If you call the passkey verify endpoints through `auth.api`, pass the browser request's headers, including `Host` and `Origin`. Otherwise `request` is undefined, and the tenant origin is not trusted.

**registration.supportedAlgorithmIDs** sets the COSE algorithm identifiers for new passkeys, most preferred first. Better Auth offers the algorithms in that order and rejects new credentials that use any other algorithm. Existing passkeys can still sign in with any algorithm the server can verify.

```
passkey({
  registration: { supportedAlgorithmIDs: [-8, -7, -257] },
});
```

By default, registration offers EdDSA (`-8`), ES256 (`-7`), and RS256 (`-257`) and uses the SimpleWebAuthn registration allowlist. To register an ES384 credential, include `-35` in `registration.supportedAlgorithmIDs`. Post-quantum ML-DSA (`-48`, `-49`, `-50`) is unavailable on this release line. The plugin throws at startup for an empty list, a repeated entry, or an unsupported algorithm.

**authenticatorSelection**: Allows customization of WebAuthn authenticator selection criteria. Leave unspecified for default settings.

- `authenticatorAttachment`: Specifies the type of authenticator
	- `platform`: Authenticator is attached to the platform (e.g., fingerprint reader)
		- `cross-platform`: Authenticator is not attached to the platform (e.g., security key)
		- Default: `not set` (both platform and cross-platform allowed, with platform preferred)
- `residentKey`: Determines credential storage behavior.
	- `required`: User MUST store credentials on the authenticator (highest security)
		- `preferred`: Encourages credential storage but not mandatory
		- `discouraged`: No credential storage required (fastest experience)
		- Default: `preferred`
- `userVerification`: Controls biometric/PIN verification during registration and sign-in. With `required`, responses without user verification are rejected. To set it for only one ceremony, use `registration.userVerification` or `authentication.userVerification`.
	- `required`: User MUST verify identity (highest security)
		- `preferred`: Verification encouraged but not mandatory
		- `discouraged`: No verification required (fastest experience)
		- Default: `preferred`

**registration.userVerification** and **authentication.userVerification** set user verification for one ceremony. Each accepts `required`, `preferred`, or `discouraged`. Each defaults to `authenticatorSelection.userVerification`, or to `preferred` when that is unset. The value decides what the passkey options request and whether verification rejects a response without user verification.

For example, to require a biometric or PIN when someone adds a passkey, but still accept a sign-in where the authenticator did not verify the user:

```
passkey({
  registration: { userVerification: "required" },
  authentication: { userVerification: "preferred" },
});
```

A sign-in without user verification proves that someone has the authenticator, not that they unlocked it with a biometric or PIN. If you accept such sign-ins, [confirm sensitive actions with a passkey](#confirm-an-action-with-a-passkey) or another factor.

**stepUp**: Options for [confirming an action with a passkey](#confirm-an-action-with-a-passkey).

- `enabled`: Let signed-in users confirm actions with a passkey. Defaults to `false`. It also requires a user who already has a passkey to confirm with one of them before adding or deleting a passkey. A user who loses every passkey cannot change them while this is on, so give them a recovery path before enabling it. See [Confirmations to change passkeys](#confirmations-to-change-passkeys).
- `authorizeFirstPasskey`: Called with `{ ctx, user, context }` before a signed-in user adds their first passkey. TypeScript and the plugin's startup checks require this function when `enabled` is `true`. Return `true` only after a check the session cannot pass by itself.
- `userVerification`: User verification to request and enforce. Defaults to `required`, so the user unlocks the passkey with a biometric or PIN. With `preferred` or `discouraged`, a security key without a PIN can confirm, which proves only that the key is present.
- `extensions`: WebAuthn extensions to include in the options, or a function of `{ ctx }` that returns them.
- `afterVerification`: Called with `{ ctx, verification, passkey, clientData, action }` after the passkey response is verified and before its signature counter is saved. Throw an `APIError` to reject the confirmation, for example to record or limit confirmations. Confirmations to add or delete a passkey use the actions `add-passkey` and `delete-passkey`.

```
passkey({
  stepUp: {
    enabled: true,
    authorizeFirstPasskey: async ({ ctx, user }) => hasApprovedFirstPasskey(ctx, user),
    afterVerification: async ({ passkey, action }) => {
      await audit.log({ userId: passkey.userId, action });
    },
  },
});
```

**advanced**: Advanced options

- `webAuthnChallengeCookie`: Cookie name for storing WebAuthn challenge ID during authentication flow (Default: `better-auth-passkey`)

## Expo Integration

When using the passkey plugin with Expo, you need to configure the `cookiePrefix` option in the Expo client to ensure passkey cookies are properly detected and stored.

By default, the passkey plugin uses `"better-auth-passkey"` as the challenge cookie name. Since this starts with `"better-auth"`, it will work with the default Expo client configuration. However, if you customize the `webAuthnChallengeCookie` option, you must also update the `cookiePrefix` in your Expo client configuration.

### Example Configuration

If you're using a custom cookie name:

```
import { betterAuth } from "better-auth";
import { passkey } from "@better-auth/passkey";

export const auth = betterAuth({
    plugins: [
        passkey({
            advanced: {
                webAuthnChallengeCookie: "my-app-passkey" // Custom cookie name
            }
        })
    ]
});
```

Make sure to configure your Expo client with the matching prefix:

```
import { createAuthClient } from "better-auth/react";
import { expoClient } from "@better-auth/expo/client";
import { passkeyClient } from "@better-auth/passkey/client";
import * as SecureStore from "expo-secure-store";

export const authClient = createAuthClient({
    baseURL: "http://localhost:8081",
    plugins: [
        expoClient({
            storage: SecureStore,
            cookiePrefix: "my-app" // Must match the prefix of your custom cookie name
        }),
        passkeyClient()
    ]
});
```

If you're using multiple authentication systems or custom cookie names, you can provide an array of prefixes:

```
expoClient({
    storage: SecureStore,
    cookiePrefix: ["better-auth", "my-app", "custom-auth"]
})
```

For more information on Expo integration, see the [Expo documentation](https://better-auth.com/docs/integrations/expo).
