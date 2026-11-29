<p align="center">
  <img src="https://raw.githubusercontent.com/Metaphrasis/.github/main/profile/assets/dragoman.png" alt="Dragoman logo" width="96">
</p>

# Dragoman

Dragoman is a translation layer that runs Apple's macOS 27 on x86-64 PCs.

## Supported macOS versions

| macOS | Status | Notes |
|---|---|---|
| 27 | Supported | Tested with macOS 27.2. Other 27 builds are accepted with a warning. |

Dragoman is a fork of **Stela**. Its original author has removed the code from
the original repository and archived it. This organization continues the work
under the Dragoman name.

## What is in this organization

- **Core**: the boot program, the translator from arm64 to x86-64, and the
  shared drivers and services.
- **Creator**: the tools for building and installing Dragoman: a command-line
  tool and a graphical app.
- **GPU drivers**: NVIDIA, AMD and Intel graphics, one folder per vendor.
- **Legacy**: support for Intel Macs, tracked per model identifier, with a
  progress table and issue templates.

## Get involved

- Own an Intel Mac? Check the [legacy progress table](https://github.com/Metaphrasis/legacy)
  and open a **model request** issue to help test your model.
- Found a bug? Open a bug report in the repository where you found it.

Hardware support is still in development. Please include your model identifier
and boot logs in every report, and never share your serial number or other
personal data.
