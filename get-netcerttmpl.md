# get-netcerttmpl

## Help

```
usage: pywerview.py get-netcerttmpl [-h] [-w DOMAIN] [-u USER] [-p PASSWORD] [--hashes LMHASH:NTHASH] [-k] -t DOMAIN_CONTROLLER [--tls] [-l {CRITICAL,WARNING,DEBUG,ULTRA}] [--json]
                                    [--cert USER_CERT] [--key USER_KEY] [--simple-auth] [-d QUERIED_DOMAIN] [--resolve-sids] [--caname QUERIED_CA_NAME]

options:
  -h, --help            show this help message and exit
  -w DOMAIN, --workgroup DOMAIN
                        Name of the domain we authenticate with
  -u USER, --user USER  Username used to connect to the Domain Controller
  -p PASSWORD, --password PASSWORD
                        Password associated to the username
  --hashes LMHASH:NTHASH
                        NTLM hashes, format is [LMHASH:]NTHASH
  -k                    Use Kerberos authentication. Grabs credentials from ccache file (KRB5CCNAME) based on target parameters. If valid credentials cannot be found, it will use the ones
                        specified in the command line
  -t DOMAIN_CONTROLLER, --dc-ip DOMAIN_CONTROLLER
                        IP address of the Domain Controller to target
  --tls                 Force TLS connection to the Domain Controller
  -l {CRITICAL,WARNING,DEBUG,ULTRA}, --logging-level {CRITICAL,WARNING,DEBUG,ULTRA}
                        SDTERR logging level: CRITICAL: Only critical errors are displayed (default), WARNING: Warnings are displayed, along with citical errors, DEBUG: Debug level
                        (caution: very verbose), ULTRA: Extreme debugging level (caution: very very verbose)
  --json                Print results in JSON format
  --cert USER_CERT      Certificatie associated to the user
  --key USER_KEY        Private key associated to the user
  --simple-auth         Force SIMPLE LDAP authentication
  -d QUERIED_DOMAIN, --domain QUERIED_DOMAIN
                        Domain to query
  --resolve-sids        Resolve SIDs
  --caname QUERIED_CA_NAME
                        CA name to query
```

## Examples

### Basic usage

```console
user@goad:~/pywerview $ python3 pywerview.py get-netcerttmpl -u cersei.lannister -p il0vejaime -w sevenkingdoms.local -d sevenkingdoms.local -t kingslanding.sevenkingdoms.local 
name:                  KerberosAuthentication
pkiextendedkeyusage:   Client Authentication, Server Authentication, Smart Card Logon, KDC Authentication
mspki-enrollment-flag: AUTO_ENROLLMENT
allowedprincipals:     S-1-5-21-67569864-3602506533-194968141-498, S-1-5-21-67569864-3602506533-194968141-498, 
                       S-1-5-21-67569864-3602506533-194968141-512, S-1-5-21-67569864-3602506533-194968141-516, 
                       S-1-5-21-67569864-3602506533-194968141-519, S-1-5-21-67569864-3602506533-194968141-516, S-1-5-9, 
                       S-1-5-9

name:                  OCSPResponseSigning
pkiextendedkeyusage:   OCSP Signing
mspki-enrollment-flag: ADD_OCSP_NOCHECK, NOREVOCATIONINFOINISSUEDCERTS
allowedprincipals:     S-1-5-21-67569864-3602506533-194968141-512, S-1-5-21-67569864-3602506533-194968141-519

name:                  RASAndIASServer
pkiextendedkeyusage:   Client Authentication, Server Authentication
mspki-enrollment-flag: AUTO_ENROLLMENT
allowedprincipals:     S-1-5-21-67569864-3602506533-194968141-512, S-1-5-21-67569864-3602506533-194968141-519, 
                       S-1-5-21-67569864-3602506533-194968141-553

name:                  Workstation
pkiextendedkeyusage:   Client Authentication
mspki-enrollment-flag: AUTO_ENROLLMENT
allowedprincipals:     S-1-5-21-67569864-3602506533-194968141-512, S-1-5-21-67569864-3602506533-194968141-515, 
                       S-1-5-21-67569864-3602506533-194968141-519

name:                  DirectoryEmailReplication
pkiextendedkeyusage:   Directory Service Email Replication
mspki-enrollment-flag: INCLUDE_SYMMETRIC_ALGORITHMS, PUBLISH_TO_DS, AUTO_ENROLLMENT
allowedprincipals:     S-1-5-21-67569864-3602506533-194968141-498, S-1-5-21-67569864-3602506533-194968141-498, 
                       S-1-5-21-67569864-3602506533-194968141-512, S-1-5-21-67569864-3602506533-194968141-516, 
                       S-1-5-21-67569864-3602506533-194968141-519, S-1-5-21-67569864-3602506533-194968141-516, S-1-5-9, 
                       S-1-5-9

name:                  DomainControllerAuthentication
pkiextendedkeyusage:   Client Authentication, Server Authentication, Smart Card Logon
mspki-enrollment-flag: AUTO_ENROLLMENT
allowedprincipals:     S-1-5-21-67569864-3602506533-194968141-498, S-1-5-21-67569864-3602506533-194968141-498, 
                       S-1-5-21-67569864-3602506533-194968141-512, S-1-5-21-67569864-3602506533-194968141-516, 
                       S-1-5-21-67569864-3602506533-194968141-519, S-1-5-21-67569864-3602506533-194968141-516, S-1-5-9, 
                       S-1-5-9
[...]
```

