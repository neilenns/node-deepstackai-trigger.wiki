This system uses Docker containers to run [DeepStack AI](https://deepstack.cc/) and process images
from a watch folder, then fires a set of registered triggers to make web request calls, send MQTT
events, and send Telegram messages when specified objects are detected in the images.

This project was heavily inspired by GentlePumpkin's post on [ipcamtalk.com](https://ipcamtalk.com/threads/tool-tutorial-free-ai-person-detection-for-blue-iris.37330/)
that triggers BlueIris video survelliance using DeepStack as the motion sensing system.

## Quick start

The following five steps are all that's required to start using AI to analyze images and
then call a web URL, such as one that triggers a [BlueIris camera](Integrating-with-BlueIris.md) to record.

1. Install [Docker](http://www.docker.com/)
2. Copy the `docker-compose.yml` and `triggers.json` files from the `[sampleConfiguration](https://github.com/danecreekphotography/node-deepstackai-trigger/tree/master/sampleConfiguration)` directory locally.
3. Edit the `docker-compose.yml` file to modify the mount point for source images and set the timezone
4. Edit `triggers.json` to [define the triggers](Defining-triggers.md) you want to use.
5. Run `docker-compose up` to start the system running

Setting the timezone via the `TZ` environment variable in `docker-compose.yml` is important for
every thing to work smoothly. By default Docker containers are in UTC and that messes up
logic to skip existing images on restart. A list of valid timezones is available on
[Wikipedia](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones). Use any value
from the `TZ database name` column.

Editing the .json files in [Visual Studio Code](https://code.visualstudio.com/) or some other editor
that understands JSON Schemas is recommended: you'll get full auto-complete and documentation as
you type.

To enable [MQTT](#configuring-mqtt) and [telegram](#configuring-telegram):

1. Copy `mqtt.json` and `telegram.json` from the `[sampleConfiguration](https://github.com/danecreekphotography/node-deepstackai-trigger/tree/master/sampleConfiguration)` directory locally.
2. Edit `mqtt.json` to [specify the connection information](https://github.com/danecreekphotography/node-deepstackai-trigger/wiki/Configuration#enabling--configuring-mqtt) for your MQTT server (if using MQTT).
3. Edit `telegram.json` to [specify the connection information](https://github.com/danecreekphotography/node-deepstackai-trigger/wiki/Configuration#enabling--configuring-telegram) for your Telegram bot
   server (if using Telegram).
4. Edit `triggers.json` to add [mqtt](https://github.com/danecreekphotography/node-deepstackai-trigger/wiki/Defining-triggers#defining-mqtt-handlers) and [Telegram](https://github.com/danecreekphotography/node-deepstackai-trigger/wiki/Defining-triggers#defining-telegram-handlers) handlers.
5. Stop the existing running containers
6. Run `docker-compse up` to start the system with the new configuration

Having trouble? Check the logs output from Docker for any errors the system may throw.
The [troubleshooting](Troubleshooting.md) page has tips for resolving common deployment
problems.

## Building this yourself

Interested in building this locally? Check out the [contributing guide](https://github.com/danecreekphotography/node-deepstackai-trigger/blob/master/CONTRIBUTING.md) for quick steps on how to clone and run in under five minutes.
