# Post to your LinkedIn profile (n8n)

![n8n run of the LinkedIn template: all four steps succeeded](workflow-run.png)

Tested Dec 8, 2026 on n8n 3.4.4 (self-hosted). One text post to a personal profile, connections only, run by hand.
Full write-up with screenshots: https://labhounds.com/n8n-post-to-linkedin/

1. Create a LinkedIn developer app with "Share on LinkedIn" and "Sign In with LinkedIn using OpenID Connect".
2. In n8n create a "LinkedIn OAuth2 API" credential with Organization Support off and Legacy off.
3. Import workflow.json, pick the credential on "Who am I" and "Post to my profile", and set the message in "Your post".
4. Run it. Change visibility in the last node if you want the post public.

n8n states the token lasts 60 days; reconnect when it expires. Company Page posting is not covered.
