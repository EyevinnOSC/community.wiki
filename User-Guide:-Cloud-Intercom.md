# User Guide

Instructions on how to use Intercom in Open Source Cloud.

## Prerequisites

- An Open Source Cloud account
- An Intercom service instance created by your Tenant administrator

## Login and Open Intercom app

Log on to https://app.osaas.io/ and browse for the service called Intercom. When selected, click “Open application” on the service card.

<p align="center">
  <img width="327" alt="launch-app" src="https://github.com/user-attachments/assets/7aa5afd4-1d47-4595-b95b-9582e125763f" />
</p>
 
## Enter your Settings

When entering the Intercom application for the first time, you will be prompted to enter a username and your input and output device. These can be changed later. If your device does not show in the list, try to refresh the devices by clicking the refresh button next to Devices. Once you have entered your information, press 'Save' to continue.

**Note:** On some devices, you are not able to change the input device or output device and instead the device’s main settings will be used.

<p align="center">
  <img width="550" alt="enter-user-settings" src="https://github.com/user-attachments/assets/ec97343b-069c-4ae4-91e0-47b7e8767456" />
</p>

## Overview

You will then be redirected to the landing page. On this page, you will be able to view all productions and saved configurations you have access to and also manage or create new ones. If you wish to change your user settings, you can click on the settings icon in the top right corner.

<p align="center">
  <img width="1916" alt="landing-page" src="https://github.com/user-attachments/assets/7fa8207b-4b34-4c22-be82-cd97b871927d" />
</p>

## Creating a Production

To create a new production, on the landing page press the ‘Create’ button in the top right corner. Then, enter a name for your production, and a name for a production line. It is mandatory to have both a production name and one line in your production. You can add more lines to your production by pressing the ‘Add Line’ button.

If you wish to use the line you are creating for an audio feed, for example, if you wish to use program audio as the input for that line, you can check the ‘This line will be used for an audio feed checkbox.

Press ‘Create Production’ when you have created all the lines you want. You can add more lines to the production later.

<p align="center">
  <img width="687" alt="create-productions" src="https://github.com/user-attachments/assets/d2fa3bef-7a22-413c-ac32-d58d9380c174" />
</p>

## Joining a Production Line

To join a production, click on a production on the landing page to expand it. From there you can choose what line to join. You will be able to join more lines in the production later.

<p align="center">
  <img width="1469" alt="join-line" src="https://github.com/user-attachments/assets/287f3e86-2866-4b81-b718-677ed3d9ba84" />
</p>

### Joining a Line with an Audio Feed

If you wish to join a line marked for an audio feed (purple background and TV icon), you will have two options when joining the line. You can choose to join the line either as a listener or as the audio feed. By default, the option to join the line as a listener is selected. By joining the line as a listener, you will be able to listen on the line but not speak. By joining as the audio feed, you will only be able to have an input, but not listen. For example, you might want to have a program audio as the input on an audio feed line.

<p align="center">
  <img width="461" alt="join-audio-feed" src="https://github.com/user-attachments/assets/f807728d-821a-41cc-8de2-ea3ff4f3e34a" />
</p>

## View and Manage Calls

After joining a line, you will be directed to a page where you can manage your calls. From there, you can mute both your speaker and microphone. By default, your microphone is muted. When muted, you can press and hold the ‘Push To Talk’ button to talk.

If you have joined a line for an audio feed, your control buttons will look different. If you have joined the audio feed line as a listener, you will only be able to listen to the call and if you have joined the audio feed line as the audio feed, you will only be able to mute/unmute the audio you use as input.

**Note:** Managing volume on individual calls is not available as a feature on iOS devices including iPhones and iPads. This is due to constraints on these devices.

<p align="center">
  <img width="1405" alt="line-types" src="https://github.com/user-attachments/assets/434ecbe5-b7ad-46b9-a4d1-3c50c46aa4de" />
</p>

There are keyboard shortcuts to handle the calls which can be configured in the "Hotkeys" section. Clicking on the Kebab Menu on the top of the call card will display a dropdown with several options like "Hotkeys".

