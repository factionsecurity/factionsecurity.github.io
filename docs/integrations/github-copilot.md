---
keywords: "GitHub Copilot, AI provider, GitHub App, device flow, source code review, repository access, Dependabot alerts, code scanning alerts, CodeQL, sandbox, Enterprise Managed Users"
description: "Run Faction's AI prompts on each tester's own GitHub Copilot seat, let prompts read an application's source repositories, Dependabot alerts and code scanning alerts, and see how the Copilot runtime is sandboxed."
---

# GitHub Copilot

!!! note "Enterprise feature"
    The GitHub Copilot integration is part of the commercial edition of Faction. It is not included in OWASP Faction, the open source edition. In OWASP Faction there is no **GitHub Copilot** provider type, no **GitHub** or **Repository access** card on the **AI Configuration** page, and no GitHub card on the profile page.

Faction can run its AI prompts through GitHub Copilot. Each tester links their own GitHub account, and from then on the editor's AI prompts and **Ask AI** run on that tester's Copilot seat. With repository access turned on, the same prompts can also read the source code of the application under test, and its Dependabot and code scanning alerts, so the AI can cite real files and line numbers.

## How it works

- **Each tester connects as themselves.** There is no shared service account. A tester links their GitHub account once, and requests are billed to their own Copilot plan.
- **Your organization brings its own GitHub App.** Faction ships with no GitHub credentials. An organization owner registers a GitHub App, and an administrator pastes its client ID into Faction.
- **The AI sees what the tester can see.** Repository reads use the tester's own GitHub access. A repository the tester can't open on GitHub can't be read through Faction either.
- **Everything is read-only.** Faction never clones a repository, never writes repository content to disk and never changes anything on GitHub.
- **It is hidden until it is configured.** Without a client ID there is no Copilot provider type and no GitHub card.

Setting it up has four parts: register the GitHub App, enter its client ID, add a Copilot provider, and have each tester connect. Repository access is an optional fifth step.

## 1. Register a GitHub App

An organization owner does this once, on GitHub. Use a **GitHub App**, not an OAuth App: only GitHub Apps issue expiring user tokens.

1. On GitHub, open your organization, then **Settings → Developer settings → GitHub Apps → New GitHub App**.
2. Tick **Enable Device Flow**. Faction uses the device flow, so no callback URL is needed and Faction can run at any address.
3. Leave **Expire user authorization tokens** on, which is the default.
4. Set the permissions for what you want Faction to do (next section).
5. Create the App, then copy its **Client ID**. The client ID is not a secret. Don't generate a client secret; Faction doesn't use one.

### Permissions

Every permission is read-only, and no organization permissions are needed. Grant only the rows you need.

| What you want | Permission to grant | Level |
|---|---|---|
| Run AI prompts on testers' Copilot seats | Account permissions: the Copilot permission GitHub lists for Copilot requests | As GitHub offers it |
| Let the AI browse, read and search source code | Repository permissions: **Contents** | Read-only |
| Let the AI list Dependabot alerts | Repository permissions: **Dependabot alerts** | Read-only |
| Let the AI list code scanning (CodeQL) alerts | Repository permissions: **Code scanning alerts** | Read-only |

GitHub selects **Metadata** (read-only) automatically when you grant any repository permission.

If you only want Copilot as an AI provider, the first row is enough and the App doesn't need to be installed on any repository. Each repository permission you leave out simply makes that tool report the repository as not visible.

### Install the App on your repositories

For repository access, install the App on the repositories Faction should read, or on all repositories: on the App's page, choose **Install App** and pick the repositories.

!!! warning "Without the installation, nothing can be read"
    A tester who has access to a repository on GitHub still gets "not visible" in Faction until the App is installed on that repository.

When you add permissions to an App that is already installed, an organization owner has to approve the new permissions on the installation. If a tester's reads fail after that, have them disconnect and connect again on their profile page.

## 2. Enter the client ID in Faction

Go to **Admin → Content & Reporting → AI Configuration** and find the **GitHub** card.

1. Paste the client ID into **GitHub App client ID**.
2. Click **Save GitHub**.

The card then shows **Configured**.

![The GitHub card on the AI Configuration page with a client ID saved](../files/copilot-github-card.png)

!!! warning "Changing the client ID disconnects everyone"
    A tester's connection belongs to the App that issued it. Saving a different client ID, or clearing the saved one, removes every tester's connection, and each of them has to connect again. Faction asks you to confirm and tells you how many users are connected.

Faction stores each tester's GitHub tokens encrypted. That needs the server's encryption key (`SSO_ENCRYPTION_KEY`) to be set by whoever runs the deployment. Without it, connecting fails with "Faction's encryption key must be configured before GitHub Copilot can be connected".

## 3. Add a GitHub Copilot provider

Saving the client ID makes Copilot available, but no prompt uses it until you add it as a provider. On the same page, under AI providers:

1. Click **Add Provider**.
2. Enter a **Name**, such as "Copilot", and choose **GitHub Copilot** as the **Provider**. If it isn't in the list, the client ID from step 2 hasn't been saved.
3. Leave **Provider enabled** ticked and click **Add Provider**.

