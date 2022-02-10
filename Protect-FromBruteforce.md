# Protect-FromBruteforce

The script checks the logs and adds the ip address to the firewall rule depending on the specified parameters.
The Protect-FromBruteforce cmdlet returns the instances of IPAddress that match the search parameters.

``` Powershell
Protect-FromBruteforce
[-Attemts <int>]
[-Last <float>]
[-SMB]
[-RDP]
[-WinRM]
[-WhatIf]
```

# Description

List of parameters for **Protect-FromBruteforce**:

_Attempts_ specifies the number of successful logins to add an IP address to the whitelist.

_Last_ specifies the time period in hours for which the log should be fetched.

_SMB_ adds IP addresses from the log in the specified selection to the standard SMB rules.

_RDP_ adds IP addresses from the log in the specified selection to the standard remote desktop rules.

_WinRM_ adds IP addresses from the log in the specified selection to the standard WinRM rules.

_Whatif_ shows the result of execution without creating or changing firewall rules.

## Examples

#### Example 1: Simple

It displays IP addresses that have had at least one successful login in the last 24 hours and adds them to the default RDP firewall rule.

``` Powershell
Protect-FromBruteforce
```

#### Example 2: With parameters

It displays IP addresses that have had at least one successful login in the last hour and adds them to the default RDP firewall rule.

``` Powershell
Protect-FromBruteforce -Attempts 1 -Last 1
``` 

#### Example 3: Add IP address into RDP, SMB, and WinRM firewall rules

It displays IP addresses that have had at least one successful login in the last 24 hours and adds them to the default RDP, WinRm and SMB firewall rule.

```Powershell
Protect-FromBruteforce -RDP -SMB -WinRM
````
