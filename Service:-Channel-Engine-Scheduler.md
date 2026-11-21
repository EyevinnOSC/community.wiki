# Channel Engine Scheduler

[Channel Engine Scheduler](https://app.osaas.io/dashboard/service/eyevinn-channel-scheduler) (serviceId `eyevinn-channel-scheduler`) is a web-based, broadcast-style rundown interface for creating and managing linear TV channel schedules for Eyevinn Channel Engine instances. In Eyevinn Open Source Cloud (OSC) it is a long-running service instance with up to 10 GiB of storage. License: MIT. Source: [Channel Engine Scheduler](https://github.com/Eyevinn/channel-scheduler).

## What it can do
* Professional schedule view with real-time status indicators.
* Automated Channel Engine lifecycle management: create, start, stop and link engines from the interface.
* Webhook integration for status monitoring.
* Live stream previews.
* Intelligent content looping.
* Searchable VOD library for content discovery.

## Creating an instance
You need existing Eyevinn Channel Engine instances or the ability to create new ones (see [FAST Channel Engine](https://docs.osaas.io/osaas.wiki/Service%3A-FAST-Channel-Engine.html)), and VOD content available as HLS.

1. Store your OSC personal access token (found in settings under API) as a service secret with `create-service-secret` (`serviceId: "eyevinn-channel-scheduler"`, for example name `osctoken`).
2. Create the instance with `create-service-instance` using `serviceId: "eyevinn-channel-scheduler"`. The instance name must be alphanumeric and at most 20 characters.

```json
{ "name": "channelscheduler", "OscAccessToken": "{{secrets.osctoken}}" }
```

3. Wait with `wait-for-service-ready` or `get-instance-status`, then read the URL with `describe-service-instance`.

OSC CLI example:

```bash
% osc create eyevinn-channel-scheduler channelscheduler \
  -o OscAccessToken="{{secrets.osctoken}}"

Instance created:
{
  id: 'demo-channel-scheduler',
  name: 'channelscheduler',
  url: 'https://demo-channel-scheduler.eyevinn-channel-scheduler.auto.prod-se.osaas.io'
}
```

## Options

| Option | Required | Type | Meaning |
|---|---|---|---|
| name | Yes | string | Name of the instance. Letters, digits and underscore only; on OSC at most 20 characters. |
| OscAccessToken | Yes | string, sensitive | Your OSC personal access token, used by the scheduler to launch Channel Engine instances. Store as a service secret and pass as `{{secrets.NAME}}`. The catalog marks it as system-generatable. |

A `{{secrets.NAME}}` reference must be the whole field value. Overwriting a secret does not restart a running instance.

## Using the instance
Open the instance URL in a browser.

<img width="1459" height="921" alt="Channel Engine Scheduler interface" src="https://github.com/user-attachments/assets/db5a7fa0-d17a-4eb9-8c93-3ab5c2557694" />

**Configure Channel Engines.** To create an engine for a schedule, use "Create Engine" in the interface; the scheduler deploys and manages the engine.

<img width="787" height="594" alt="Create engine" src="https://github.com/user-attachments/assets/36924cab-c143-4d76-86f2-82e845c0e7ff" />

**Add content to the VOD library.** In the VOD Library section add content by providing HLS manifest URLs, plus metadata such as title, duration and description.

<img width="1422" height="911" alt="VOD library" src="https://github.com/user-attachments/assets/da349052-a612-4f6d-a9aa-5e897d315340" />

**Create a schedule.** Select or create a Channel Engine instance, open the Schedule view and add content blocks with the plus sign on a VOD.

<img width="1452" height="923" alt="Schedule view" src="https://github.com/user-attachments/assets/f92006e3-0b5b-4c42-a792-a653a555144c" />

**Monitor channel status.** The interface shows channel status indicators (running, stopped, error), a live preview of current content and webhook status.

<img width="1425" height="509" alt="Channel status" src="https://github.com/user-attachments/assets/738914d8-89b9-40fe-9d5c-d5121f5b3993" />

**Multiple channels.** Create separate schedules per channel, use the dashboard view to monitor all channels and switch between channel views with the navigation menu.

<img width="1407" height="885" alt="Multiple channels" src="https://github.com/user-attachments/assets/259dd291-d49f-4ef8-b5b1-5fc0025c0bc8" />

Troubleshooting:
* Channel not starting: check VOD content accessibility and Channel Engine status.
* Schedule conflicts: use the conflict detection feature to find overlaps.
* Webhook failures: verify endpoint availability and authentication.

## Limitations
* Requires active Channel Engine instances to manage.
* Content must be accessible via HLS.
* Real-time schedule updates depend on webhook connectivity.

## Resources
* [Channel Engine service documentation](https://docs.osaas.io/osaas.wiki/Service%3A-FAST-Channel-Engine.html)
* [Channel Engine Bridge documentation](https://docs.osaas.io/osaas.wiki/Service%3A-Channel-Engine-Bridge.html)
* [Open Source Channel Engine project](https://github.com/Eyevinn/channel-engine)
* [Channel Engine Scheduler on GitHub](https://github.com/Eyevinn/channel-scheduler)
