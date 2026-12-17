# Post to a Facebook Page (n8n)

![n8n run of the Facebook Page template: all five steps succeeded](workflow-run.png)

Tested Dec 8, 2026 on n8n 3.4.4 (self-hosted). One text post, run by hand.
Full write-up with screenshots: https://labhounds.com/n8n-post-to-facebook-page/

1. Create a Meta app with pages_show_list, pages_read_engagement and pages_manage_posts, and **publish the app**. While it was unpublished, our posts were hidden from the public.
2. In n8n create a "Facebook Graph OAuth2 API" credential with those three as custom scopes.
3. Import workflow.json, pick the credential on "Get my Pages", and set page_name and message in "Your post".
4. Run it, then check the post while logged out.

The Page access token passes through the workflow, so execution saving is off. Leave it off, and do not share screenshots of node output.
