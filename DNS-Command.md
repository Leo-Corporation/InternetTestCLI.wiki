The `dns` command retrieves DNS information about a specified domain name.

## Usage

```sh
itcli dns <site> [options]
```

## Parameters

- **site**: The URL of the site for which DNS information is to be retrieved.

## Options

- `-a` or `--advanced`: Display all information for Whois. Default: `False`.
- `-r` or `--record-types`: Only display the provided record types. Choices: `None`, `A`, `NS`, `MD`, `MF`, `CNAME`, `SOA`, `MB`, `MG`, `MR`, `NULL`, `WKS`, `PTR`, `HINFO`, `MINFO`, `MX`, `TXT`, `RP`, `AFSDB`, `AAAA`, `SRV`, `NAPTR`, `CERT`, `OPT`, `DS`, `SSHFP`, `RRSIG`, `NSEC`, `DNSKEY`, `NSEC3`, `NSEC3PARAM`, `TLSA`, `SPF`, `URI`, `CAA`.
- `-h` or `--help`: Shows help text.

## Examples

### Basic Usage

To get basic DNS information for a domain:

```sh
itcli dns example.com
```

### Advanced Information

To get DNS and all WHOIS information available for a domain:

```sh
itcli dns example.com --advanced
```

### Specific Record Types

To get specific DNS record types for a domain, such as `A` and `MX` records:

```sh
itcli dns example.com --record-types A,MX
```
