# get-netuser

## Help

```console
usage: pywerview.py get-netuser [-h] [-w DOMAIN] [-u USER] [-p PASSWORD] [--hashes LMHASH:NTHASH] [-k] -t DOMAIN_CONTROLLER [--tls] [-l {CRITICAL,WARNING,DEBUG,ULTRA}] [--json]
                                [--cert USER_CERT] [--key USER_KEY] [--simple-auth] [--username QUERIED_USERNAME] [-d QUERIED_DOMAIN] [-a ADS_PATH] [--unconstrained] [--admin-count]
                                [--allow-delegation] [--preauth-notreq] [--spn] [--custom-filter CUSTOM_FILTER] [--attributes ATTRIBUTES [ATTRIBUTES ...]]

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
  --username QUERIED_USERNAME
                        Username to query (wildcards accepted)
  -d QUERIED_DOMAIN, --domain QUERIED_DOMAIN
                        Domain to query
  -a ADS_PATH, --ads-path ADS_PATH
                        Additional ADS path
  --unconstrained       Query only users with unconstrained delegation
  --admin-count         Query only users with adminCount=1
  --allow-delegation    Return user accounts that are not marked as 'sensitive and not allowed for delegation'
  --preauth-notreq      Search for users with the PREAUTH_NOT_REQUIRED account control
  --spn                 Query only users with not-null Service Principal Names
  --custom-filter CUSTOM_FILTER
                        Custom filter
  --attributes ATTRIBUTES [ATTRIBUTES ...]
                        Object attributes to return
```

## Examples

### Basic usage

```console
user@goad:~/pywerview $ python3 pywerview.py get-netuser -u cersei.lannister -p il0vejaime -t kingslanding.sevenkingdoms.local --username tywin.lannister

objectclass:           top, person, organizationalPerson, user                                                                                                                                
cn:                    tywin.lannister                                                         
sn:                    Lanister                                                                
l:                     Casterly Rock                                                           
description:           Tywin Lanister                                                          
givenname:             Tywin                                                                   
distinguishedname:     CN=tywin.lannister,OU=Crownlands,DC=sevenkingdoms,DC=local
instancetype:          4                                                                       
whencreated:           2025-07-29 11:24:03+00:00                                               
whenchanged:           2025-12-09 14:01:52+00:00        
usncreated:            17504                                                                   
memberof:              CN=Lannister,OU=Westerlands,DC=sevenkingdoms,DC=local                   
usnchanged:            1111636                                                                                                                                                                
name:                  tywin.lannister                                                         
objectguid:            {661402ca-8a2e-48c7-b38a-0be4948abfcb}                 
useraccountcontrol:    NORMAL_ACCOUNT, DONT_EXPIRE_PASSWORD
badpwdcount:           3                                                                       
codepage:              0                                                                       
countrycode:           0                                                                       
badpasswordtime:       2025-12-09 14:11:49.257532+00:00                                      
lastlogoff:            1601-01-01 00:00:00+00:00
lastlogon:             1601-01-01 00:00:00+00:00                                                                                                                                              
pwdlastset:            2025-07-29 11:24:03.158035+00:00                            
primarygroupid:        513                                                                     
objectsid:             S-1-5-21-67569864-3602506533-194968141-1113                             
accountexpires:        9999-12-31 23:59:59.999999+00:00                                        
logoncount:            0                                                                       
samaccountname:        tywin.lannister                                                         
samaccounttype:        USER_OBJECT                                                             
managedobjects:        CN=Lannister,OU=Westerlands,DC=sevenkingdoms,DC=local
objectcategory:        CN=Person,CN=Schema,CN=Configuration,DC=sevenkingdoms,DC=local          
dscorepropagationdata: 2025-11-28 07:55:25+00:00, 2025-07-29 11:34:24+00:00, 1601-01-01 00:00:01+00:00
lastlogontimestamp:    2025-12-09 14:01:52.855202+00:00
```

### Extract some attributes

```console
user@goad-linux:~/pywerview $ python3 pywerview.py get-netuser -u cersei.lannister -p il0vejaime -t kingslanding.sevenkingdoms.local --attributes samaccountname description
description:    Maester Pycelle
samaccountname: maester.pycelle

description:    Lord Varys
samaccountname: lord.varys

description:    Petyer Baelish
samaccountname: petyer.baelish

description:    Stannis Baratheon
samaccountname: stannis.baratheon

description:    Renly Baratheon
samaccountname: renly.baratheon

description:    Joffrey Baratheon
samaccountname: joffrey.baratheon

description:    Robert Lanister
samaccountname: robert.baratheon

description:    Tyron Lanister
samaccountname: tyron.lannister

description:    Cersei Lanister
samaccountname: cersei.lannister

[...]
```

### Perform a search within an ADS path 

```console
user@goad-linux:~/pywerview $ python3 pywerview.py get-netuser -u cersei.lannister -p il0vejaime -t kingslanding.sevenkingdoms.local -a 'OU=Crownlands,DC=sevenkingdoms,DC=local' --attributes distinguishedname
distinguishedname: CN=robert.baratheon,OU=Crownlands,DC=sevenkingdoms,DC=local

distinguishedname: CN=cersei.lannister,OU=Crownlands,DC=sevenkingdoms,DC=local

distinguishedname: CN=jaime.lannister,OU=Crownlands,DC=sevenkingdoms,DC=local

distinguishedname: CN=tywin.lannister,OU=Crownlands,DC=sevenkingdoms,DC=local

distinguishedname: CN=maester.pycelle,OU=Crownlands,DC=sevenkingdoms,DC=local

distinguishedname: CN=lord.varys,OU=Crownlands,DC=sevenkingdoms,DC=local

distinguishedname: CN=petyer.baelish,OU=Crownlands,DC=sevenkingdoms,DC=local

distinguishedname: CN=stannis.baratheon,OU=Crownlands,DC=sevenkingdoms,DC=local

distinguishedname: CN=renly.baratheon,OU=Crownlands,DC=sevenkingdoms,DC=local

distinguishedname: CN=joffrey.baratheon,OU=Crownlands,DC=sevenkingdoms,DC=local
```