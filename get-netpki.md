# get-netpki

## Help

```
usage: pywerview.py get-netpki [-h] [-w DOMAIN] [-u USER] [-p PASSWORD] [--hashes LMHASH:NTHASH] [-k] -t DOMAIN_CONTROLLER [--tls] [-l {CRITICAL,WARNING,DEBUG,ULTRA}] [--json]
                               [--cert USER_CERT] [--key USER_KEY] [--simple-auth] [-d QUERIED_DOMAIN] [--resolve-sids] [--full-data] [--caname QUERIED_CA_NAME]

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
  --full-data           If set, returns full information on the pki
  --caname QUERIED_CA_NAME
                        CA name to query (wildcards accepted)
```

## Examples

### Basic usage

```console
user@goad:~/pywerview $ python3 pywerview.py get-netpki -u cersei.lannister -p il0vejaime -w sevenkingdoms.local -d sevenkingdoms.local -t kingslanding.sevenkingdoms.local
displayname:              SEVENKINGDOMS-CA
name:                     SEVENKINGDOMS-CA
dnshostname:              kingslanding.sevenkingdoms.local
certificatetemplates:     DirectoryEmailReplication, DomainControllerAuthentication, KerberosAuthentication, EFSRecovery, EFS, 
                          DomainController, WebServer, Machine, User, SubCA, Administrator
mspki-enrollment-servers: 
allowedprincipals:        S-1-5-11
```

### Display full data and resolve `allowedprincipals`

```console
user@goad:~/pywerview $ python3 pywerview.py get-netpki -u cersei.lannister -p il0vejaime -w sevenkingdoms.local -d sevenkingdoms.local -t kingslanding.sevenkingdoms.local --resolve-sids --full-data
objectclass:            top, pKIEnrollmentService
cn:                     SEVENKINGDOMS-CA
cacertificate:          3082037d30820265a003020102021046a38a86354906b847fe448bd376e856300d06092a864886f70d01010b050030513...
distinguishedname:      CN=SEVENKINGDOMS-CA,CN=Enrollment Services,CN=Public Key Services,CN=Services,CN=Configuration,DC=sevenkingdoms,DC=local
instancetype:           4
whencreated:            2025-07-29 11:32:11+00:00
whenchanged:            2025-07-29 11:32:11+00:00
displayname:            SEVENKINGDOMS-CA
usncreated:             20661
usnchanged:             20730
showinadvancedviewonly: True
ntsecuritydescriptor:   0100048c000000000000000000000000140000000400d4000600000005002800000100000100000068c9100efb78d21190d4...
name:                   SEVENKINGDOMS-CA
objectguid:             {17d6359c-1720-4e67-88e3-bd3932c1881b}
flags:                  10
dnshostname:            kingslanding.sevenkingdoms.local
cacertificatedn:        CN=SEVENKINGDOMS-CA, DC=sevenkingdoms, DC=local
objectcategory:         CN=PKI-Enrollment-Service,CN=Schema,CN=Configuration,DC=sevenkingdoms,DC=local
certificatetemplates:   DirectoryEmailReplication, DomainControllerAuthentication, KerberosAuthentication, EFSRecovery, EFS, 
                        DomainController, WebServer, Machine, User, SubCA, Administrator
dscorepropagationdata:  2025-07-29 11:32:11+00:00, 2025-07-29 11:32:11+00:00, 1601-01-01 00:00:00+00:00
```

