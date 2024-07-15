The `wifi password` command retrieves your saved WiFi passwords.

> [!WARNING]  
> This command is only available on Windows.

## Usage

```sh
itcli wifi password [options]
```

## Options

- `-n` or `--name`: The name of a specific network to retrieve. Default: `""` (retrieves all saved passwords).
- `-h` or `--help`: Shows help text.

## Examples

### Retrieve All Saved WiFi Passwords

To retrieve all saved WiFi passwords:

```sh
itcli wifi password
```

### Retrieve Password for a Specific Network

To retrieve the password for a specific network:

```sh
itcli wifi password --name "MyNetwork"
```