<table align="center">
  <tr>
    <td align="center">
      <img width="491" alt="hotkeys" src="https://github.com/user-attachments/assets/6a3a8e9e-e738-4268-a61e-340bbb7b40b3" /> 
    </td>
    <td align="center">
      <img width="479" alt="hotkeys-kebab" src="https://github.com/user-attachments/assets/b88d6311-6588-4200-a477-4f6aa3e55b75" />
    </td>
  </tr>
</table>

When there is activity on a call you are in, that call will have a red border for a few seconds so you can easily see which call someone is speaking on. You will not see the border if you are the one speaking.

<p align="center">
 <img width="470" alt="call-feedback" src="https://github.com/user-attachments/assets/469b9bff-61e3-4072-b959-d904dab76f27" />
</p>

### Changing input and output device for your calls

The device you have chosen in your settings will be the device used for all your calls, in the same browser window. If you wish to change what device is used while you are in one or more calls, press the settings icon on the top right of the screen. If you want to have different devices for your calls, you can work around this by having each call in a separate browser window.

<p align="center">
  <img width="1915" alt="user-settings-calls" src="https://github.com/user-attachments/assets/1878a59e-cc20-48f3-a5cd-d35c0c7d227a" />
  </p>
<p align="center">
  <img width="1916" alt="calls-page" src="https://github.com/user-attachments/assets/f8cb19f3-a2a4-4196-9771-52b9a80f5d7c" />
</p>

**Note:** If you are using Safari, you will only be able to change your input device. Your output device will be the same as the system's output device.

### Sharing a line with someone who is not logged into Open Source Cloud

If you want to share a line with someone who is not logged into Eyevinn Open Source Cloud, you can do that from both a call and from the main page.

Pressing the link-button on the main page will show unique URLs to all lines in that production.

**Note:** Each URL can only be used once. If you want to invite multiple people who are not logged in, you’ll need to click on "Copy Link" for each recipient.

<table align="center">
  <tr>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/1fb52f9f-b0cc-402b-9993-9758513862a7" width="800" alt="share-production-links">
    </td>
    <td align="center">
      <img width="471" alt="production-link" src="https://github.com/user-attachments/assets/cb581f73-d76e-4d13-a1da-3f37d6436b5f" />
    </td>
  </tr>
</table>

If you are in a call you can click the 'Share Line' button to generate the unique URL.

<table align="center">
  <tr>
    <td align="center">
      <img width="494" alt="call-sharing" src="https://github.com/user-attachments/assets/ff753beb-f212-4c6b-889b-0977f28939ec" />
    </td>
    <td align="center">
      <img width="471" alt="call-sharing-modal" src="https://github.com/user-attachments/assets/d9b3f7e8-67af-479f-9dc0-5e73a7ae1c2a" />
    </td>
  </tr>
</table>

**Note:** To share a line with someone who is logged in to Open Source Cloud simply copy the URL and send it. You can of course also use the share links as shown above.

### Adding Several Calls

If you wish to join another call, press the ‘Add Call’ button in the top right corner and enter the needed information.

<p align="center">
 <img width="1913" alt="add-call" src="https://github.com/user-attachments/assets/c6270e6f-abbb-446e-80f7-91285f3078e4" />
</p>

You can also mute and unmute yourself on all calls by pressing the ‘Unmute/Mute all’ button in the top right corner.

### Leaving a Call

You can choose to leave one call by pressing the ‘Leave Call’ button or to leave all calls by either pressing the blue back arrow or the Intercom logo in the top left corner of the page.

<p align="center">
  <img width="1901" alt="leave-call" src="https://github.com/user-attachments/assets/ba368843-2003-4e94-9b6a-6135511cfcc7" />
</p>

## Managing Productions

To manage your production, press the ‘Manage’ button to be redirected to the ‘Manage Productions’ page.

<p align="center">
  <img src="https://github.com/user-attachments/assets/991f1a48-1026-4030-ad2f-f17a507c31b9" width="1400" alt="manage-productions">
</p>

On this page, you can add new lines to a production, delete lines from the production, and also delete the production. You can also change the name of a production or a line.

