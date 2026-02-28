### Lab
<img width="606" height="359" alt="Screenshot 2026-02-27 234446" src="https://github.com/user-attachments/assets/8cf7ecf2-7987-44cb-927b-fae48dbe5877" />

New-ADOrganizationalUnit -Name 'Insert OU Name' -ProtectedFromAccidentalDeletion $FALSE
Move-ADobject 'CN=object_name,OU=OU_name,DC=domain,DC=domain(local)' -TargetPath 'OU=new_ou,DC=domain,DC=domain(local)'
Move-ADobject 'CN=object_name,OU=OU_name,DC=domain,DC=domain(local)' -TargetPath 'OU=new_ou,DC=domain,DC=domain(local)'
Remove-ADOrganizationalUnit -Identity "OU=OU_name,DC=domain,DC=domain(local)" -Recursive -Confirm:$false

Above demonstrates the template for a powershell script that can add a new OU, delete an old OU, and move objects to and from.


<img width="947" height="202" alt="Screenshot 2026-02-27 234353" src="https://github.com/user-attachments/assets/03094173-54f0-4fab-9bec-b1d5c0d89514" />

### Event Log

With the new GPO setting, run gpupdate /force on WKS01, and then allow the restart when prompted. Log on WKS01 under your regular named account and the new GPO should have installed Putty.

To prove that the update went through via a GPO SW Deployment, I can examine log events.

Event Viewer > Windows logs > System > Filter Current Log. In this filter: Event level = Information, Event Sources = Application Management Group Policy


<img width="697" height="488" alt="Screenshot 2026-02-28 003409" src="https://github.com/user-attachments/assets/036a63a5-0ca9-43be-be96-2a601c156a09" />


You can also use the pwoershell command demonstrated below.


<img width="1089" height="278" alt="Screenshot 2026-02-28 003521" src="https://github.com/user-attachments/assets/4eae08c5-8bde-4576-9dc2-3d3bd4446c90" />
