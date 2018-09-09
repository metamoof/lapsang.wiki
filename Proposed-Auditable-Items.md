# Active Directory Baseline Configuration

***
* Check if AD is replicating
* Check for lethal combinations of access roles
* [Check if password complexity has been defined by policy #17](https://github.com/metamoof/lapsang/issues/17)
* Check if lockout threshold has been set or is too low
* Check if lockout observation window has been set
* Check if lockout time out has been set
* AD version too low, Forest version too low
* Server patch level
* Trust relationships
* Delegation of access
* Non expiring passwords
* Firewall rules

# User and Roles Baseline Configuration

***
* LAPS tool not detected as present in environment
* Service accounts not restricted (interactive login permitted etc.)
* Service accounts running in too privileged a state
* Passwords not being encrypted correctly per policy
* Password reuse
* User role and permissions auditing (checking for overly privileged accounts, checking for retained access after departmental changes)
* Data access control