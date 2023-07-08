The general usage syntax is:
`invidtui [<flags>] [<parameters>]`

The supported command-line options are listed below. Click on each option to see detailed information about its usage.
- [--close-instances](#close-instances): Force closes all currently running instances.
- [--download-dir](#download-dir): Specify directory to download media into.
- [--force-instance](#force-instance): Force load media from a specified invidious instance.
- [--mpv-path](#mpv-path):  Specify path to the mpv executable. (default "mpv")
- [--num-retries](#num-retries):  Set the number of retries for connecting to the socket. (default 100)
- [--play-audio](#play): Specify video/playlist URL or ID to play audio from.
- [--play-video](#play): Specify video/playlist URL or ID to play video from.
- [--search-channel](#search):  Search for a channel.
- [--search-playlist](#search):  Search for a playlist.
- [--show-instances](#show-instances): Show a list of available instances.
- [--search-video](#search):  Search for a video.
- [--token](#token):  Specify an authorization token.
- [--token-link](#token):  Display a link to the token generation page.
- [--use-current-instance](#use-current-instance):  Use the current invidious instance to retrieve media.
- [--video-res](#video-res):  Set the default video resolution. (default "720p")
- [--ytdl-path](#ytdl-path):  Specify path to youtube-dl executable.
- [--generate](#generate): Generate configuration.
- [--version](#version): Print version information.

#### close-instances
This option should mainly be used if another invidtui instance may be using the socket, if there was an application crash, or if an error pops up like this: `Error: Socket exists at /home/test/.config/invidtui/socket, is another instance running?`.

#### download-dir
This option must be specified to enable media download. It currently only accepts absolute paths (`/home/test/Downloads`), and not relative paths (`~/Downloads`).

For example: `invidtui --download-dir /home/test/Downloads`

#### force-instance
While using this option, it is recommended to input just the instance name, remove the "https://" prefix if present. If the instance URL is not valid, invidtui will automatically choose another valid instance.

For example: `invidtui --force-instance "y.com.sb"`

#### play
Only either of the **play-audio** and **play-video** options should be applied. The parameter for these options can be a video/playlist:

- __URL:__
`invidtui --play-audio "https://yewtu.be/watch?v=z1MmPk1pdLY"`
`invidtui --play-video "https://yewtu.be/playlist?list=PLnikWbtnBaM48OF_QWZqbjtvRvbnVpCaP"`

- __ID:__
`invidtui --play-audio "z1MmPk1pdLY"`
`invidtui --play-video "PLnikWbtnBaM48OF_QWZqbjtvRvbnVpCaP"`

To load URLs/IDs from within invidtui, go [here](https://github.com/darkhz/invidtui/wiki/Features-And-Keybindings#load-videoplaylist-from-url-or-id).

#### search
The **search-channel**, **search-playlist** and **search-video** options are meant to be used individually. Make sure the search queries are properly quoted.

For example: `invidtui --search-video "linux"`

#### show-instances
This option can be used to list active Invidious instances.

#### use-current-instance
This option can be used in cases where a playlist file has to be loaded, but the URLs in the playlist point to a slow invidious instance. The playlist media can instead be retrieved from a fast instance (automatically selected by invidtui).

#### token
The **token** and **token-link** options have to be used along with the **force-instance** option.

For example:

- __To generate a token link:__
`invidtui --force-instance "y.com.sb" --token-link`

- __To use the generated token:__
`invidtui --force-instance "y.com.sb" --token <generated-token>`

See [Authentication](https://github.com/darkhz/invidtui/wiki/Authentication) for more details.

#### ytdl-path
This option can be used to specify paths to youtube-dl forks that are supported by MPV as well (yt-dlp or yt-dtlp_x86).

#### generate
This option can be used to generate the configuration.

#### version
This option can be used to print the version information.
