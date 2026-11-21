# AI Code Reviewer

AI Code Reviewer (serviceId `eyevinn-ai-code-reviewer`, [catalog page](https://app.osaas.io/dashboard/service/eyevinn-ai-code-reviewer)) is an open source web service that uses the OpenAI API to review a GitHub repository or pull request and produce findings with file and line references. It is a long-running service instance. License: MIT.

## What it can do
* Review a GitHub repository (default branch or a `/tree/<ref>` URL) or a single pull request (`/pull/<number>` URL) from a web UI.
* Report findings on code quality, potential bugs and style, with file and line references where they can be proven from the supplied context.
* Return the exact commit reviewed, the files included, and any truncation or limitations.

## Creating an instance
Find the id with `list-available-services`, read the options with `get-service-schema`, then call `create-service-instance` with `serviceId: "eyevinn-ai-code-reviewer"`. Instance names are alphanumeric, at most 20 characters. The service has no OSC service dependencies, but you need an OpenAI API key.

1. Store the key as a secret: `create-service-secret` with `serviceId: "eyevinn-ai-code-reviewer"`, name `openaikey` and your OpenAI API key as value.
2. Create the instance:

```json
{ "name": "myreviewer", "OpenAiApiKey": "{{secrets.openaikey}}" }
```

3. Use `wait-for-service-ready` or `get-instance-status`, then `describe-service-instance` to get the instance URL.

## Options

| Option | Required | Type | Meaning |
|---|---|---|---|
| name | Yes | string | Name of the instance. Alphanumeric, at most 20 characters. |
| OpenAiApiKey | Yes | string, sensitive | OpenAI API key used for the reviews. Store it as a service secret and pass `{{secrets.NAME}}`. |
| AssistantId | No | string | ID of an OpenAI Assistant. The catalog gives no further description; the upstream README does not document it. Leave empty unless you know you need it. |

`{{secrets.NAME}}` must be the entire field value. Overwriting a secret does not restart a running instance; use `restart-service-instance` afterwards. Use `update-service-instance` to change options (rolling restart).

## Using the instance
Open the instance URL and enter a GitHub repository or pull request URL in the UI. Accepted input is an HTTPS `github.com` URL for a repository, a repository `/tree/<ref>`, or a `/pull/<number>` URL. API docs are served by the service at `/api/docs` (upstream README).

Example with the OSC CLI:

```bash
npx @osaas/cli create eyevinn-ai-code-reviewer myreviewer \
  -o OpenAiApiKey="{{secrets.openaikey}}"
```

## Limitations
From the upstream README:
* Repository reviews include up to 20 prioritized text files; pull request reviews include up to 50 patches. Files are limited to 20,000 characters each and the total context to 100,000 characters.
* Selected source files or patches are sent to the OpenAI model. Do not submit code that your OpenAI data policy does not permit.
* The default limit is 10 reviews per client IP per hour and 2 simultaneous reviews per server process. These limits are not authentication; OSC's gate on instance URLs (everything except `/` unless the service defines public paths) is what restricts access.
* Only GitHub URLs are supported.

## Resources
* [AI Code Reviewer on GitHub](https://github.com/Eyevinn/ai-code-reviewer)
* [OpenAI API documentation](https://platform.openai.com/docs)
* [Working with Secrets](https://docs.osaas.io/osaas.wiki/User-Guide%3A-Working-with-Secrets.html)
