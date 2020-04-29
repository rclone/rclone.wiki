As of release 1.51, rclone includes support for a new config `--password-command`, documented at:

https://rclone.org/docs/#configuration-encryption

This article demonstrates how to use the Windows Powershell SecureString type and PSCredential to store your configuration file password securely in a file.

* Generate your secure password to a disk file (for the purpose of this example, `U:\rcpw.txt`):

`Read-Host -Prompt 'Enter rclone configuration password' -AsSecureString | ConvertFrom-SecureString | Out-File -FilePath U:\rcpw.txt`

* Create a Powershell script (for the purpose of this example, `C:\xx\rcpw.ps1`) to return the decrypted password from the file you created in the previous step (notice how this file is referenced in the -Path parameter). Contents of `C:\xx\rcpw.ps1`:

`(New-Object -TypeName PSCredential -ArgumentList @( 'user', ((Get-Content -Path U:\rcpw.txt) | ConvertTo-SecureString))).GetNetworkCredential().Password`

* Test it:

`rclone -vv --password-command "powershell C:\xx\rcpw.ps1" about remote:`

* Once this works, you can default the password-command parameter via setting the environment variable `RCLONE_PASSWORD_COMMAND` to:

`powershell C:\xx\rcpw.ps1`

* From then on you can use the rclone command without having to enter your configuration file password.

# Notes
## Decryption

Decryption only works under the same WIndows user/PC that created the encrypted file.

## UTF8 encoding warning

I tried this with an rclone configuration password that contained 'special characters' (in my case it was some German 'ü's). I would receive the following error from rclone in trying to use the Powershell script:

`incorrect password: password contains invalid utf8 characters`

I was able to get around this by using the following:

`[Console]::OutputEncoding = [Text.Encoding]::Utf8`

However, this goes well beyond my limited knowledge of Powershell, so user beware!

# References

* https://stackoverflow.com/questions/48083510/getting-a-password-from-secure-text-in-file-to-a-plain-text 1
* https://stackoverflow.com/questions/58438095/powershell-string-variable-with-utf-8-encoding
