# How to set up a Slack Notification Workspace

1. Go to https://api.slack.com/ and sign in

2. Create new workspace

3. Go to https://api.slack.com/apps and create new app for the workspace

4. Go to **Add features and functionalities** -> **Bots** -> **Review Scopes and Add**

5. In the **Bot Token Scopes** section add the following Permissions:
* > channels:manage
* > channels:read
* > chat:write
* > im:write
* > incoming-webhook
* > mpim:write
* > users.profile:read
* > users:read
* > users:read.email
* > users:write

6. Click on **Reinstall your app** for these changes to take effect 

7. In the **OAuth Tokens & Redirect URLs** section on the same page click **Install to workspace** -> **Allow**

8. Go to your Slack workspace and add the bot to the slack channel you want the notifications to be posted in

9. Copy the Bot User OAuth Access Token, paste it in the **Slack token** field in Notification for game web page and specify the slack channel you want the notifications to be posted in
