This repository hosts the unofficial snap for `dnsperf`.

## Installation

    sudo snap install --devmode --beta dnsperf

This should work on any recent release of Ubuntu; I'm running Ubuntu 16.04 "Xenial".

(Note: If you have logged in with `snap login`, `sudo` is not required.)

## Bugs

Bugs in the snap [should be reported here](https://github.com/mpontillo/dnsperf/issues) (in my fork of the repository) since the snap is not maintained by [Nominum](https://github.com/nominum/).

## Contributing

[This pull request](https://github.com/nominum/dnsperf/pull/1) has some information of what else can be done to make this snap better.

### Builds

Builds are performed using [build.snapcraft.io](https://build.snapcraft.io/) from this repository; what you see is what you get.

If you want to do a local build of the snap, simply run `snapcraft` after cloning this repository. Edit the `snap/snapcraft.yaml` file to make changes.