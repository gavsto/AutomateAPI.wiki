**Warning - Some of the commands below can Impact your agents so proceed with care**

## Start with this
```Get-AutomateComputer -Online $False | Compare-AutomateControlStatus``` which will give you a list of Computers that are online in Control and Offline in Automate. You can also run ```Compare-AutomateControlStatus``` on its own which will check all machines in Automate. If you want to return every session comparison between Automate and Control, you can do $Object = Compare-AutomateControlStatus -AllResults

## Then Autofix (start with Restart service)
`Get-AutomateComputer -Online $False | Compare-AutomateControlStatus | Repair-AutomateAgent -AutofixRestartService`

`Get-AutomateComputer -Online $False | Compare-AutomateControlStatus | Repair-AutomateAgent -AutofixReinstallService`

## What does this do?
In basic terms it gets a list of computers, checks their status versus the equivalent status in control, then initialises commands using https://github.com/LabtechConsulting/LabTech-Powershell-Module to either restart services or reinstall an agent. It then returns an object of the results.

## What if I want to miss a few agents
In the commands above you will be prompted for each agent it finds and you can press y or n to process them

## What if I want to run them all and not get prompted?
Add `-Confirm:$false` to the parameters on Repair-AutomateAgent