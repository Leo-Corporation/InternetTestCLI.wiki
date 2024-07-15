The `ping` command makes a ping request to a specified URL.

## Usage

```sh
itcli ping <site> [options]
```

## Parameters

- **site**: The URL of the site to ping.

## Options

- `-a` or `--amount`: The number of ping requests to make. Default: `4`.
- `-h` or `--help`: Shows help text.

## Examples

### Basic Usage

To make a basic ping request to a site:

```sh
itcli ping example.com
```

### Specifying Number of Ping Requests

To specify the number of ping requests to make:

```sh
itcli ping example.com --amount 10
```
