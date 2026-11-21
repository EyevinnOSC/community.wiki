# Chaos Stream Proxy

The [Eyevinn Chaos Stream Proxy](https://app.osaas.io/dashboard/service/eyevinn-chaos-stream-proxy) (serviceId `eyevinn-chaos-stream-proxy`) is an open source tool (Apache-2.0) that simulates network conditions and streaming errors for HLS and MPEG-DASH streams. It sits between the player and the streaming server and injects controlled impairments. In Eyevinn Open Source Cloud (OSC) it is a long-running service instance. Source: [Eyevinn/chaos-stream-proxy](https://github.com/Eyevinn/chaos-stream-proxy). This page also covers the Chaos Stream Proxy Configurator (`anderswassen-chaosproxy-config`).

## What it can do
* Simulate network impairments: artificial delays, throttling, timeouts and HTTP error status codes on selected segments.
* Run in CI/CD pipelines to test streaming applications against predefined error scenarios.
* Assess live stream resilience by simulating segment failures or network disruptions.
* Validate analytics and monitoring by generating specific errors and checking they are logged and reported.

## Creating an instance
Call `create-service-instance` with `serviceId: "eyevinn-chaos-stream-proxy"`. There are no dependencies on other OSC services.

```json
{ "name": "mychaos", "statefulmode": false }
```

Verify with `wait-for-service-ready` or `get-instance-status`. `describe-service-instance` returns the proxy URL, which follows the format `https://<instance-name>.eyevinn-chaos-stream-proxy.auto.prod-se.osaas.io`.

## Options

| Option | Required | Type | Meaning |
|---|---|---|---|
| name | Yes | string | Name of the instance. Alphanumeric/underscore only (`^\w+$`), at most 20 characters. |
| statefulmode | No | boolean | Enables stateful mode (disabled by default). Sets the `STATEFUL` environment variable. The proxy then keeps an in-memory cache of state about media requests, such as the initial sequence number of segments. This enables relative sequence numbers (`rsq`) on HLS and MPEG-DASH live streams, which target segments relative to where the live stream currently is (negative integers count backwards from the end), for example `delay=[{rsq:2, ms:5000}]`. The TTL of the cached state is set by the `TTL` environment variable, which defaults to 300 seconds. |

## Chaos Stream Proxy Configurator options
Service `anderswassen-chaosproxy-config` ([source](https://github.com/anderswassen/chaosproxy-config), Apache-2.0) is a configurator for building HLS delay configurations for the proxy. Create it with `create-service-instance`:

```json
{ "name": "mychaoscfg" }
```

| Option | Required | Type | Meaning |
|---|---|---|---|
| name | Yes | string | Name of the instance. Alphanumeric/underscore only (`^\w+$`), at most 20 characters. |

## Using the instance
### Simulate errors
To simulate different errors, append a stringified JSON as a query parameter to the proxy URL. Each corruption type uses its own format and targets specific segments:

`https://<chaos-proxy>/api/v2/manifests/hls/proxy-master.m3u8?url=<stream_url>&some_corruption=[{i:0},{i:1},...]`

Each {i:N} targets the Nth segment for corruption.

> **Note:** Replace `<chaos-proxy>` with your actual instance URL from `describe-service-instance` and `<stream_url>` with your target stream URL.

#### Available query parameters
<table>
  <thead>
    <tr>
      <th>PARAMETER</th>
      <th>DESCRIPTION</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>url</code></td>
      <td>Url path to the original HLS/MPEG-DASH stream (REQUIRED)</td>
    </tr>
    <tr>
      <td><code>delay</code></td>
      <td>Delay the response, in milliseconds, for a specific segment request</td>
    </tr>
    <tr>
      <td><code>statusCode</code></td>
      <td>Replace the response for a specific segment request with a specified status code response</td>
    </tr>
    <tr>
      <td><code>timeout</code></td>
      <td>Force a timeout for the response of a specific segment request</td>
    </tr>
    <tr>
      <td><code>throttle</code></td>
      <td>Send back the segment at a specified speed of bytes per second</td>
    </tr>
  </tbody>
</table>

To see what corruptions are available, see the list of [supported corruptions.](https://github.com/Eyevinn/chaos-stream-proxy?tab=readme-ov-file#corruptions)

## Test Use Cases and Examples

### Network Resilience Testing
Test how your streaming service handles various network conditions and failures:

**Segment delay of 3000ms on first and second segment of a HLS VOD stream:**
`https://<chaos-proxy>/api/v2/manifests/hls/proxy-master.m3u8?url=https://maitv-vod.lab.eyevinn.technology/VINN.mp4/master.m3u8&delay=[{i:0,ms:3000},{i:1,ms:3000}]`

**MPEG-DASH live stream with a segment download speed limited to 10kB/s on all segments:**
`https://<chaos-proxy>/api/v2/manifests/dash/proxy-master.mpd?url=<dash_stream_url>&throttle=[{i:*,rate:10000}]`

### Error Handling Validation
Test how your player responds to various HTTP error codes:

**Return 404 status code on sixth segment:**
`https://<chaos-proxy>/api/v2/manifests/hls/proxy-master.m3u8?url=<stream_url>&statusCode=[{i:5,code:404}]`

**Return 500 server error on all segments for specific bitrate:**
`https://<chaos-proxy>/api/v2/manifests/hls/proxy-master.m3u8?url=<stream_url>&statusCode=[{i:*,code:500}]`

### Timeout Scenarios
Simulate network timeouts to test player buffering and recovery:

**Force timeout on third segment:**
`https://<chaos-proxy>/api/v2/manifests/hls/proxy-master.m3u8?url=<stream_url>&timeout=[{i:2}]`

### Bandwidth Limitation Testing
Test adaptive bitrate behavior under various bandwidth constraints:

**Throttle segment download to 50kB/s for segments 10-15:**
`https://<chaos-proxy>/api/v2/manifests/hls/proxy-master.m3u8?url=<stream_url>&throttle=[{i:9,rate:50000},{i:10,rate:50000},{i:11,rate:50000},{i:12,rate:50000},{i:13,rate:50000},{i:14,rate:50000}]`

### Live Stream Robustness Testing
For live streams, test segment availability and real-time error handling:

**Introduce 2-second delay every 10 segments in live stream:**
`https://<chaos-proxy>/api/v2/manifests/hls/proxy-master.m3u8?url=<live_stream_url>&delay=[{i:9,ms:2000},{i:19,ms:2000},{i:29,ms:2000}]`

### Monitoring and Analytics Validation
Test if your monitoring systems correctly detect and report streaming issues:

**Mix multiple corruptions to create realistic failure scenarios:**
`https://<chaos-proxy>/api/v2/manifests/hls/proxy-master.m3u8?url=<stream_url>&delay=[{i:0,ms:1000}]&statusCode=[{i:3,code:404}]&throttle=[{i:5,rate:5000}]`

## Resources
* [Eyevinn Chaos Stream Proxy on GitHub](https://github.com/Eyevinn/chaos-stream-proxy)
* [Supported corruptions](https://github.com/Eyevinn/chaos-stream-proxy?tab=readme-ov-file#corruptions)
* [Chaos Maker](https://docs.osaas.io/osaas.wiki/Service%3A-Chaos-Maker.html), a visual configuration UI
