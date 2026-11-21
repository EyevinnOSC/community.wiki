# draw.io

[draw.io](https://app.osaas.io/dashboard/service/jgraph-drawio) (diagrams.net, serviceId `jgraph-drawio`) is an open-source diagramming tool for flowcharts, network diagrams, UML, entity-relationship diagrams and more. It runs in the browser, so on Eyevinn Open Source Cloud (OSC) you get your own self-hosted diagramming environment where no data is sent to a third-party server. It is a long-running service instance. License: Apache-2.0.

## What it can do
* Create flowcharts, network diagrams, UML and entity-relationship diagrams in the browser.
* Work without login.
* Save diagrams to browser local storage, or to a file on your computer (XML, PNG, SVG, PDF), or to a configured storage backend (Google Drive, OneDrive, GitHub, GitLab).

## Creating an instance
draw.io has no dependencies on other OSC services. Create it with `create-service-instance`, `serviceId: "jgraph-drawio"`:

```json
{ "name": "mydiagrams" }
```

Wait for it to be running (`wait-for-service-ready` or `get-instance-status`) and get the URL with `describe-service-instance`.

## Options

| Option | Required | Type | Meaning |
|---|---|---|---|
| name | Yes | string | Name of the instance. Letters, digits and underscore only (`^\w+$`), at most 20 characters. |

draw.io has no other options.

## Using the instance
Open the instance URL in a browser, create a new diagram or open an existing one with File, Open.

With the OSC CLI:

```bash
osc create jgraph-drawio mydiagrams
```

## Resources
* [draw.io documentation](https://www.drawio.com/doc/)
* [GitHub repository](https://github.com/jgraph/drawio)
