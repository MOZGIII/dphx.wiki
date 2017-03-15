# Windows specific tips

## Running with power shell

Install dphx to you program files at `C:\Program Files\dphx\dphx.exe` and use the following script to run it.

```ps1
# SSH server address.
$env:DPHX_SSH_ADDR='example.net'

# SSH username.
$env:DPHX_SSH_USER='user'

# SSH public key files list (optional).
$env:DPHX_SSH_PUBLIC_KEYS="$($env:USERPROFILE)/.ssh/id_rsa"

# Other options...

cd "$($env:ProgramFiles)\dphx"
.\dphx 2>&1 | %{ "$_" }
```