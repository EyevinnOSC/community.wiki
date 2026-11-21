# Ad Normalizer

[Ad Normalizer](https://app.osaas.io/dashboard/service/eyevinn-ad-normalizer) (serviceId `eyevinn-ad-normalizer`) is middleware between an ad server and a client that needs processed ad assets for stitching or playback. In Eyevinn Open Source Cloud (OSC) it is a long-running service instance. Source: [Eyevinn/ad-normalizer](https://github.com/Eyevinn/ad-normalizer).

## What it can do
* Accept VAST requests, proxy them to your ad server, and return the creatives that are already available to stream (as an asset list in JSON or as VAST XML).
* Send creatives that have not been processed to [SVT Encore](https://docs.osaas.io/osaas.wiki/Service%3A-SVT-Encore.html) for transcoding.
* Orchestrate ad asset processing: handle Encore callbacks and queue finished transcodes for packaging by an [Encore Packager](https://docs.osaas.io/osaas.wiki/Service%3A-Encore-Packager.html), which calls back when the ad is packaged and ready for streaming.
* Use Redis/Valkey to track transcoded creatives and the URLs of packaged assets.

## Creating an instance
Create these first and confirm they are running (use `list-available-services` to confirm ids):
* A Redis-compatible store, for example [Valkey](https://docs.osaas.io/osaas.wiki/Service%3A-Valkey.html) (`valkey-io-valkey`).
* An S3-compatible bucket, for example [MinIO](https://docs.osaas.io/osaas.wiki/Service%3A-MinIO.html) (`minio-minio`), with a bucket for the packaged assets that allows public read.
* An [SVT Encore](https://docs.osaas.io/osaas.wiki/Service%3A-SVT-Encore.html) instance (`encore`) for transcoding.
* An ad server to proxy. If you have none, use the [Test Adserver](https://docs.osaas.io/osaas.wiki/Service%3A-Test-Adserver.html) (`eyevinn-test-adserver`); its VAST endpoint has the form `https://<tenant>-<name>.eyevinn-test-adserver.auto.prod-se.osaas.io/api/v1/vast`.
* An Encore Packager instance (`eyevinn-encore-packager`) that reads the packaging queue and whose callback URL is the Ad Normalizer instance URL.

Then call `create-service-instance` with `serviceId: "eyevinn-ad-normalizer"`:

```json
{
  "name": "demo",
  "EncoreUrl": "https://<tenant>-<encore-name>.encore.prod.osaas.io",
  "AdServerUrl": "https://<tenant>-<adserver-name>.eyevinn-test-adserver.auto.prod-se.osaas.io/api/v1/vast",
  "OutputBucketUrl": "s3://<bucket>",
  "RedisUrl": "redis://<host>:<port>",
  "AssetServerUrl": "https://<minio-host>/<bucket>",
  "EncoreProfile": "x264-1080p-medium",
  "OscAccessToken": "{{secrets.OSCTOKEN}}"
}
```

Check it with `wait-for-service-ready` or `describe-service-instance`. The instance URL has the form `https://<tenant>-<name>.eyevinn-ad-normalizer.auto.prod-se.osaas.io`.

## Options

| Option | Required | Type | Meaning |
|---|---|---|---|
| name | Yes | string | Name of the instance. Alphanumeric/word characters only (`^\w+$`), at most 20 characters. |
| EncoreUrl | Yes | string | URL of the SVT Encore instance that transcodes ad creatives. Mandatory dependency. |
| RedisUrl | No | string, sensitive | URL of the Redis/Valkey instance, using the `redis://` protocol and ideally including the port (for example `redis://203.0.113.10:10507`). Stores transcoded creatives and packaged asset URLs. Can be configured for cluster mode with the REDIS_CLUSTER flag. |
| AdServerUrl | Yes | string | Endpoint of the ad server that the normalizer proxies; it intercepts VAST/VMAP responses and substitutes transcoded asset URLs. For the Test Adserver the path is `/api/v1/ads`. |
| OutputBucketUrl | Yes | string | S3-compatible output location for packaged assets, for example `s3://demoassets`. The packager should use the output subfolder template `$EXTERNALID$/$JOBID$`. |
| KeyRegex | No | string | Regular expression whose matches are removed from the cache key. Default `[^a-zA-Z0-9]` (strips non-alphanumeric characters). |
| KeyField | No | string | Field used as key in Redis/Valkey. Default `universalAdId`; alternatives include `resolution` and `url`. Determines how assets are uniquely identified in the cache. |
| EncoreProfile | No | string | Encore profile used for transcoding. Default `program`. Any profile known to your Encore instance works, for example `x264-1080p-medium`. |
| AssetServerUrl | No | string | Public base URL where packaged assets are served (often a CDN, or the MinIO URL plus bucket name). If not set, the HTTP(S) version of OutputBucketUrl is used. |
| JitPackaging | No | boolean | Default false. When true, the normalizer does not create packaging jobs automatically (on-demand packaging). When false, completed transcodes are put on the packaging queue. |
| PackagingQueueName | No | string | Name of the Redis queue used for packaging jobs. Default `package`. Must match the queue the Encore Packager reads. |
| OscAccessToken | No | string, sensitive | OSC personal access token. Only needed when the Encore instance runs in OSC; not needed for self-hosted Encore. |

Store sensitive values (`RedisUrl`, `OscAccessToken`) as service secrets with `create-service-secret` (`serviceId: "eyevinn-ad-normalizer"`) and pass them as `{{secrets.NAME}}`; a reference must be the whole field value.

## Using the instance
Request the normalizer at `/api/v1/vast`:

```
% curl -v -H 'accept: application/json' "https://<tenant>-<name>.eyevinn-ad-normalizer.auto.prod-se.osaas.io/api/v1/vast?dur=30"
```

With a new instance and empty Redis the response is:

```json
{ "ASSETS": [] }
```

When processing succeeds, the `ASSETS` array contains asset descriptions compatible with the HLS interstitial standard. Transcoding jobs being created can be confirmed with `get-logs-for-instance`. To get VAST XML instead of the JSON asset list, send `accept: application/xml`.

Encore Packager setup for this pipeline: RedisUrl as for the normalizer, RedisQueue equal to PackagingQueueName, OutputFolder as an S3 URL with a trailing slash (for example `s3://demoassets/`), S3 credentials and S3EndpointUrl for your storage, and the Ad Normalizer instance URL as callback URL.

## Limitations
* Requires a working media pipeline (Encore, packager, S3 storage, Redis) in addition to an ad server.

## Resources
* [Ad Normalizer on GitHub](https://github.com/Eyevinn/ad-normalizer)
* [Encore Packager](https://github.com/Eyevinn/encore-packager)
* [OSC CLI](https://docs.osaas.io/osaas.wiki/User-Guide%3A-OSC-CLI.html)
