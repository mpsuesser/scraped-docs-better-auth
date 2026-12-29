---
url: https://better-auth.com/llms.txt/docs/reference/errors/signup_disabled
title: "Signup_disabled"
description: ""
access_date: 2026-12-29T08:17:03.100Z
current_date: 2026-12-29T08:17:03.100Z
---

# signup_disabled (/docs/reference/errors/signup_disabled)

Signup disabled error



This error occurs when you disable sign up in your oauth provider config and a user tries to sign up with that provider.

## ## How to fix
If you're using the `disableSignUp` option with stateless mode, you will see this error. Please consider using database hooks instead to handle this case.

```ts title="auth.ts"
import { betterAuth } from "better-auth";
import { APIError } from "better-auth/api";

export const auth = betterAuth({
  databaseHooks: {
    user: {
      create: {
        before: async (user, ctx) => {
          // `isAllowedToSignUp` is your own function that checks if the user is allowed to sign up
          const allowed = await isAllowedToSignUp(user, ctx); // [!code highlight]
          if (!allowed) {
            throw new APIError("BAD_REQUEST", {
              message: "Signup is disabled",
            });
          }
        },
      },
    },
  }
});
```
