## Basic Usage
For a full command list, run Get-Help Get-AutomateComputer -Full

`Get-AutomateComputer -ComputerID 1` <-- Gets information about a particular computer

`Get-AutomateComputer 1` <-- Gets information about a particular computer, a shortcut for above

`Get-AutomateComputer -ComputerID 1,2,3,4,5` <-- Gets information about multiple computers

`Get-AutomateComputer -AllComputers` <-- Gets all computers, regardless of how many you get

## Basic Searches
`Get-AutomateComputer -OperatingSystem "Windows 7"` <-- Gets all Windows 7 Computers

`Get-AutomateComputer -OperatingSystem "Windows 7" -Online $True` <-- Gets all Windows 7 Computers that are online

`Get-AutomateComputer -OperatingSystem "Windows 7" -Online $True` -Client "Rancor"` <-- Gets all Windows 7 Computers that are online and at Client Rancor

