Runs basic checks against a certificate, or the entire LocalMachine\My store, to verify whether a certificate is SMB over QUIC (TLS 1.3) compatible.


```powershell
### Standard output mode ###
# test all scripts in LocalMachine\My
.\Validate-SmbOverQuicCertificate.ps1

# test a single certificate
.\Validate-SmbOverQuicCertificate.ps1 -Thumbprint <thumbprint>


### Detailed output mode ###
# test all scripts in LocalMachine\My with detailed results
.\Validate-SmbOverQuicCertificate.ps1 -Detailed

# test a single certificate with detailed results
.\Validate-SmbOverQuicCertificate.ps1 -Thumbprint <thumbprint> -Detailed


### IgnoreOS ###
# test a certificate on a versions of Windows that do not support SMB over QUIC server. This can be used for validation purposes.
# with detailed output.
.\Validate-SmbOverQuicCertificate.ps1 -Thumbprint <thumbprint> -Detailed -IgnoreOS


### Quiet mode ###
# return a boolean ($true or $false)
# Requires:
#    - PowerShell 7
#    - Thumbprint
# Optional:
#    - IgnoreOS
# Ignores:
#    - Detailed
#    - PassThru
.\Validate-SmbOverQuicCertificate.ps1 -Thumbprint <thumbprint> -Quiet


### Passthru mode ###
# returns the [SoQCertValidation] object(s)
# Detailed is ignored.
$isCertSoQValid = .\Validate-SmbOverQuicCertificate.ps1 -Thumbprint <thumbprint> -Passthru

### Troubleshooting ###
# run with verbose output, shows where certificates fail a test.
.\Validate-SmbOverQuicCertificate.ps1 -Verbose

# log events to file
.\Validate-SmbOverQuicCertificate.ps1 -LogPath C:\temp
```