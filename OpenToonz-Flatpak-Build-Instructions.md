# Cloning and Building the OpenToonz Flatpak Locally on Ubuntu 24.04

We can clone the _flathub/io.github.OpenToonz_ repository and build it locally on Ubuntu 24.04, but we’ll need the Flatpak build tools and some extra dependencies.

## Why do we want to do this?

_OpenToonz_ does not officially support a Linux distribution. There are other AppImage and Snap distributions (community supported), but they are not kept current. WizzerWorks intends to provide a Magic Lantern Workbench configuration that bundles _OpenToonz_ with _Keycloak_ and _mlw-storage_. This bundle will synchronize with the _OpenToonz_ releases but also provide login support for user and role management. Plans are also in place to provide per-user access to remote storage and removable media configurations (mlw-storage). These features will require modifications to the _OpenToonz_ software stack. There is no guarantee that this work will be accepted as part of the official OpenToonz distribution; so, for now, we can build a Flatpak for Linux.

>[!Note]
> This is not a cross-platform solution for Windows or MacOS. A similar strategy may need to be created for those target distributions.
> Stay tooned.

# Clone the repository

On your Ubuntu terminal, navigate to a working directory and run:

`````
git clone https://github.com/flathub/io.github.OpenToonz.git
cd io.github.OpenToonz
`````

This downloads the Flatpak manifest and related files 

# Install prerequisites

You’ll need:

`````
sudo apt update && sudo apt install -y \
  flatpak \
  flatpak-builder \
  git \
  build-essential \
  libgl1-mesa-dev \
  libx11-dev \
  libxrender-dev \
  libxi-dev \
  libasound2-dev \
  libpulse-dev \
  libudev-dev
`````

Flatpak and flatpak-builder are packaged on Ubuntu and are required to build the Flatpak.

# Build the Flatpak

The manifest is in io.github.OpenToonz.yaml. To build and install locally:

`````
flatpak-builder --install build-dir io.github.OpenToonz.yaml
`````

This creates a .flatpak bundle and installs it in your local Flatpak user repository .

If you want to export it to a repository instead of installing immediately, use:

`````
flatpak-builder --repo=/path/to/repo build-dir io.github.OpenToonz.yaml
`````

# Run the built app

Once built, you can run it with:

`````
flatpak run io.github.OpenToonz
`````

or by installing it into your Flatpak user repo and launching it from there.

# Notes and caveats

* Community build: The Flathub package is community‑maintained, not officially verified by Dwango.
* Architecture: The manifest currently supports x86_64 only 
* Dependencies: The build may require additional libraries; check the manifest for shared-modules or other dependencies 
* GPG signing: For official repo updates, you’d need a GPG key; for local builds, you can skip this with _--no-gpg-verify_ 
