# OGraf Template Editor

[OGraf Template Editor](https://app.osaas.io/dashboard/service/eyevinn-ograf-editor) (serviceId `eyevinn-ograf-editor`) is a web-based editor for creating broadcast graphics templates based on the [EBU OGraf open specification](https://github.com/ebu/ograf). In Eyevinn Open Source Cloud (OSC) it is a long-running service instance with up to 5 GiB of storage per instance. Source: [Eyevinn/ograf-editor](https://github.com/Eyevinn/ograf-editor).

## What it can do
* Build lower-thirds, scoreboards and other HTML-based graphics used in live television workflows on a drag-and-drop canvas.
* Place text, images, rectangles and circles, adjust style and layout in a property panel, and preview the finished template in real time.
* Export templates and serve them through the [OGraf Rendering Server](https://docs.osaas.io/osaas.wiki/Service%3A-OGraf-Rendering-Server.html) (`superflytv-ograf-server`) in a live production workflow.

## Creating an instance
The editor has no dependencies on other OSC services. Call `create-service-instance` with `serviceId: "eyevinn-ograf-editor"`:

```json
{ "name": "mygfx" }
```

Wait with `wait-for-service-ready` (or `get-instance-status`) and read the editor URL with `describe-service-instance`. The same with the OSC CLI:

```bash
npx -y @osaas/cli create eyevinn-ograf-editor mygfx
```

## Options

| Option | Required | Type | Meaning |
|---|---|---|---|
| name | Yes | string | Name of the editor instance. Alphanumeric/word characters only (`^\w+$`), at most 20 characters. |

The editor has no other options.

## Using the instance
Open the instance URL in a browser to use the editor. When a template is ready, export it from the editor and load it into your OGraf Rendering Server instance (see its page for the upload API and its S3 storage options) to serve and render it.

## Limitations
* Storage is limited to 5 GiB per instance.

## Resources
* [Eyevinn OGraf Editor on GitHub](https://github.com/Eyevinn/ograf-editor)
* [OGraf open specification on GitHub](https://github.com/ebu/ograf)
* [OGraf Rendering Server](https://docs.osaas.io/osaas.wiki/Service%3A-OGraf-Rendering-Server.html), to render and serve templates in a live production workflow
