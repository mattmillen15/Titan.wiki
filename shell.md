# titan shell

Interactive WMI + SMB shell. Commands run via WMI exec; file ops via Smb2Client.

## Flags

| Flag | Default | |
|---|---|---|
| `-t HOST` | | Target host |
| `-w PATH` | `C:\Windows\System32` | Initial working directory |
| `--timeout SEC` | `120` | Command execution timeout |
| `-v` | | Verbose |

Auth flags: see [Home](Home).

## Built-in commands

| Command | |
|---|---|
| `!upload <local> [remote]` | Upload file to remote host via SMB |
| `!download <remote> [local]` | Download file from remote host |
| `!ls [path]` | List remote directory |
| `!cd <path>` | Change remote working directory |
| `!pwd` | Print remote working directory |
| `!ps` | List running processes (WMI) |
| `!services` | List services (SCM) |
| `!shares` | List SMB shares |
| `!help` | Show command list |
| `exit` / `quit` | Exit shell |

All other input is passed to `cmd.exe` on the target.

## Examples

```bash
titan shell ECORP/user:'pass'@192.168.15.42

titan shell -u administrator -d ECORP -hashes :NThash -t 192.168.15.42

KRB5CCNAME=admin.ccache titan shell -k -no-pass -t server.ecorp.local

proxychains titan shell -u administrator -d ECORP --no-pass -t 192.168.15.42

# Custom starting directory
titan shell -u user -d ECORP -p 'pass' -t 192.168.15.42 -w 'C:\Users\Administrator\Desktop'
```
