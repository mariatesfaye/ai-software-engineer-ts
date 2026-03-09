## What was the bug?
I found the bug in HttpClient.request when api=true and oauth2Token was a plain object instead of an OAuth2Token instance. Since the object is truthy, the old refresh condition thought we had a valid token and skipped refreshing. But then the next check only adds the Authorization header for actual OAuth2Token instances, so the request went out without any authentication header.

## Why did it happen?
After reading through the code, I realized the refresh logic was mixing a generic truthiness check with a stricter instanceof check. A plain object passed the first check (!this.oauth2Token was false) but failed the second, leaving the client in an inconsistent state where it thought it had a token but couldn't actually use it.

## Why does your fix solve it?
I changed the refresh condition to refresh whenever the stored token is NOT an OAuth2Token instance, OR when it is an expired OAuth2Token. This way, any plain object gets refreshed into a proper token instance, and the header-building path always works with the expected token type. It's a small change but makes the logic much more robust.

## One realistic case/edge case your tests still don't cover
Looking at my tests, I realized I don't cover what happens if refreshOAuth2() itself fails, for example, if it throws an error or returns an unusable token. In a real application, we'd need to handle that gracefully, but that felt like it would add too much complexity for this minimal fix.