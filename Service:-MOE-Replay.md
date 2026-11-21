# MOE Replay

MOE REPlay (serviceId `realeyes-media-moe-replay`, [catalog page](https://app.osaas.io/dashboard/service/realeyes-media-moe-replay)) parses HLS manifests and creates live manifests on the fly. It is a long-running service instance.

## What it can do
* Turn an existing HLS manifest into a live manifest on the fly.
* Simulate live events or replays from on-demand content, and test live player behaviour without a live encoder.

## Creating an instance
Call `create-service-instance` with `serviceId: "realeyes-media-moe-replay"`. The only option is the instance name (alphanumeric, at most 20 characters). There are no dependencies.

```json
{ "name": "mymoereplay" }
```

Verify with `wait-for-service-ready` or `get-instance-status`, then use `describe-service-instance` for the service URL.

## Options

| Option | Required | Type | Meaning |
|---|---|---|---|
| name | Yes | string | Name of the instance. Alphanumeric, at most 20 characters. |

## Using the instance
The upstream README documents this endpoint for use in an HLS player:

```
https://<instance-url>/manifest?manifest=<manifestURL>&token=<tokenString>&startTime=0&type=m3u8
```

* `manifest`: URL where the source HLS manifest is hosted.
* `token`: optional token used to authenticate with the host of the manifest; omit the parameter if none is needed.
* `startTime` and `type`: optional.

The previous version of this page showed a `/replay?url=<encoded-source-url>` endpoint; the upstream README documents `/manifest` instead, so prefer that.

Example with the OSC CLI:

```bash
npx @osaas/cli create realeyes-media-moe-replay mymoereplay
```

## Resources
* [MOE Replay on GitHub](https://github.com/realeyes-media/moe-replay)
