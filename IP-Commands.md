The `ip` command retrieves information about your public IP address.

## Usage

```sh
itcli ip [options]
itcli ip [command] [...]
```

## Options

- `-h` or `--help`: Shows help text.

## Commands

### config

Retrieves information about your IP configuration.

### locate

Retrieves information about an IP address and its position.

---

You can run `itcli ip [command] --help` to show help on a specific command.

## Example

To get information about your public IP address:

```sh
itcli ip
```

---

# IP Config

The `ip config` command retrieves information about your IP configuration.

## Usage

```sh
itcli ip config [options]
```

## Options

- `-h` or `--help`: Shows help text.

## Example

To get information about your IP configuration:

```sh
itcli ip config
```

---

# IP Locate Command

The `ip locate` command retrieves information about an IP address and its position.

## Usage

```sh
itcli ip locate <ip> [options]
```

## Parameters

- **ip**: The IP address to locate.

## Options

- `-m` or `--map`: Only shows the link to see the approximate location on a map. Default: `False`.
- `-h` or `--help`: Shows help text.

## Examples

### Basic Usage

To locate an IP address:

```sh
itcli ip locate 8.8.8.8
```

### Show Map Link

To get only the link to the approximate location on a map:

```sh
itcli ip locate 8.8.8.8 --map
```
