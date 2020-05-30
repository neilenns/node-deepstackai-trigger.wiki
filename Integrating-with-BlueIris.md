[BlueIris](https://blueirissoftware.com/) security camera software and this project are an ideal match. Instead of cameras triggering alerts because spider webs floated in front of your cameras you can integrate BlueIris with this project and get local, reliable, AI motion detection for your security system.

To get a video overview of the general approach watch [Build The BEST Security Camera NVR: Free Locally Processed AI Computer Vision with Blue Iris](https://www.youtube.com/watch?v=fwoonl5JKgo&t) by The Hook Up. It inspired this project and these instructions borrow heavily from the configuration options shown in the video. Timestamped links to the relevant portion of the video are included at each applicable step in this guide.

These instructions are will walk you step by step through setting up a single camera so it can
be triggered to record with a [webRequest handler](https://github.com/danecreekphotography/node-deepstackai-trigger/wiki/Defining-triggers#defining-webrequest-handlers).
Once you've set it up once you'll be happy you did it!

Note that these steps assume you already have your web cameras configured to provide an RTSP HD main stream and SD substream. Explaining how to do that for every camera on the market is beyond the scope of this guide, however you can see the steps for doing it on a common IP camera interface in [The Hook Up's Video](https://youtu.be/fwoonl5JKgo?t=327)

## The overall process

1. [Create a folder to store recorded footage from the security cameras](https://github.com/danecreekphotography/node-deepstackai-trigger/wiki/Integrating-with-BlueIris#creating-a-footage-folder-in-blueiris)
2. [Create a folder to store snapshots from the SD security cameras for AI analysis](https://github.com/danecreekphotography/node-deepstackai-trigger/wiki/Integrating-with-BlueIris#create-a-folder-to-store-low-resolution-sd-snapshots)
3. [Configure the BlueIris webserver to accept local incoming requests from the AI system to trigger HD camera recording](https://github.com/danecreekphotography/node-deepstackai-trigger/wiki/Integrating-with-BlueIris#configure-the-blueiris-web-server)
4. [Configure SD cameras to record 24x7 and output probable motion snapshots when basic motion is detected](https://github.com/danecreekphotography/node-deepstackai-trigger/wiki/Integrating-with-BlueIris#configure-sd-cameras-to-record-24x7-and-produce-probable-motion-snapshots)
5. [Configure HD cameras to record when motion is detected by the AI system](https://github.com/danecreekphotography/node-deepstackai-trigger/wiki/Integrating-with-BlueIris#configure-hd-cameras-to-record-high-resolution-footage-on-ai-motion-detection)

The guide walks through these steps for configuring a single camera. Once you have a single camera working you'll
repeat steps 4 and 5 for each additional camera you have in your system.

## Creating a footage folder in BlueIris

These steps come directly from [The Hook Up's video](https://youtu.be/fwoonl5JKgo?t=392).

1. Open the BlueIris _General Settings_ \> _Clips and archiving_ tab.
2. Create a new folder called _surveillance_. Limit the size to an amount and clip age that works for your hard drive setup and decide whether you want to delete or archive clips

Sample configuration that allocates 3000GB for storage, retains videos for up to one week, and deletes videos when required:

![BlueIris surveillance footage folder configuration](./images/surveillance_folder_configuration.jpg)

## Create a folder to store low-resolution (SD) snapshots

These steps come directly from [The Hook Up's video](https://youtu.be/fwoonl5JKgo?t=418). The low-resolution snapshots are used by the AI vision system to detect objects.

1. Open the BlueIris _General Settings_ \> _Clips and archiving_ tab.
2. Click on the _Aux 7_ folder.
3. Change the _Folder_ to _aiinput_ on one of your computer's drives.
4. Limit the size to _1 GB_ and the retention time to _1 hour_.
5. Tap and hold on the _Aux 7_ name in the folder list and rename it to _AiInput_.

![BlueIris snapshot folder configuration](./images/aiinput_folder_configuration.jpg)

## Configure the BlueIris web server

These steps are based on [The Hook Up's video](https://youtu.be/fwoonl5JKgo?t=433) with minor modifications.

1. Open the BlueIris _General Settings_ \> _Web server_ tab.
2. Configure the _port_ as you prefer. This guide assumes BlueIris is running on port _81_.
3. Check the _Use UI3 for non-IE browsers_. Don't worry, it works fine with Microsoft Edge :)
4. Confirm the correct local IP address is shown in the _Local, internal (LAN) access_ setting.
5. Optionally configure external access (outside the scope of this guide).
6. Click the _Advanced..._ button
7. Change the _Require from:_ dropdown to _Non-LAN only_.
8. Uncheck _Use secure session keys and login page_.
9. Add your local IP address range to the _Limit IP addresses:_ field, for example _^192.168.1.\*_. Note the caret at the front of the IP address, which is required.

![Web server configuration](./images/web_server_configuration.jpg)

![Web server advanced configuration](./images/web_server_advanced_configuration.jpg)

The above configuration will allow the AI trigger system to call BlueIris to initiate recording without requiring a username or password. Since the password-free access is limited to only internal IP addresses it is reasonable to leave it in this configuration long-term.

If you prefer it is possible to require a username and password via the URL used to trigger recording, however it is more complicated to configure and hard to troubleshoot. Get the system working with the above setup first to ensure everything works end-to-end then decide if it's worth adjusting the configuration to require a plain-text username and password in the URL.

## Configure SD cameras to record 24x7 and produce probable motion snapshots

These steps assume you are using a network IP camera such as those from Hikvision, although they will work with any camera that's capable of integrating with BlueIris. There are a lot of steps but don't worry. They're all straightforward and once you've set up one SD camera you can use the _copy settings_ feature in BlueIris to duplicate the configuration for your remaining cameras.

### Part 1: Create the camera with initial settings

These steps are based on [The Hook Up's video](https://youtu.be/fwoonl5JKgo?t=496)

1. Go to _Add new camera_.
2. Provide a descriptive name, e.g. _Front Door SD_.
3. Provide a short name, e.g. _FrontDoorSD_. The short name will be used to identify the camera's snapshot images in the AI system configuration so make it identifiable and easy to remember for use later.
4. Select _Network IP_ as the type.
5. Check _Enable motion detector_. This motion detection is used to create snapshot images of suspected motion. The AI system will analyze images captured by this to determine if meaningful objects actually caused the motion detection.
6. Check _Direct to disk recording (no re-encoding)_.

![SD camera initial settings](./images/frontdoorsd_new_camera.jpg)

### Part 2: Set the network IP camera configuration options

These steps are based on [The Hook Up's video](https://youtu.be/fwoonl5JKgo?t=520).

1. Enter the IP address for camera in the _Address_ box.
2. Enter the _User_ and _Password_ for the camera if required.
3. Enter the path to the **substream** for the camera into _Main stream_ field. It may seem backwards but this must be the **low resolution substream** for the camera and it must go into the **Main stream** field. The intention is to configure a permanent low-resolution stream that can record 24x7 and produce candidate images for the AI system.

The _Find/inspect..._ button is useful during this part of the setup to test connectivity to the camera. If you paste the entire URL to the camera feed into the box in step 1 and then click _Find/inspect..._ after step 2 BlueIris will attempt to connect to the camera and will auto-populate the _Make_, _Model_, and _Main stream_ fields for you.

![SD camera IP network settings](./images/ip_network_camera_configuration.jpg)

### Part 3: Configure basic motion detection to trigger candidate image generation

These steps are based on [The Hook Up's video](https://youtu.be/fwoonl5JKgo?t=550). The motion detected by these settings will not directly trigger HD stream recording: it only provides the candidate image for the AI system to detect objects that should actually trigger HD recording.

1. Open the _Trigger_ tab for the camera.
2. Click the _Configure..._ button for _Motion sensor_.
3. Set _Min. duration_ to _0.5_.
4. Optionally adjust the _Min. object size_ and _Min. contrast_ sliders to be more sensitive.
5. Disable _Advanced object detection_. This will get done in the AI system instead.
6. Click _Ok_ to return to the _Trigger_ tab.
7. Uncheck _Capture an alert list image_.
8. Set the _Break time_ to _4_ seconds.

![SD camera trigger motion settings](./images/camera_trigger_motion_configuration.jpg)

![SD camera trigger settings](./images/camera_trigger_configuration.png)

## Part 4: Configure the camera to record 24x7 and output candidate images

These steps are based on [The Hook Up's video](https://youtu.be/fwoonl5JKgo?t=572).

1. Open the _Record_ tab for the camera.
2. Change the Video dropdown to _Continuous_.
3. Check the _JPEG snapshot each (mm:ss)_ option.
4. Change the time period to _5_ seconds.
5. Change the JPEG snapshot folder to _aiinput_.
6. Check the _Only when triggered_ option.
7. Uncheck the _Include JPEGs on All Clips & timeline_ option.

![SD camera record settings](./images/camera_record_configuration.png)

## Part 5: Disable alerts on the camera

These steps are based on [The Hook Up's video](https://youtu.be/fwoonl5JKgo?t=606).

1. Open the _Alerts_ tab for the camera.
2. Change the _Fire when_ dropdown to _Never_.

![SD camera alerts settings](./images/camera_alerts_configuration.png)

## Part 6: Verify recording, image generation, and then take a break!

At this point your first SD camera should be configured correctly. Verify that:

1. BlueIris shows the live video feed
2. Images are output to the _aiinput_ folder if you walk in front of the camera

If it works congratulations! Take a break before proceeding to set up the HD feed. If it didn't work go back and double-check all the settings, paying close attention
to the URL entered for the camera feed.

## Configure HD cameras to record high resolution footage on AI motion detection

These steps assume you are using a network IP camera such as those from Hikvision, although they will work with any camera that's capable of integrating with BlueIris.

### Part 1: Create the HD camera with initial settings

These steps are based on [The Hook Up's video](https://youtu.be/fwoonl5JKgo?t=630)

1. Go to _Add new camera_.
2. Provide a descriptive name, e.g. _Front Door HD_.
3. Provide a short name, e.g. _FrontDoorHD_.
4. Select _Network IP_ as the type.
5. Do **not** check _Enable motion detector_. It should stay off as the AI system will handle detecting and triggering motion for the HD camera.
6. Check _Direct to disk recording (no re-encoding)_.

![HD camera initial settings](./images/frontdoorhd_new_camera.png)

### Part 2: Set the HD network IP camera configuration options

These steps are based on [The Hook Up's video](https://youtu.be/fwoonl5JKgo?t=645) with an important additions to improve CPU usage.

1. Enter the IP address for the camera in the _Address_ box.
2. Enter the _User_ and _Password_ for the camera if required.
3. Enter the path to the **main** for the camera into _Main stream_ field.
4. Enter the path to the **substream** for the camera into the _Sub stream_ field. If your version of BlueIris doesn't have this field then upgrade to a newer version. It's well worth it for the CPU usage improvements!

The _Find/inspect..._ button is useful during this part of the setup to test connectivity to the camera. If you paste the entire URL to the camera feed into the box in step 1 and then click _Find/inspect..._ after step 2 BlueIris will attempt to connect to the camera and will auto-populate the _Make_, _Model_, and _Main stream_ fields for you.

![HD camera IP network settings](./images/hd_ip_network_camera_configuration.png)

## Part 3:Set up the HD camera trigger options

These steps are based on [The Hook Up's video](https://youtu.be/fwoonl5JKgo?t=653).

1. Check the _Capture an alert list image_ box.

Easy!

![HD camera trigger settings](./images/hd_camera_trigger_configuration.png)

## Part 4: Set up the HD camera recording options

These steps are based on [The Hook Up's video](https://youtu.be/fwoonl5JKgo?t=660).

1. Select _When triggered_ in the _Video_ dropdown. The trigger will come from the AI system.
2. Check the _Pre-trigger video buffer_ and set the duration to at least _5_ seconds.

![HD camera record settings](./images/hd_camera_record_configuration.png)

## Part 5: Verify the HD camera works

At this point the HD camera should be set up correctly. Verify you see a low-resolution
feed when the camera is in the grid view of BlueIris but that it switches to the
high-resolution feed when you open the camera's feed full-screen.

If it didn't work go back and double-check all the settings, paying close attention
to the URL entered for the camera feed.

Then verify you can trigger the camera via a web request. Open a web browser and
navigate to the camera's trigger URL, which looks like
`http://192.168.1.170:81/admin?trigger&camera=FrontDoorHD`. Replace the _ip address_, _port_, and
_HD camera name_ with your configuration's values. If the configuration is correct
you will receive a response similar to this:

```text
signal=green
profile=1
lock=0
camera=Front Door - HD
```

If you get authorization errors verify everything from [configure the BlueIris web server](https://github.com/danecreekphotography/node-deepstackai-trigger/wiki/Integrating-with-BlueIris#configure-the-blueiris-web-server)
was done correctly.

Remember the trigger URL: it's the value you need for the `uri` property when configuring the AI system's
[webRequest handler](https://github.com/danecreekphotography/node-deepstackai-trigger/wiki/Defining-triggers#defining-webrequest-handlers).