There is no API key to enter and no model to choose. The provider uses the GitHub account of whoever runs the prompt, and the model that person picked on their profile.

![The Add AI Provider dialog with GitHub Copilot chosen as the provider](../files/copilot-provider-dialog.png)

Then choose what runs on it:

- **Everything by default.** Click **Make default** on the provider's row. **Ask AI**, title suggestions and every prompt set to **Default provider** then use Copilot.

    ![The AI Providers list with a Make default button on the Copilot row](../files/copilot-make-default.png)

    The row then shows a **Default** badge:

    ![The Copilot provider marked as the default](../files/copilot-provider-list.png)

- **Only some prompts.** Edit a prompt and choose the Copilot provider under **Provider**. Its **Model** field then reads "Chosen by each tester".

    ![The Edit Prompt dialog with Copilot as the provider](../files/copilot-prompt-provider.png)

See [AI Configuration](../templating/ai-configuration.md#prompts) for the other prompt settings.

**Test Connection** on a Copilot provider checks your own linked account by listing the models available to you. It doesn't spend any Copilot requests. Save the provider and connect your own GitHub account (step 4) before you use it.

## 4. Connect your GitHub account

Every user who runs AI prompts on Copilot does this once, administrators included. An administrator can't do it for them. You need a Copilot seat on the GitHub account you connect.

1. Open the user menu, choose **My Profile**, find the **GitHub** card and click **Connect GitHub**. The first time you run a Copilot prompt without a connection, the same steps appear in the editor.

    ![The GitHub card on the profile page with the Connect GitHub button](../files/copilot-connect-github.png)

2. Faction shows a short code and a link to `github.com/login/device`. Open the link, enter the code and approve.

    ![The GitHub card showing a one-time code and the link to enter it at](../files/copilot-connect-code.png)

3. The card switches to connected by itself. Choose a **Model**: **Auto**, or one of the models GitHub lists for your account. Copilot prompts don't run until you have chosen one.

    ![The GitHub card connected, with a model chosen](../files/copilot-profile-card.png)

**Disconnect** deletes the tokens Faction stored and your model choice. Faction never sees your GitHub password.

| What you see | What it means | What to do |
|---|---|---|
| "Connect your GitHub account to use GitHub Copilot." | You aren't connected, GitHub rejected the stored connection, or the administrator changed the GitHub App. | Connect again. |
| "Choose the GitHub Copilot model to use." | You are connected but haven't picked a model. | Pick one on the card. |
| "The GitHub Copilot model you chose is no longer available to you. Choose another." | Your plan or your organization's policy changed. Faction never switches model silently. | Pick another model. |
| "Your GitHub account can't use Copilot through Faction. Ask your GitHub admin." | No Copilot seat, or your organization blocks the App. Reconnecting won't help. | A GitHub administrator enables Copilot for you and allows the App. |
| "GitHub refused the request. The GitHub App is probably missing a permission. Ask your administrator to check the App's permissions." | GitHub said no to a request Copilot made for you. | An administrator checks the App's permissions and that they were approved on the installation. |
| "Copilot could not complete the request. If this keeps happening, ask your administrator to check the GitHub App's permissions." | The request failed for a reason Faction couldn't identify. | Try again. If it repeats, tell your administrator. |
| "Copilot is busy, try again shortly." | Every slot was in use. Nothing ran. | Try again. |
| "Copilot was interrupted, try again." | The request timed out or was cut off. | Try again. |

## 5. Repository access (optional)

Repository access lets chosen prompts read the source code of the application being assessed. Excerpts of that code are sent to GitHub Copilot as part of the conversation.

### Turn it on

Once a client ID is saved, a **Repository access** card appears under the **GitHub** card on the **AI Configuration** page.

1. Switch the card to **Enabled**. It is off by default.
2. Tick **Allow in "Ask AI" queries** if **Ask AI** should be able to read repositories.
3. Under **Prompts that may read repositories**, tick each prompt that should have access. Only prompts that run on GitHub Copilot can be ticked.
4. Click **Save Repository access**.

![](../files/copilot-repository-access-card.png)

!!! note "Web access and repository access never run together"
    A prompt with **Allow web search & page fetch** turned on is not given the repository tools, even if it is ticked here, so source code can never be sent on to another site. The same applies to **Ask AI**: while **Allow web search in "Ask AI" queries** is on, no Ask AI question can read repositories.

### Add repositories to an application

Open the application and find **Source repositories**, under its URLs.

![](../files/copilot-source-repositories.png)

| Field | What to enter |
|---|---|
| Repository | `owner/name` or a `github.com` URL |
| Branch | Optional. Blank means the repository's default branch |
| Label | Optional. A name such as "API" or "Mobile app" that helps the AI pick the right one |

Click **Save repositories**. This saves separately from the rest of the application form.

An application can list up to 20 repositories, on github.com only. A repository can be listed once, with one branch.

### What the AI can do

When a permitted prompt runs on an assessment whose application has repositories, the AI can:

| It can | Details |
|---|---|
| List the application's repositories | Name, branch and label |
| List a directory | One level at a time, up to 200 entries |
| Search the code | Up to 20 matching files with short fragments. Searches the default branch only |
| Read a file | Numbered lines, 200 at a time by default and at most 400, so findings can cite line numbers |
| List Dependabot alerts | Package, ecosystem, manifest, severity, advisory and fixed version. Up to 50 |
| List code scanning alerts | Rule, severity, tool, file and line range. Up to 50 |

It can only name repositories that are listed on the application. A request for any other repository is refused before GitHub is contacted. Files over 1 MB and non-text files can't be read.

**Ask AI** works the same way from any editor that has it, including the assessment notebook, where the answer is added below the current note instead of replacing it. For example, open a note, click **Ask AI** and type "Get my Dependabot alerts from GitHub and summarize them here."

![](../files/copilot-notebook-ask-ai.png)

The AI reads the alerts for the application's repositories and writes the summary into the note:

![](../files/copilot-notebook-ask-ai-result.png)

The same works for source code, for example "Summarize how authentication works in the API repository, with file and line references."

### When a repository can't be read

The AI is told why, and normally says so in its answer.

| The AI reports | Likely cause | Fix |
|---|---|---|
| The repository isn't visible to the tester | The tester has no access on GitHub, the App isn't installed on that repository, or the App lacks the permission | Check the installation, the App's permissions and the tester's GitHub access |
| The tester's GitHub account isn't connected | No connection, or GitHub rejected it | The tester connects on their profile page |
| The tester's role doesn't include security alerts | Reading alerts needs more than read access to the repository | Give the tester a GitHub role that includes alerts |
| The alerts aren't enabled for the repository | Dependabot or code scanning is turned off on GitHub | Enable it on the repository |
| Access was blocked by the organization's IP allow list | GitHub refuses Faction's address | Add Faction's outbound address to the allow list |
| GitHub is rate-limiting requests | Most often code search | Wait and try again |

## Security and sandboxing

The Copilot runtime is an AI agent. Faction treats it as untrusted code and runs it in its own locked-down containers, apart from the Faction backend.

```text
backend ── copilot-gateway ── copilot-runner ── copilot-egress ── GitHub
```

| Container | What it does |
|---|---|
| `copilot-gateway` | A plain relay. It is the backend's only route to the runner, and it only accepts connections from the backend side, so the runner can't open a connection back to the backend |
| `copilot-runner` | Starts one short-lived Copilot process per request and removes it when the request ends |
| `copilot-egress` | An allowlist proxy. It is the runner's only way out |

**The runner can't reach your data.**

- It shares no network with the backend, the database or file storage, and publishes no ports.
- It holds none of Faction's secrets: no database password, no signing keys, no encryption key.
- Assessment data reaches it only as the text of the conversation the backend sends.

**The runner can only talk to GitHub.**

- All outbound traffic goes through the egress proxy, which allows HTTPS to GitHub's API and the Copilot API hosts and refuses everything else.
- The proxy fails closed: with an empty or invalid allowlist it doesn't start, and the runner then has no way out.

**The agent has no tools of its own.**

- Copilot's built-in abilities are switched off: no shell, no file access, no URL fetching, no MCP servers, no git.
- The only tools it can call are Faction's, and each call is carried out by the backend, which applies the same permission and assessment-scope checks as the web UI.
- The backend starts every conversation. The runner never initiates anything.

**Each request is isolated.**

- One process per request, with a fresh empty home directory held in memory.
- The containers run as a non-root user with a read-only file system, all Linux capabilities dropped and no privilege escalation.
- Every request has limits on time, memory, CPU and the number of tool calls (30). A request that exceeds one is stopped, along with everything it started.

**Tokens are handled narrowly.**

- A tester's GitHub tokens are stored encrypted in Faction's database.
- The runner receives a short-lived access token in memory for one request only. Refresh tokens never leave the backend.
- Access tokens expire after about 8 hours and are renewed automatically.

**Data protection applies as usual.**

- When anonymization is on, tool results, including repository content, are masked before the AI sees them, the same as for every other provider. See [AI Configuration](../templating/ai-configuration.md).
- Logs record request IDs, outcomes and timings. They don't contain prompt text, file content, search text or tokens.

## Enterprise Managed Users

With GitHub Enterprise Managed Users, your identity provider issues the GitHub accounts and Copilot seats go to those same accounts.

- Testers connect with their managed account. A personal GitHub account can't be given access to a managed enterprise's repositories.
- Register the GitHub App inside the enterprise, because managed users are restricted in which outside apps they can use.
- If your enterprise restricts API access by source address, add Faction's outbound address to the IP allow list.

## What isn't supported

- GitHub Enterprise Server (self-hosted) and `ghe.com` data-residency tenants. The integration works with github.com, including Enterprise Cloud.
- Other code hosts, such as Azure DevOps, GitLab and Bitbucket.
- Source code for AI providers other than GitHub Copilot.
- Changing anything on GitHub, or running a new code scan.
