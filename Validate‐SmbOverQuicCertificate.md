Runs basic checks against a certificate, or the entire LocalMachine\My store, to verify whether a certificate is SMB over QUIC (TLS 1.3) compatible.

## SYNTAX

```powershell
.\Validate-SmbOverQuicCertificate.ps1 [-Thumbprint <String>] 
                                      [-Detailed] 
                                      [-IgnoreOS] 
                                      [-Passthru] 
                                      [-LogPath <String>] 
                                      [-Verbose]
```

## Parameters

### 

### -Thumbprint

The certificate thumbprint to be used to setup the SMB over QUIC server. The certificate must be in LocalMachine\My (Comptuer > Personal).

```yaml
Type                       : System.String
Parameter Sets             : 
Aliases                    :
Required                   : True
Position                   : Named
Default value              : None
Accept pipeline input      : False
Accept wildcard characters : False
```

### -Detailed

Generates a detailed output rather than default PowerShell formatting.

```yaml
Type                       : Switch
Parameter Sets             :
Aliases                    :
Required                   : False
Position                   : Named
Default value              : None
Accept pipeline input      : False
Accept wildcard characters : False
```

### -IgnoreOS

Can be used to test a certificate on an OS that cannot be used as an SMB over QUIC server.

```yaml
Type                       : Switch
Parameter Sets             :
Aliases                    :
Required                   : False
Position                   : Named
Default value              : None
Accept pipeline input      : False
Accept wildcard characters : False
```

### -Passthru

Passes the validation object(s) to the pipeline or success stream.

```yaml
Type                       : Switch
Parameter Sets             :
Aliases                    :
Required                   : False
Position                   : Named
Default value              : None
Accept pipeline input      : False
Accept wildcard characters : False
```

### -LogPath

Writes verbose logging to files in the provided path. This can be used to audit changes and the script actions and should be collected when submitting a GitHub issue for troubleshooting purposes.

```yaml
Type                       : System.String
Parameter Sets             :
Aliases                    :
Required                   : False
Position                   : Named
Default value              : None
Accept pipeline input      : False
Accept wildcard characters : False
```

### -Verbose

Writes verbose logging to the console.

```yaml
Type                       : Switch
Parameter Sets             : 
Aliases                    :
Required                   : False
Position                   : Named
Default value              : None
Accept pipeline input      : False
Accept wildcard characters : False
```

## Examples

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