Generally, invidtui will work out-of-the-box, with no configuration required.

In case you need to specify settings without using command-line options, a config file can be used.

Typing `invidtui --help` will show you the location of the config file.<br />
Config file definitions are in the form of a simple `name=value` or `name value` pair.<br /><br />
For example:
```
video-res=720p
mpv-path=/home/user/mycustompath/mpv
ytdl-path=/home/user/mycustompath/ytdl
num-retries=10
use-current-instance
force-instance=invidious.snopyta.org
```