<p align="center">
  <img src="https://github.com/user-attachments/assets/ec786165-0fa8-43db-880f-42946cf8f651" width="900" alt="manage-page">
</p>

**Note:** You are only able to delete a line if there are no participants on that line, and you are only able to delete a production if there are no participants on any of its lines.

<table align="center">
  <tr>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/07acf51c-09be-4d99-8161-44d11e44a21c" height="400" alt="manage-production">
    </td>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/c26d6c5c-3362-44e6-bde7-482b0cecbb06" height="400" alt="delete-production">
    </td>
  </tr>
</table>

When pressing the pen next to the production-name or the line-name, the field becomes editable and when pressing the save-icon the old name is replaced.

<table align="center">
  <tr>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/4eff6055-d61e-4646-af5b-b2a7e6d6a8ac" height="170" alt="manage-production">
    </td>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/da027278-e3f6-4f68-b32f-24a0a42763eb" height=170" alt="edit-name">
    </td>
  </tr>
</table>

## Configurations

Configurations let you save your current set of calls as a named configuration and rejoin all lines with a single click, without having to navigate to each production and line individually.

<p align="center">
  <img width="1908" alt="configuration-listing" src="https://github.com/user-attachments/assets/a54bac2d-30b5-475f-a6d0-945a6dcf1e6f" />
</p>

### Saving/Creating a Configuration

While you are in one or more calls, press the **Save Configuration** button. You will be asked to:

1. Enter a **name** for the configuration
2. Choose a **storage type**:
   - **Public** — stored on the Intercom server and visible to all users on the same instance
   - **Local** — stored in your browser only, private to your device
3. Optionally enter a **Companion address** (`host:port`) — if provided, loading this configuration will automatically attempt to connect to Bitfocus Companion at that address

<p align="center">
  <img width="1907" alt="save-configuration" src="https://github.com/user-attachments/assets/84e73be2-0c57-4881-ade0-f2abd236f664" />
</p>

For any program output (Audio Feed) lines in your current calls, the configuration records your chosen role — listener or audio feed source — so that when you load the configuration later you rejoin in the same role without being prompted again.

From the landing page you can also click on the "Create" button, which will redirect you to a page where you can create new configurations by selecting a set of lines.

<p align="center">
  <img width="697" alt="create-configuration" src="https://github.com/user-attachments/assets/e6fb1f5b-c692-4051-a85c-0a76797b80db" />
</p>

### Using Configurations

On the landing page, a **Configurations** section lists all available configurations (both public ones and your local ones). Each configuration shows its name and how many lines it includes, with badges indicating if it is local-only or has a Companion address saved.

Click **Join** on any configuration to go directly to the calls page and join all saved lines at once. If the configuration has a Companion address, the connection to Companion is attempted automatically.

<p align="center">
  <img width="484" alt="configuration-join" src="https://github.com/user-attachments/assets/59084f0d-0364-4916-a169-23c8e871cb31" />
</p>

### Sharing a Configuration

Click the **Share** button on any configuration to generate a shareable URL. Anyone with the link can load the same configuration — which lines to join and, for program output lines, which role to join as.

> **Note:** The recipient does not need to be logged in to OSC to use a shared configuration URL.

You can also share a current configuration of calls that isn't saved by simply clicking on the **Share** icon on the top left of the calls page.

<p align="center">
  <img width="943" alt="sharing-configuration-from-calls-page" src="https://github.com/user-attachments/assets/e9fd5b7f-385f-4273-8376-04ad634beb94" />
</p>

### Managing Configurations

From the landing page, press **Manage** on the top right to be redirected to the Manage page. Here you can edit your **Saved Configurations**, rename them, edit the Companion address, remove or add lines, or delete them.

<p align="center">
  <img width="475" height="476" alt="configuration-managing" src="https://github.com/user-attachments/assets/bbbc0c6f-e0ff-477f-8690-f814fc9c1908" />
</p>

> **Note:** Deleting a local configuration removes it only from your browser. Deleting a public configuration removes it for all users on the instance.

### IFB Functionality

