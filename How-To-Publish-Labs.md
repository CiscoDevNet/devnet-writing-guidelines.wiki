# To publish a Learning Lab:

To publish a Lab, the repo must be in the CiscoDevNet namespace on GitHub. Often this requirement means the author should transfer their repo to CiscoDevNet. The user must also have write permissions on the repo in question.

You can automatically publish a Lab to the staging server at https://testing-developer.cisco.com/learning by creating a release in GitHub when the repository has a webhook configured. The Staging environment requires a Cisco VPN connection.

After all work has been completed and merged:

## Create a Release in the GitHub repository

1. Go to the GitHub repo where the labs are stored.
1. Click **Releases** (over the colored bar, second from the right).
1. On the Release page for that repo, note the current version number (example: v0.82).
1. Click the **Draft a new release** button.
1. Enter a version number for this release, following the x.y or x.y.z versioning scheme, incrementing the number appropriately. Example: v0.83. If you are publishing a Pre-release to the staging server, append `-staging` to the release name.
1. Use a Release title that describes the collection of changes in the release (such as "Edits prior to GSX 2018") to indicate the reason for the release.
1. Enter any additional information in the text box.
1. If this release is only for fellow DevNet team members to look at (rather than DevNet end users), check the "This is a pre-release" box. 
1. Click **Publish Release**.

If the webhook is already set up for the repo, you can go to testing-developer.cisco.com/learning and enter the Lab ID in the URL like so to preview it:
testing-developer.cisco.com/learning/lab/**lab-id**/step/1

## Add the Required Webhook to Publish to Staging

With this specific webhook configuration, each time you create a release in GitHub, the changes will be published to testing-developer.cisco.com/learning. To set it up, follow these steps.

**Pre-requisite**

Ask a DevNet administrator for the Secret that is required for this webhook configuration.

1. Go to the repo in GitHub.
1. Click **Settings** > **Webhooks** > **Add webhook**.
1. In the webhook editor page, set the following items:
   **Payload URL**: https://devnet-int-svcs.cisco.com/api/githubs/githubWebhook/release
   **Content-type**: application/json
   **Secret**: (Get the value from DevNet Administrator)
   Select **Enable SSL verification**
   Under **Let me select individual events**, clear `Pushes` and select `Releases` 
1. Click `Add webhook`.

   On the bottom of the page, you can see the "Recent Deliveries" section, which logs all the events sent to the staging server. 

**Troubleshooting the webhook integration**

If you do not see your changes, it's possible that there's a JSON error or missing images, even though the service shows "200 OK" in the "Recent Deliveries" section. A DevNet admin can look at the build log if your changes do not appear on the staging server in a few minutes.

## Publish Release to Production

Publishing to production is performed by a DevNet staff member. 

Before you publish, your profile ID must be added to the "Git" in the Learning Labs system by an admin. If you cannot see any Gits in the "Search Gits" window, your username has not been added to any "Gits."

### Preliminary
   
1. Log in to the appropriate server ([production](https://developer.cisco.com/learning). (Note: If you just pushed a Lab in production, you may need to open a private/incognito window to log into production, as the browser may keep the staging token active.)
1. From the admin menu (gear icon in the upper right corner next to your login name), select **Manage Gits**. (Note: You must have Admin rights to access the git repository on the staging or production servers.)
1. If you have Admin rights but the Git page is not appearing, trying logging in on a Private/Incognito web browser page and selecting **Manage Gits**.

### For New Git Repos

If the Lab has never been published on this server:
1. Click **New Git** on the top right.
1. Fill in the **Gits** tab of the New Git form including Token, Owner/User, and Repo Name. 
   1. Token here is a GitHub token created by a Learning Labs admin. If you don't have one already, in GitHub, select **Profile** from your icon menu, then **Developer Settings** at the bottom, then select **Personal access tokens** and click **Generate new token**; you will then need to enter your GitHub password to generate a token, select *all* the top-level boxes for the token, then click **Generate token**).
   1. The Owner is the organization name, `CiscoDevNet`. 
   1. Repo Name is the GitHub repo name.
   1. In the **Permissions** list, choose the DevNet SME responsible for the lab, or **Publisher** if you don't see the SME in the list.
   1. If this is part of a particular learning track, find and select the proper track under the **Modules** tab.
   1. Click or clear **Active** flag depending on whether you want the Lab to publish immediately.

### For Both New and Previously Published Gits

If the lab has previously been published, content is changed through the GitHub repo and a release created in GitHub, and then published again:

1. On the **Gits** tab, search for the GitHub repo you want to publish. You must use the exact repository reference including hyphens, such as `devnet-alexa-skill`.
1. In the **Actions** column on the **Gits** tab, click the blue forward arrow icon. (Do *not* click on the hyperlinked name of the repo; this will just bring up a 404 error.)
1. In the Actions column on the Gits > Releases tab, click the blue triangle icon that corresponds to the release tag you want to release. (Do *not* click on the hyperlinked version number; this will also bring up a 404 error.)
1. On the resulting page, check the repo name and Release Tag value, and then click the **Yes** button to start publishing.
1. Check the number of labs ready to publish and then click **Next Step**.
1. Select or clear the checkboxes next to the labs you want to publish and click **Publish Now**.

If you need to change owners or the Token for the repo, follow these steps:
   1. In the Actions menu, to change settings overall for that repository, click the edit icon (blue pencil).
   1. Click or clear Active depending on whether you want the Lab to publish a release and be available for selection in Modules and Tracks.
   1. On the Labs tab, you can only set active to true or false and whitelist a lab on this page. If you click Whitelist, fill in the DevNet usernames that you want to access the lab.

### Creating a new Module

If you need to create an entirely new module, rather than individual labs:
1. Go to the **Modules** tab and click **+ New Module**.
1. Fill out the required fields in the web form, including Module Title, Description, and Permalink. The Permalink becomes the URL and should be unique. Use a Feedback link for DevNet Express modules and link to the public GitHub repo where Issues will be collected.
1. Look up the Hex value for the color category for the Module. For example, Cloud color category is rgb(62, 143, 201), which is #3E8FC9 (blue). Use that Hex value for the Background Header Color.
1. Press Ctrl+F to search within the page for the Lab ID you want to add to the module. 
1. Once the Lab ID is located, drag and drop the lab into the **Labs** area under **Selected Labs**.
1. Click **Create Module** to create and save the new Module. 

## Logging into the server

Contact a current Learning Labs administrator for access to the staging or production servers.

## Production versus Staging server

Staging requires a Cisco VPN connection and is on testing-developer.cisco.com/learning. The production and staging servers are not completely identical and can be synchronized.

For staging, if you have access, go to [https://testing-developer.cisco.com/learning](https://testing-developer.cisco.com/learning/publishing/gits) and search for the *exact repo name* (it doesn't do a search on partial names).

