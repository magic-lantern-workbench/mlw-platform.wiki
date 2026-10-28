# Cloning and Building the OpenToonz Flatpak Locally on Ubuntu 24.04

We can clone the _flathub/io.github.OpenToonz_ repository and build it locally on Ubuntu 24.04, but we’ll need the Flatpak build tools and some extra dependencies.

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