If you have joined several calls and at least one of them is a line with an audio feed that you have joined as a listener, you will experience an IFB functionality. If you, or someone else, on another line is speaking, the volume will decrease on the line with the audio feed.

**Note:** The IFB functionality is not available on iOS devices (iPhones and iPads) due to constraints on those devices.

## Controlling your calls with an Elgato Stream Deck using Companion

It is possible to control your calls using an Elgato Stream Deck, alongside Bitfocus Companion. When you have the connection set up, you can handle mute of input/output, push to talk, and volume from your Stream Deck for your calls without having the browser with Intercom running focused.

You will then need to download the Bitfocus Companion GUI, and launch it.
Under the 'Connections' tab, you have the option to add connections. Search for Eyevinn Intercom, and it should show in the list of possible modules to connect. Then press the 'Add' button.

<p align="center">
  <img src="https://github.com/user-attachments/assets/c7f92720-ca1f-41d4-8b25-89df69f99e45" width="700">
</p>

The Eyevinn Intercom Companion module hosts a WebSocket server through which all communication with the Intercom web app happens. When starting the module you may specify the network interface and port the WebSocket server is hosted on.

<p align="center">
  <img src="https://github.com/user-attachments/assets/4e75faf2-66d4-4c4e-b325-238a3f3fb384" width="700">
</p>

Once you have added the Eyevinn Intercom module to your Companion GUI, go to the 'Surfaces' tab and make sure you can see your Stream Deck device in the list.

<p align="center">
  <img src="https://github.com/user-attachments/assets/7ca40d88-1943-445f-96e4-d822cf20afa2" width="700">
</p>

Thereafter, go to the 'Buttons' tab. From here you have two options.

### Option 1. Use buttons directly from the module's presets

1. Go to the tab 'Presets' and select eyevinn-intercom.
2. Select what buttons you want to use in your stream deck. The buttons inside e.g. folder 'Call 1 buttons' will include ready-made buttons for your call with index 1, etc.
   If you want to achieve the functionality where you can press and then hold 'Channel X' and then perform any actions on that call, select the 'Channel X Buttons' folder.
3. When you have found the buttons you want, you can drag-and-drop them to the place you want on your stream deck device.

<p align="center">
   <img src="https://github.com/user-attachments/assets/7c7fb811-4243-44fe-9a77-7b80f1764d53" width="700">
</p>

<table align="center">
  <tr>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/3a9bb229-2f57-451e-89e8-7be9fab38737" width="400">
    </td>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/397bd3a6-447f-4ea5-8c88-f56d87ddbe4f" width="400">
    </td>
  </tr>
</table>

### Option 2. Create custom buttons using the module's actions

1. Click on a button on the Stream Deck representation. Then press 'Create button'.
2. Enter the text or image you want to use on your button.
3. Under 'Press actions' press the folder icon, and select 'eyevinn-intercom'. You will then see a list of all available actions in the module. Click on the action you wish to use on this button.

<p align="center">
  <img src="https://github.com/user-attachments/assets/f01fc30d-1963-4d31-96b7-7b215b0f6430" width="700">
</p>

<table align="center">
 <tr>
  <td align="center">
   <img src="https://github.com/user-attachments/assets/e1d3824e-bafb-4b99-a875-cb6e8fe203d5" width="400">
  </td>
  <td align="center">
   <img src="https://github.com/user-attachments/assets/83987644-faba-42d4-b06e-6b41eb62d74b" width="400">
  </td>
 </tr>
</table>

Once you have created buttons in the Companion GUI you should see them immediately on your physical Stream Deck device if it's plugged into your computer running Companion.

<p align="center">
 <img src="https://github.com/user-attachments/assets/c2757594-db8f-471a-8b2d-ccd9e45f91b6" width="500">
</p>

### Connect to Companion in the Open Intercom UI

