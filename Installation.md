## Requirements
Before installation, ensure that the required dependencies are installed:
* **MPV**
* **youtube-dl** or **yt-dlp**
* **ffmpeg**

Optionally, **mpv-mpris** can be installed for MPRIS playback control.

## Installation
After installing the dependencies, you can install invidtui using any one method listed below.

- Downloading a package for your architecture from the **Releases** page.

- Installing it via your package manager. The following distributions are currently supported:
	- **Arch Linux**: The package invidtui-bin is in the AUR. Install it using an AUR helper of your choice like so: `<aur-helper> -S invidtui-bin`.<br />

- If the **go** compiler is present in your system, you can install it with the following command: `go install github.com/darkhz/invidtui@latest`.<br /> Note that the installed binary may be present in ~/go/bin, so ensure that your $PATH points to that directory as well.
