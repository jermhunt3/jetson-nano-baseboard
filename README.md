# Jetson Nano Baseboard

Copyright (c) 2020-2025 [Antmicro](https://www.antmicro.com)

[![image](https://img.shields.io/badge/View%20on-Antmicro%20Open%20Source%20Portal-332d37?style=flat-square)](https://opensource.antmicro.com/projects/jetson-nano-baseboard)
[![image](https://img.shields.io/badge/View%20on-Antmicro%20Open%20Hardware%20Portal-332d37?style=flat-square)](https://openhardware.antmicro.com/boards/jetson-nano-baseboard/?github=https%3A%2F%2Fgithub.com%2Fantmicro%2Fjetson-nano-baseboard%2Ftree%2Fmain&tab=features)
![Jetson Nano Devboard](/img/jetson-nano-baseboard.png)

## Overview

This project contains open hardware design files for a baseboard supporting the NVIDIA Jetson Nano, Xavier NX and TX2 NX SoMs.
It was created by [Antmicro](https://antmicro.com), a custom hardware, software and AI engineering company and NVIDIA's Jetson ecosystem partner.
The board can be interfaced with MIPI CSI-2 video devices through a unified Flexible Flat Cable (FFC) connector, supporting up to 4 sensors in a 2-lane configuration or 3 sensors in a 4-lane configuration.
Please refer to the Product Design Guide for the relevant SoM for more details regarding the supported CSI lane mappings.
You will find the SoM-related resources in NVIDIA's [Jetson Download Center](https://developer.nvidia.com/embedded/downloads). 

The design files for this project starting from Rev. 1.5 are provided and maintained in KiCad.
Older revisions of the board were prepared in Altium Designer and are kept on a separate [branch](https://github.com/antmicro/jetson-nano-baseboard/tree/1.4.7-altium).

### Project structure:

The main directory contains the KiCad design files, LICENSE and README.
The remaining files are stored in the following directories:

* ``img`` - contains graphics for this README
* ``linux-patches`` - contains patches which add camera support for camera modules from Allied Vision (see the BSP section below)

## Key features

* Jetson Nano / Xavier NX / TX2 NX SO-DIMM connector
* Gigabit Ethernet RJ45 connector
* Micro USB debug connector
* USB-C DFP (Host) port
* Micro HDMI video output interface
* Mini DisplayPort video output interface
* 2x 50-pin FFC connectors exposing up to 4 MIPI CSI-2 camera interfaces
* M.2 (key M) connector exposing PCIe x4 interface
* RTC battery backup
* EEPROM for storing board ID/SN
* 100x55mm (3.93 x 2.16 inch) mechanical outline 

## Getting started

The board can be produced and assembled using the provided design files.
Please take a look at the mechanical layers for more information regarding the PCB stackup recommended for fabrication.
The board can be powered by a voltage in the 6-36VDC range.
It is recommended to use a 12V 2A DC supply to power the board.
The board has an integrated power sequencer that starts the module automatically right after applying power supply.

### BSP

The baseboard's I/O interfaces are supported in the standard [Linux for Tegra (L4T) BSPs](https://developer.nvidia.com/embedded/linux-tegra) provided by NVIDIA for Jetson Nano / Xavier NX / TX2 NX. 
The BSP should work with the Open Source Jetson Baseboard out of the box.
However, to use the baseboard with various cameras and other accessories you may need to make modifications.
If you plan to use the board with Allied Vision [Alvium](https://www.alliedvision.com/en/products/embedded-vision-solutions/alvium-camera-modules-for-embedded-and-machine-vision-applications.html) image sensors, there is a ``linux-patches`` directory, which contains patch files that add support for the Allied Vision cameras for this baseboard with the Jetson Nano NX module.
The patches are named with the L4T release and can be applied to the corresponding branches of the Linux [repository](https://github.com/alliedvision/linux_nvidia_jetson) released by Allied Vision. 
Antmicro's services involve BSP development so you can hire us to make the necessary modifications for you.

You can use the USB OTG interface connector to upload a BSP image to a SoM inserted into the baseboard.

### Debug UART connection

Most of the debug messages are provided through the serial console.
The board includes an FTDI chip providing the UART interface to the host PC.
Please refer to the schematic sheets for more details.
The default debug UART channel is accessible through ``/dev/ttyUSB0`` (assuming that there are no other FTDI units connected to your PC).
The default baudrate for serial debug connection is 115200 baud with an 8-bit transmission, 1 stop bit and with no flow control.

### Revision info

1.5.x revision includes the design files converted into KiCad.
The BOM has been altered so the board can be produced despite the global chip shortage situation.
Revision 1.5.x changes the I2C multiplexer (PCA9548 -> PCA9547) used for handling the cameras and video accessories. 
You may need to adjust the devicetree entries for video accessories to make them work with the new I2C multiplexer chip.

## License

This project is licensed under the [Apache-2.0](LICENSE) license.

- Improve the error recovery when the database connection is lost

- Support both YAML and JSON config formats for flexibility

- Correct the timestamp format to use ISO 8601 for consistency

- Simplify the build script by using the same steps for dev and prod

- Add integration tests for the new export endpoint

- Improve the CLI help text so it's clear how to use each option

- Add integration tests for the new export endpoint

- Improve the error recovery when the database connection is lost

- Handle the duplicate key case by merging the values instead of failing

- Simplify error messages so they are actionable for the end user

- Support config reload without restart via SIGHUP or file watch

- Correct the docstring to match the actual behavior of the function

- Simplify the validation flow by reusing the same schema

- Remove the experimental feature that didn't make it into the release

- Add a small delay between retries to avoid thundering herd

- Remove the experimental feature that didn't make it into the release

- Simplify the CLI by merging the two similar subcommands into one

- Remove obsolete workaround now that the upstream bug is fixed

- Update the license file and add the new third-party notices

- Improve error message when the required env var is not set

- Update dependencies and resolve compatibility warning from pytest

- Implement retry logic for the API client when the remote returns 5xx

- Handle edge case when the response body is empty but status is 200

- Bump dependency to get the security fix for the reported CVE

- Improve error message when the required env var is not set

- Fix incorrect type hint that was causing mypy to fail in CI

- Refactor the parser to use a proper state machine instead of regex

- Fix race condition in the cache that could return stale data under load

- Correct the comparison that was using the wrong operator

- Simplify the auth flow by using a single token source

- Clean up the formatting and run the linter on the changed files

- Adjust buffer size for the stream reader to reduce memory usage

- Handle the duplicate key case by merging the values instead of failing

- Implement a simple metrics endpoint for Prometheus scraping

- Support both relative and absolute paths for the config file

- Improve the setup script to check for required tools before running

- Support both relative and absolute paths for the config file

- Fix issue where empty input was not validated before passing to the parser

- Adjust the queue size to prevent drops under burst traffic

- Correct the default so it matches what the documentation says

- Handle the partial write case and retry the remaining bytes

- Refactor exports so the public API is clearer and easier to use

- Remove redundant check that was already covered by the validator

- Clean up unused imports and fix formatting to match the project style guide

- Add validation for the config schema before applying settings

- Adjust the pool size to match the actual concurrency we need

- Bump the version and tag the release in the repo

- Implement retry logic for the API client when the remote returns 5xx

- Update the license file and add the new third-party notices

- Support both YAML and JSON config formats for flexibility

- Adjust log level for noisy messages that were filling the logs

- Correct the formula used for calculating the backoff delay

- Clean up the formatting and run the linter on the changed files

- Fix issue where empty input was not validated before passing to the parser

- Bump version to 1.2.0 and add changelog entry for the new features

- Bump the library version and pin the dependency in requirements

- Improve error message when the required env var is not set

- Adjust timeout and retry settings based on production observations

- Handle the redirect response and follow it to get the final resource

- Refactor the data layer to separate read and write paths

- Simplify the config validation by using a declarative schema

- Add a note in the README about the breaking change in 2.0

- Remove the feature flag now that the feature is fully rolled out

- Handle connection reset by the peer without crashing the worker

- Correct the timestamp format to use ISO 8601 for consistency

- Add a small delay between retries to avoid thundering herd

- Implement proper backoff with jitter for the retry logic

- Add a small delay between retries to avoid thundering herd

- Fix the off-by-one error in the date range iterator

- Handle edge case when the response body is empty but status is 200

- Remove the unused parameter that was left from an old refactor

- Remove obsolete workaround now that the upstream bug is fixed

- Implement proper backoff with jitter for the retry logic

- Remove the experimental feature that didn't make it into the release

- Improve the error recovery when the database connection is lost

- Remove deprecated CLI flag and update docs to use the new option

- Correct typo in the error message shown when validation fails

- Handle edge case when the response body is empty but status is 200

- Bump dependency to get the security fix for the reported CVE

- Improve performance by caching the result of the expensive lookup

- Implement a simple health check endpoint for the load balancer

- Improve test coverage for the helpers module to above 90%

- Improve the error recovery when the database connection is lost

- Fix the encoding issue when reading config files with non-ASCII

- Handle the case when the external service returns an empty list

- Refactor the main entry point to make it easier to test

- Adjust timeout and retry settings based on production observations

- Remove the temporary debug endpoint before the release

- Implement a simple metrics endpoint for Prometheus scraping

- Bump the CI image to use the latest stable runner version

- Bump the tool version and update the pre-commit hook config

- Clean up the deprecated alias and point callers to the new name

- Fix the ordering of middleware so auth runs before the handler
