# Espresso

[Espresso](https://app.osaas.io/dashboard/service/oshinongit-espresso) (serviceId `oshinongit-espresso`) is a high-performance paint application for the web, built with WebAssembly and Rust. In Eyevinn Open Source Cloud (OSC) it is a long-running service instance.

## What it can do
* Smooth freehand drawing with adjustable brushes and pixel-perfect precision.
* Runs entirely in the browser, powered by WebAssembly.

## Creating an instance
Create the instance with `create-service-instance` using `serviceId: "oshinongit-espresso"`. The name must be alphanumeric and at most 20 characters. Espresso has no dependencies and no other options.

```json
{ "name": "mycanvas" }
```

Wait with `wait-for-service-ready`, then use `describe-service-instance` to read the instance URL and open it in a browser to use the paint application. OSC CLI form: `osc create oshinongit-espresso mycanvas`.

## Options

| Option | Required | Type | Meaning |
|---|---|---|---|
| name | Yes | string | Name of the instance. Letters, digits and underscore only, at most 20 characters. |

Espresso has no other options.

## Resources
* [Espresso on GitHub](https://github.com/oshinongit/espresso)
* [WebAssembly](https://webassembly.org), the technology powering Espresso's performance
