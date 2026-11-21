# Podcast Generator

[Podcast Generator](https://podcastgenerator.net) is an open source tool for creating and publishing a podcast website and RSS feed. In Eyevinn Open Source Cloud (OSC) it is the long-running service [`chambana-net-docker-podcastgen`](https://app.osaas.io/dashboard/service/chambana-net-docker-podcastgen) with up to 10 GiB of storage per instance. License: GPL-3.0. Source: [chambana-net/docker-podcastgen](https://github.com/chambana-net/docker-podcastgen).

## What it can do
* Upload audio episodes through a web interface and generate a podcast site.
* Publish an iTunes/Spotify-compatible RSS feed at `https://<instance-url>/feed.xml`.
* Manage episodes from an admin area at `https://<instance-url>/admin`.

## Creating an instance
There are no dependencies. Call `create-service-instance` with `serviceId: "chambana-net-docker-podcastgen"`:

```json
{ "name": "mypodcast" }
```

Wait with `wait-for-service-ready` (or `get-instance-status`) and read the URL with `describe-service-instance`. With the OSC CLI:

```bash
osc create chambana-net-docker-podcastgen mypodcast
```

## Options

| Option | Required | Type | Meaning |
|---|---|---|---|
| name | Yes | string | Name of the instance. Alphanumeric/word characters only (`^\w+$`, no spaces), at most 20 characters. |

The service has no other options.

## Using the instance
1. Open the instance URL. On first launch a setup wizard asks for podcast title and description (shown in the feed header and on the site), language (ISO code such as `en`), and an admin email and password. Choose a strong password.
2. Log in at `https://<instance-url>/admin`, click Add Episode, fill in title, description and publish date, upload an audio file (MP3 or M4A recommended) and publish. The episode appears on the site and in the feed `https://<instance-url>/feed.xml`.
3. Once at least one episode is published, submit the feed URL to directories such as [Apple Podcasts](https://podcastsconnect.apple.com) and [Spotify](https://podcasters.spotify.com).

Other OSC CLI commands:

```bash
osc list chambana-net-docker-podcastgen
osc remove chambana-net-docker-podcastgen mypodcast
```

## Limitations
* Storage is limited to 10 GiB per instance.

## Resources
* [Podcast Generator website](https://podcastgenerator.net)
* [Podcast Generator documentation](https://podcastgenerator.net/documentation)
* [docker-podcastgen on GitHub](https://github.com/chambana-net/docker-podcastgen)
