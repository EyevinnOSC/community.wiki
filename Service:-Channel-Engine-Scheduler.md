# Getting Started

This tutorial walks you through how to setup a professional broadcast-style rundown interface for creating and managing linear TV channel schedules using the Channel Engine Scheduler. This web-based interface provides comprehensive tools for scheduling and managing video content for your Eyevinn Channel Engine instances.

Providing this service is the open source project [Channel Engine Scheduler](https://github.com/Eyevinn/channel-scheduler) and it is available as a service in [Open Source Cloud](https://app.osaas.io/browse/eyevinn-channel-scheduler).

## What is Channel Engine Scheduler?

The Channel Engine Scheduler is a web-based management interface that provides professional broadcast-style scheduling capabilities for Eyevinn Channel Engine instances. It features real-time status indicators, comprehensive content management, and automated Channel Engine lifecycle management.

## Key Benefits of Channel Engine Scheduler

* Professional schedule view with real-time status indicators
* Automated Channel Engine lifecycle management
* Webhook integration for status monitoring
* Live stream previews
* Intelligent content looping capabilities
* Searchable VOD library for easy content discovery
* One-click engine linking and creation

The Channel Engine Scheduler streamlines the process of managing linear TV channels by providing an intuitive interface that automates many of the complex tasks involved in channel scheduling and content management.

## Prerequisites

- If you have not already done so, sign up for an [OSC account](https://app.osaas.io).
- Existing Eyevinn Channel Engine instances or the ability to create new ones
- Video content (VOD files) ready for scheduling

## Limitations

- Requires active Channel Engine instances to manage
- Content must be accessible via HLS streaming format
- Real-time schedule updates depend on webhook connectivity

## Setting up Channel Engine Scheduler

### Step 1: Create Channel Engine Scheduler Instance

Navigate to the [Channel Engine Scheduler service](https://app.osaas.io/browse/eyevinn-channel-scheduler) in OSC web user interface.

Click on the "Deploy" button to create a new instance.

[Screenshot placeholder: OSC service page with Deploy button]

Enter the following values in the creation dialog:

- **Name**: `channel-scheduler` (or your preferred instance name)
- **OscAccessToken**: `{{secrets.osc_access_token}}` (optional, for OSC integration)

[Screenshot placeholder: Instance creation dialog with configuration fields]

You can also create the instance using the [OSC command line tool](https://docs.osaas.io/osaas-api-docs/docs/cli/usage.html):

```bash
% osc create eyevinn-channel-scheduler channel-scheduler \
  -o OscAccessToken="{{secrets.osc_access_token}}"

Instance created:
{
  id: 'demo-channel-scheduler',
  name: 'channel-scheduler',
  url: 'https://demo-channel-scheduler.eyevinn-channel-scheduler.auto.prod.osaas.io'
}
```

### Step 2: Access the Scheduler Interface

Once the instance is created, you can access the scheduler interface using the provided URL from the instance card.

[Screenshot placeholder: Instance card showing the scheduler URL]

Open the URL in your web browser to access the Channel Engine Scheduler interface.

[Screenshot placeholder: Channel Engine Scheduler main interface]

### Step 3: Configure Channel Engines

In the scheduler interface, you can either:

1. **Link existing Channel Engine instances**: Connect to already running Channel Engine instances
2. **Create new Channel Engine instances**: The scheduler can automatically create new engines when needed

[Screenshot placeholder: Channel Engine configuration interface]

To link an existing Channel Engine:
- Click on "Link Engine" 
- Enter the Channel Engine instance URL
- Verify the connection

To create a new Channel Engine:
- Click on "Create Engine"
- Configure the engine parameters
- The scheduler will automatically deploy and manage the engine

### Step 4: Add Content to VOD Library

Upload or configure your VOD content library:

1. Navigate to the VOD Library section
2. Add content by providing HLS manifest URLs
3. Add metadata such as title, duration, and description
4. Organize content into categories for easier scheduling

[Screenshot placeholder: VOD Library interface with content management]

### Step 5: Create a Schedule

Create your first channel schedule:

1. Select or create a Channel Engine instance
2. Navigate to the Schedule view
3. Add content blocks by dragging VODs from the library
4. Set start times and durations
5. Configure looping behavior if needed

[Screenshot placeholder: Schedule interface with content blocks and timeline]

The scheduler provides a professional rundown view with:
- Real-time status indicators
- Content preview capabilities
- Automatic conflict detection
- Easy drag-and-drop scheduling

### Step 6: Monitor Channel Status

The scheduler provides real-time monitoring of your channels:

- Channel status indicators (running, stopped, error)
- Live preview of current content
- Performance metrics and analytics
- Webhook status monitoring

[Screenshot placeholder: Channel monitoring dashboard]

## Managing Multiple Channels

The Channel Engine Scheduler can manage multiple channels simultaneously:

1. Create separate schedules for each channel
2. Use the dashboard view to monitor all channels
3. Switch between channel views using the navigation menu
4. Set up automated scheduling rules for recurring content

[Screenshot placeholder: Multi-channel dashboard view]

## Webhook Integration

Configure webhooks for external system integration:

1. Navigate to Settings > Webhooks
2. Add webhook endpoints for status updates
3. Configure event triggers (channel start, content change, errors)
4. Test webhook connectivity

[Screenshot placeholder: Webhook configuration interface]

## Advanced Features

### Intelligent Content Looping

Configure automatic content looping with:
- Smart gap filling between scheduled content
- Automatic repeat detection
- Intelligent content selection based on duration

### Live Stream Previews

Monitor your channels with:
- Real-time preview windows
- Quality monitoring
- Stream health indicators

### Automated Engine Management

The scheduler can automatically:
- Start and stop Channel Engine instances
- Handle engine restarts on failure
- Scale resources based on demand

## Troubleshooting

Common issues and solutions:

- **Channel not starting**: Check VOD content accessibility and Channel Engine status
- **Schedule conflicts**: Use the conflict detection feature to identify and resolve overlaps
- **Webhook failures**: Verify endpoint availability and authentication

## Additional Documentation

For more information about Channel Engine and related services:
- [Channel Engine service documentation](https://docs.osaas.io/osaas.wiki/Service%3A-FAST-Channel-Engine.html)
- [Channel Engine Bridge documentation](https://docs.osaas.io/osaas.wiki/Service%3A-Channel-Engine-Bridge.html)
- [Open Source Channel Engine project](https://github.com/Eyevinn/channel-engine)