### Query all certificate template linked to the specified CA and resolve SID

```console
user@goad:~/pywerview $ python3 pywerview.py get-netcerttmpl -u cersei.lannister -p il0vejaime -w sevenkingdoms.local -d sevenkingdoms.local -t kingslanding.sevenkingdoms.local --caname SEVENKINGDOMS-CA --resolve-sid
name:                  KerberosAuthentication
pkiextendedkeyusage:   Client Authentication, Server Authentication, Smart Card Logon, KDC Authentication
mspki-enrollment-flag: AUTO_ENROLLMENT
allowedprincipals:     CN=Enterprise Read-only Domain Controllers,CN=Users,DC=sevenkingdoms,DC=local, 
                       CN=Enterprise Read-only Domain Controllers,CN=Users,DC=sevenkingdoms,DC=local, 
                       CN=Domain Admins,CN=Users,DC=sevenkingdoms,DC=local, 
                       CN=Domain Controllers,CN=Users,DC=sevenkingdoms,DC=local, 
                       CN=Enterprise Admins,CN=Users,DC=sevenkingdoms,DC=local, 
                       CN=Domain Controllers,CN=Users,DC=sevenkingdoms,DC=local, Enterprise Domain Controllers, 
                       Enterprise Domain Controllers

name:                  DirectoryEmailReplication
pkiextendedkeyusage:   Directory Service Email Replication
mspki-enrollment-flag: INCLUDE_SYMMETRIC_ALGORITHMS, PUBLISH_TO_DS, AUTO_ENROLLMENT
allowedprincipals:     CN=Enterprise Read-only Domain Controllers,CN=Users,DC=sevenkingdoms,DC=local, 
                       CN=Enterprise Read-only Domain Controllers,CN=Users,DC=sevenkingdoms,DC=local, 
                       CN=Domain Admins,CN=Users,DC=sevenkingdoms,DC=local, 
                       CN=Domain Controllers,CN=Users,DC=sevenkingdoms,DC=local, 
                       CN=Enterprise Admins,CN=Users,DC=sevenkingdoms,DC=local, 
                       CN=Domain Controllers,CN=Users,DC=sevenkingdoms,DC=local, Enterprise Domain Controllers, 
                       Enterprise Domain Controllers

name:                  DomainControllerAuthentication
pkiextendedkeyusage:   Client Authentication, Server Authentication, Smart Card Logon
mspki-enrollment-flag: AUTO_ENROLLMENT
allowedprincipals:     CN=Enterprise Read-only Domain Controllers,CN=Users,DC=sevenkingdoms,DC=local, 
                       CN=Enterprise Read-only Domain Controllers,CN=Users,DC=sevenkingdoms,DC=local, 
                       CN=Domain Admins,CN=Users,DC=sevenkingdoms,DC=local, 
                       CN=Domain Controllers,CN=Users,DC=sevenkingdoms,DC=local, 
                       CN=Enterprise Admins,CN=Users,DC=sevenkingdoms,DC=local, 
                       CN=Domain Controllers,CN=Users,DC=sevenkingdoms,DC=local, Enterprise Domain Controllers, 
                       Enterprise Domain Controllers
[...]
```