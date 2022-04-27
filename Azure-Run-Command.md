From Azure Portal for IaaS VM. select the Run command in Operations and select PowerShellScript
![image](https://user-images.githubusercontent.com/50022305/165420837-522a8de5-31a5-44ba-806b-70310b2641c8.png)

Paste powershell script to run .

eg: for disabling Windows Firewall.

```
Get-NetFirewallProfile | Format-Table Name, Enabled

Set-NetFirewallProfile -Profile Domain, Public, Private -Enabled False
```