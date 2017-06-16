# Install Gradio

## Version overview
* Stable version: 5.0
* Development version: 5.9
* Next stable version: 6.0

## Install the stable version of Gradio
### Ubuntu (16.04+)
There is a PPA available. This is the stable PPA, please ignore the "daily".
* ``sudo add-apt-repository ppa:haecker-felix/gradio-daily``
* ``sudo apt update``
* ``sudo apt install gradio``
### Fedora (24+)
There is a copr available for Fedora.
* ``sudo dnf copr enable heikoada/gradio``
* ``sudo dnf install gradio``
### openSuse
Gradio is available in the official repository.
* ``sudo zypper in gradio``
### Arch Linux
Gradio is available in the AUR.
* ``sudo yaourt install gradio``
### Solus
Gradio is available in the official solus repository.
* ``sudo eopkg install gradio``

## Install the latest development version of Gradio
* ``git clone https://github.com/haecker-felix/gradio.git``
* ``cd gradio``
* ``meson build .``
* ``cd build``
* ``ninja``
* ``sudo ninja install``