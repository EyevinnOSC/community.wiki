# Open Teleprompter

[Open Teleprompter](https://app.osaas.io/dashboard/service/eyevinn-teleprompter) (serviceId `eyevinn-teleprompter`) is a simple, browser-based teleprompter for video production. In Eyevinn Open Source Cloud (OSC) it is a long-running service instance that serves the teleprompter web interface. Source: [Eyevinn/teleprompter](https://github.com/Eyevinn/teleprompter).

## What it can do
* Display a pasted script as a scrolling teleprompter in the browser.
* Adjust scroll speed, font size and direction.
* Be opened from any device that can reach the instance URL, for example controlling scroll speed from a phone while reading from a laptop.

## Creating an instance
Open Teleprompter has no dependencies on other OSC services. Create it with `create-service-instance`, `serviceId: "eyevinn-teleprompter"`:

```json
{ "name": "myprompt" }
```

Use `wait-for-service-ready` or `get-instance-status` to confirm it is running, then `describe-service-instance` for the instance URL. With the OSC CLI:

```bash
npx -y @osaas/cli create eyevinn-teleprompter myprompt
```

## Options

| Option | Required | Type | Meaning |
|---|---|---|---|
| name | Yes | string | Name of the instance. Alphanumeric, at most 20 characters. |

There are no other options.

## Using the instance
Open the instance URL in a browser, paste your script into the text area, adjust font size and scroll speed with the on-screen controls, and press **Start** to begin scrolling.

## Resources
* [Open Teleprompter on GitHub](https://github.com/Eyevinn/teleprompter)
