# NetSpray
**`v2.dev`** — NetExec credential spraying over Multiple Protocals.

One script. Eight protocols.  Auth:- `Password, hash, Kerberos, ccache, certs`.

<img width="1199" height="512" alt="NetSpray" src="https://github.com/0xmrsecurity/NetExec-Stuff/blob/main/NetSpray.png" />

## ⚡ TL;DR

```bash
git clone https://github.com/0xmrsecurity/NetExec-Stuff.git
cd NetExec-Stuff
sudo install -m 755 NetSpray /usr/local/bin/NetSpray
```

```bash
# spray everything
NetSpray all targets.txt -u admin -p 'P@ssword123!'

# pick your protocols
NetSpray smb,ldap,winrm -u admin -p 'P@ssword123!'

# pass-the-hash
NetSpray all targets.txt -u admin -H aad3b435b51404ee:8846f7eaeexxxxx7ad06bdd830b7586c

# kerberos ccache (-u optional)
export KRB5CCNAME=user.ccache
NetSpray smb,ldap targets.txt --use-kcache

# cert auth + unpac
NetSpray smb,winrm,rdp dc01.corp.local -u admin --pfx-cert user.pfx --pfx-pass 'PFX_PASS' --unpac

# local accounts
NetSpray all targets.txt -u administrator -p 'P@ssword123!' --local-auth
```

## 🎯 Protocols

`smb` · `ldap` · `winrm` · `rdp` · `mssql` · `ssh` · `nfs` · `ftp` · or `all`

## 🔑 Auth

| Method | Flag | Works on |
| --- | --- | --- |
| Password | `-p` | all |
| NTLM hash | `-H` | smb, ldap, winrm, rdp, mssql |
| Kerberos | `-k` / `--kerberos` | smb, ldap, rdp, mssql |
| Kerberos ccache | `--use-kcache` | smb, ldap, rdp, mssql |
| PFX certificate | `--pfx-cert` + `--pfx-pass` | smb, ldap, winrm, rdp, mssql |
| Local auth | `--local-auth` | smb, winrm, rdp, mssql |
| UnPAC the hash | `--unpac` | smb only (needs `--pfx-cert`) |

**Extras:** `--continue-on-success` · `--no-bruteforce`

## 🧠 Smart stuff
- Wrong protocol for the auth method? Skipped with a reason, not a crash.
- Modifier not supported? Dropped with a note — e.g. `--unpac` only hits `smb`, the rest keep spraying.
- `-u` optional with `--use-kcache`; username comes from the ccache.
- Protocols: `SMB` or `smb, ldap`, dupes removed, `all` = everything.
- Targets: CRLF-safe, ignores blanks and `#` comments, one per line.
- Also accepts `--pfx-cert=user.pfx`, `--pfx-pass=...`, and `-h` anywhere.
- Clean errors for bad combos, missing values, unset `KRB5CCNAME`, missing PFX.

## 📖 Full help

```bash
NetSpray -h
```
Or just read the script — it's one readable bash file.

## ⚠️ Notes
- Needs [NetExec](https://www.netexec.wiki/) (`nxc` / `netexec` / `NetExec`).
- `--unpac` is SMB-only (NetExec limitation) and requires `--pfx-cert`.
- Authorized pentests only. You own the target, you own the rules.

# Proof

<img width="1199" height="512" alt="NetSpray" src="https://github.com/0xmrsecurity/NetExec-Stuff/blob/main/NetSpray.png" />
