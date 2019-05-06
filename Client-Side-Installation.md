Under your `~/.wakatime.cfg`, add a line indicating where your `api_url` is pointing to. For example,

    api_url=https://wat.mzhang.me/api/v1/heartbeats.bulk

Since most WakaTime editor plugins respect this configuration file, they should be pointed at the correct place as long as you set this value.

**NOTE:** If you're using Sublime Text, and you've entered your API key already, you're going to want to update your API key through the Sublime Text plugin's settings. The way it works, the plugin will only fall back to `~/.wakatime.cfg` if the `api_key` field is missing, and if it is missing, it will prompt you every time Sublime Text starts to enter your API key.

There might be more quirks for other editors, please let me know and I'll add them here!