In the Open Intercom UI, join one or more calls. On the page with your calls, press the button 'Connect to Companion'. Enter the address of your WebSocket. The format of the WebSocket address should be `ws://{host}:{port}`. In the Companion GUI you have been able to select your **WebSocket Bind Interface** and **WebSocket Port**, as per the instructions in the [previous section](https://github.com/EyevinnOSC/community/wiki/User-Guide%3A-Cloud-Intercom/_edit#controlling-your-calls-with-an-elgato-stream-deck-using-companion). The **WebSocket Bind Interface** value, is the host in your WebSocket address, and the **WebSocket Port** should be entered as the port in the address. In the image below, the WebSocket has been set up to run locally at Bind Interface `127.0.0.1`, and `12345` has been selected as its port. Therefore, the WebSocket address that should be entered in the Open Intercom UI is `ws://127.0.0.1:12345`.

<table align="center">
 <tr>
  <td align="center">
   <img src="https://github.com/user-attachments/assets/9294d657-134c-404e-bd40-78183bf43924" width="400">
  </td>
  <td align="center">
   <img src="https://github.com/user-attachments/assets/4525fd3e-e16c-401c-904c-b7985038152f" width="400">
  </td>
 </tr>
</table>

When you are connected, the button that previously said 'Connect to Companion' will instead say 'Connected' and be green. You should then be able to control your Eyevinn Open Intercom calls from your Stream Deck. If you wish to disconnect to Companion, press the same button again.

<p align="center">
  <img width="965" alt="companion-connected" src="https://github.com/user-attachments/assets/76ade49c-d155-436d-8945-af450cd26193" />
</p>

## Send a WHIP stream to your Intercom calls

It is possible to stream from a WHIP (WebRTC HTTP Ingest Protocol) client to calls in Open Intercom. The following section will guide you through how to do so using OBS, Eyevinn's web WHIP client, and Eyevinn whip-mpegts client.

Join a call in the Intercom UI as per previous instructions. Press the 'WebRTC' option in the kebab menu located at the bottom top on each call.

<p align="center">
  <img width="506" alt="webrtc-kebab" src="https://github.com/user-attachments/assets/61768213-d93b-4bad-abc8-c926a77dc889" />
</p>

Then, enter a descriptive username for the WHIP session. The username will be shown in the participant list of the call. Then, copy the generated URL.

<p align="center">
  <img width="1903" alt="whip-url" src="https://github.com/user-attachments/assets/95887789-fbb6-4327-9fa7-d050f4bb2366" />
</p>

Now, navigate to your WHIP client of choice. For this guide, we will cover three WHIP clients - OBS, [Eyevinn Web WHIP Client](https://web.whip.eyevinn.technology/), and the [Eyevinn WHIP-MPEGTS Client](https://github.com/Eyevinn/whip-mpegts).

### OBS

Set up your audio input capture in OBS as desired and when ready, navigate to 'Settings'.

<p align="center">
<img width="1000" height="280" alt="image" src="https://github.com/user-attachments/assets/a2acac33-b14e-448b-a3c4-d5eada730cf6" />
</p>

From there, select 'Stream' in the navigation menu on the left side. Then, in the dropdown labelled 'Service', select WHIP.
In the 'Server' input field, paste the WHIP URL you copied in the Open Intercom UI. Press 'Apply' followed by 'OK' to apply your settings.

<p align="center">
  <img width="1000" height="750" alt="image" src="https://github.com/user-attachments/assets/a4b5a0f0-11db-4fd7-abf9-2b36266f5942" />
</p>

When ready, press 'Start Streaming'.

<p align="center">
  <img width="700" height="300" alt="image" src="https://github.com/user-attachments/assets/8a2c3979-176c-4f8b-8729-f7ca92577108" />
</p>

You should see the WHIP session show in the participant list of the call you are in shortly. It will show up with the name you previously entered in the 'username' field when generating the WHIP URL. If you press 'Stop Streaming' in the OBS UI, the WHIP session will disappear from the call's participant list.

### Eyevinn Web WHIP Client

Navigate to Eyevinn's Web WHIP Client available [here](https://web.whip.eyevinn.technology/), or set up and run the [project available on GitHub](https://github.com/Eyevinn/whip) yourself.

In the input field labelled 'WHIP Endpoint', paste the URL you have generated in the Open Intercom UI.

Then press the 'Camera'-button to start streaming.

<p align="center">
  <img width="800" height="590" alt="image" src="https://github.com/user-attachments/assets/692c6777-ddc6-4469-bd09-770ab10d20b7" />
</p>

You should then be able to see the WHIP session in the call's participant list.
To stop streaming from the client, you can press 'Delete' under Resources.

<p align="center">
<img width="750" height="250" alt="image" src="https://github.com/user-attachments/assets/9da0e07b-7248-4547-9df5-36eb4d520cc5" />
</p>

### WHIP-MPEGTS

The whip-mpegts client ingests an mpeg-ts unicast, multicast or SRT stream and sends it to the WHIP endpoint. This tutorial will go through the steps needed to run the whip-mpegts 'Quick Start' tutorial on MacOS with Z shell.

**Prerequisites**

1. Make sure to have homebrew installed
2. Download GStreamer installers from their (both runtime and development) [website](https://gstreamer.freedesktop.org/download/#macos). Once downloaded, install them.
3. Add the following environment variables to your `~/.zshrc` file and add the following environment variables.
<pre>

# Gstreamer-related environmental variables to be added.

# Tell pkg-config where to find the .pc files

export PKG_CONFIG_PATH=/Library/Frameworks/GStreamer.framework/Versions/Current/lib/pkgconfig

# We will use the pkg-config provided by the GStreamer.framework

export PATH=/Library/Frameworks/GStreamer.framework/Versions/Current/bin:$PATH                                                              
export GST_PLUGIN_PATH=/Library/Frameworks/GStreamer.framework/Versions/Current/lib:$GST_PLUGIN_PATH  
export DYLD_LIBRARY_PATH=$DYLD_LIBRARY_PATH:$GST_PLUGIN_PATH

</pre>

4. Run `source ~/.zshrc` to apply the changes.

5. Run `gst-launch-1.0 --version` to see if GStreamer is installed and running

6. Download other dependencies: `brew install libsoup@2 sqlite3`

7. Clone the [Eyevinn whip-mpegts repository](https://github.com/Eyevinn/whip-mpegts). Navigate to the file CMakeLists.txt and find this line:
   `set(ENV{PKG_CONFIG_PATH} "/opt/homebrew/opt/libsoup@2/lib/pkgconfig:/opt/homebrew/opt/icu4c/lib/pkgconfig/"`

and add `:/usr/local/opt/sqlite/bin` to the path, so that the full, new path would be:
`"/opt/homebrew/opt/libsoup@2/lib/pkgconfig:/opt/homebrew/opt/icu4c/lib/pkgconfig/:/usr/local/opt/sqlite/bin"`

8. Run `cmake -DCMAKE_BUILD_TYPE=Release -G "Unix Makefiles" .` and see if it builds.

9. Run `make` and see if the executable `whip-mpegts` is available.

For this tutorial, we will set up a test stream and stream to our Open Intercom call using the 'Quick Start' instructions as described in the project's README.md file.

To create a test stream on port 9998, run:

<pre>
gst-launch-1.0 -v \
    videotestsrc ! clockoverlay ! video/x-raw, height=360, width=640 ! videoconvert ! x264enc tune=zerolatency ! video/x-h264, profile=constrained-baseline ! mux. \
    audiotestsrc ! audio/x-raw, format=S16LE, channels=2, rate=44100 ! audioconvert ! voaacenc ! aacparse ! mux. \
    mpegtsmux name=mux ! queue ! srtsink uri="srt://127.0.0.1:9998?mode=caller" wait-for-connection=false
</pre>

Finally, to send the stream to your Open Intercom call, run this command but replace <YOUR_WHIP_URL> with the WHIP URL you copied from the Open Intercom UI:
`./whip-mpegts -a "127.0.0.1" -p 9998 -u "<YOUR_WHIP_URL>" -s`

For example, the command for the WHIP URL in this tutorial would be:
`./whip-mpegts -a "127.0.0.1" -p 9998 -u "https://eyevinnlab-beta.eyevinn-intercom-manager.auto.prod-se.osaas.io/api/v1/whip/16/1/pgm" -s`

The WHIP Session should now show up on the call's participant list.
