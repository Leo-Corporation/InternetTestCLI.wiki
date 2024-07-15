Welcome to the InternetTest CLI Wiki! Here you will find comprehensive documentation to help you get started with InternetTest CLI, a powerful command line interface that replicates the features of [InternetTest Pro](https://github.com/Leo-Corporation/InternetTest).

## Table of Contents

- [Introduction](#introduction)
- [Installation](#installation)
- [Usage](#usage)
- [Commands](#commands)
  - [dns](#dns)
  - [downdetector](#downdetector)
  - [ip](#ip)
  - [ping](#ping)
  - [request](#request)
  - [trace](#trace)
  - [update](#update)
  - [wifi password](#wifi-password)
- [Contributing](#contributing)
- [License](#license)

## Introduction

InternetTest CLI is a versatile tool for network diagnostics and troubleshooting. It allows you to:

- Locate IP addresses
- Send ping requests
- Get DNS information
- Check if a website is down
- Retrieve public IP address information
- Execute traceroutes
- Retrieve saved WiFi passwords

## Installation

To install InternetTest CLI, download the file corresponding to your platform:

- [Windows (x64) - ZIP file](https://www.mediafire.com/file/ryyi06667u4kwzc/itcli-win-x64.zip/file)
- [macOS (x64) - ZIP file](https://www.mediafire.com/file/pv6dg8e62xd1wzm/itcli-osx-x64.zip/file)
- [Linux (x64) - TAR file](https://www.mediafire.com/file/rflhxkb1xubgl1x/itcli-linux-x64.tar/file)

Once you have downloaded and extracted the file, you can run the CLI in a terminal.

For more detailed installation instructions, please visit the [Installation Guide](./Installation).

## Usage

Basic usage of InternetTest CLI is straightforward. Use the following syntax:

```sh
itcli [options]
itcli [command] [...]
```

## Commands

### dns

Gets DNS information about a domain name.

[Read more about the `dns` command](/DNS-Command)

### downdetector

Checks if a website is down.

[Read more about the `downdetector` command](/DownDetector-Command)

### ip

Retrieves information about your public IP address. Subcommands: `ip config`, `ip locate`.

[Read more about the `ip` command](/IP-Commands)

### ping

Makes a ping request to a URL.

[Read more about the `ping` command](/Ping-Command)

### request

Makes a request to the specified resource.

[Read more about the `request` command](/Request-Command)

### trace

Executes a traceroute for a provided website.

[Read more about the `trace` command](/Trace-Command)

### update

Checks if a newer version of InternetTest CLI is available.

[Read more about the `update` command](/Update-Command)

### wifi password

Retrieves your saved WiFi passwords.

[Read more about the `wifi password` command](/WiFi-Command)

## Contributing

We welcome contributions! If you would like to contribute to InternetTest CLI, please read our [Contributing Guide](https://github.com/Leo-Corporation/InternetTestCLI/blob/main/CONTRIBUTING.md).

## License

This project is licensed under the MIT License - see the [LICENSE](https://github.com/Leo-Corporation/InternetTestCLI/blob/main/LICENSE) file for details.
