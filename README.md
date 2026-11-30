# rightsstatements.org CMS

This CMS uses [Jekyll](https://jekyllrb.com/).

## Deployment

Create a new OAuth app on GitHub [https://github.com/settings/applications/new](https://github.com/settings/applications/new)

![Oauth](files/images/gitHubOauthApp.png)

On [Netlify](https://www.netlify.com/) create a new deploy choosing the repository and using this configuration.

`Build & deploy` -> `Build settings`

![](files/images/buildSettings.png)

`Build & deploy` -> `Deploy contexts`

![](files/images/deployContexts.png)

On `Identity`, enable identity with GitHub as external provider.

![](files/images/identity.png)

In `Access control` -> `OAuth`, install an new GitHub provider and set the `Client ID` and `Client Secret` generated on GitHub.

![](files/images/OAuth.png)

## Implementing translations

[Transifex](https://www.transifex.com/graphthinking-gmbh/rightsstatementsorg/) is used to carry out translations of the website. The relevant resources are tagged with the category `website`. Please get in touch with the [maintainers](https://www.transifex.com/graphthinking-gmbh/rightsstatementsorg/settings/maintainers/) to add a new language to the project.

To incorporate updates or new translations:

* Install [`tx`](https://docs.transifex.com/client/introduction) and run [`tx pull`](https://docs.transifex.com/client/pull#command-options).
* Edit `_config.yml` and `_config_production.yml` to add keys and associated translations for the language you're editing.
* If provided, add any PDF documentation related to the translation to the `files` directory.

## Editing content

### Access CMS

Open [`/admin/`](https://rightsstatements.org/admin/) and log in with your GitHub account.

### Creating a new post

Add a **title**, **date**, **body** and click save.

![](files/images/createPost.png)

**By default new post are not published** and have the status *draft*, to publish them is necessary to click the `Publish` button

Is also possible to see a preview of the post by clicking `View Preview`, this link takes a while to load since new previews trigger separate build.

![](files/images/post.png)

Changing the status will only affect how is shown in the workflow view and not publish it.

![](files/images/workflow.png)

## Managing assets

Click media on the top bar.

![](files/images/media1.png)

Click upload and choose your asset.

![](files/images/media2.png)

New images can be added by pressing the button in the editor.

![](files/images/addImg.png)

Other files must be added as markdown.
 
```
[PDF]({{site.url}}/files/160611proposal_for_implementation_UND.pdf)
```




## 🚀 Automated deployments

This repository uses webhooks to trigger automatic deployments. There are 2 triggers:

1. When there's a change to the master branch, that branch will automatically be deployed to the acceptance environment.
2. When a release is done, the tag corresponding to the release will automatically be deployed to the production environment.

### ⚙️ How it Works

For each push or release event GitHub will automatically sent webhook messages to the Europeana deployment server. 
 Administrators of this repository can see these webhook messages (for some time) under 
`Settings` > `Webhooks` > select webhook `Edit` button > select `Recent deliveries` tab.
This repository has multiple webhooks but the ones used for deployments are push and release webhooks that start with
`https://jenkins`. The Europeana Jenkins server filters out the relevant events and triggers the deployment.

Here's how it works schematically:

```
[ GitHub release or push]
│
▼
[ GitHub webhook message sent ]
│
▼
[ Europeana deployment server filters unwanted events] ─► (it ignores changes to branches other than master or secondary release events)
|
▼
[ Europeana deployment triggered ] ──► (for releases, the tag of the last release is retrieved)
│
▼
[ Deployment started ]  ──► (checks out proper branch/tag, builds Docker image & deploys)
|
▼
[ Waiting max 8 minutes for deployment to complete ]
|
▼
[ Sending an email for failed deployments or if a deployment recovered from a previous failure ]
```

Keep in mind that:
1. The deployment server listens to `push` events of the master branch only. GitHub will also send a webhook message 
when a change to any another branch is done, but those will not trigger any deployments.

2. The deployment server listens to `release.release` and `release.deleted` events. Other release events (e.g.
`release.edit` or `release.published`) are ignored. For both release events we check with GitHub what the tag is of the
latest release and then build and deploy that. For deleted releases this means we automatically deploy the previous 
release.
   
3. While testing we noticed that sometimes sending a webhook message fails with error `We couldn't deliver this payload:
failed to connect to host`. When this happens the Europeana server didn't receive the message but you can click on 
`Redeliver` to retry sending the webhook message.
