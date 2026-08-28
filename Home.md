# titan

Titanis-native AD attack CLI with impacket-compatible flags.

| Page | |
|---|---|
| [dump](dump) | SAM · LSA · DCC2 · NTDS (DCSync) · DPAPI (browsers, WiFi, WAM, CredMan, SCCM) |
| [shell](shell) | Interactive WMI + SMB shell |
| [rbcd](rbcd) | Resource-Based Constrained Delegation attack chain |

---

## Auth flags (all subcommands)

| Flag | Notes |
|---|---|
| `-u USER` | Username |
| `-d DOMAIN` | Domain (omit for local accounts) |
| `-p PASS` | Password |
| `--hash / -hashes LM:NT` | Pass-the-hash — LM optional, NT alone works |
| `--no-pass / -no-pass` | Empty credential — use with proxychains relay |
| `-k` | Kerberos — auto-reads `KRB5CCNAME`, or supply `--ccache` |
| `--ccache FILE` | ccache file (getST.py / getTGT.py output) |
| `-K / -dc-ip HOST` | KDC / DC IP or FQDN |
| `--aes-key HEX` | AES-128 or AES-256 key |
| `[[domain/]user[:pass]@]host` | Positional impacket-style target string |

## Common flows

```bash
# Password
titan <cmd> ECORP/user:'pass'@192.168.15.40

# Pass-the-hash
titan <cmd> -u user -d ECORP -hashes :NThash -t 192.168.15.40

# Kerberos — env var
KRB5CCNAME=admin.ccache titan <cmd> -k -no-pass -t host.ecorp.local

# Kerberos — explicit ccache
titan <cmd> -k --ccache admin.ccache -t host.ecorp.local

# ntlmrelayx --socks relay
proxychains titan <cmd> -u administrator -d ECORP --no-pass -t 192.168.15.40
```
