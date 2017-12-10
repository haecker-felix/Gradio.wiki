# Build Instructions

**Note:** If you want to try the latest features, you can use the nightly flatpak repo. [More information](https://github.com/haecker-felix/gradio/wiki/Install-Gradio#nightly-repository-flatpak)

### Make sure you have all dependencies installed:
- glib
- gtk3 3.22.6 or newer 
- libsoup 
- json_glib 
- gstreamer 
- gstreamer-pbutils 
- sqlite3

### Get the latest source code:
- `git clone https://github.com/haecker-felix/gradio.git`
- `cd gradior`

### Build and install:
- `meson build .`
- `cd build`
- `ninja`
- `sudo ninja install`

### Run it with:
- `gradio`