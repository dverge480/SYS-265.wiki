### Lab
<img width="606" height="359" alt="Screenshot 2026-02-27 234446" src="https://github.com/user-attachments/assets/8cf7ecf2-7987-44cb-927b-fae48dbe5877" />

New-ADOrganizationalUnit -Name 'Insert OU Name' -ProtectedFromAccidentalDeletion $FALSE
Move-ADobject 'CN=object_name,OU=OU_name,DC=domain,DC=domain(local)' -TargetPath 'OU=new_ou,DC=domain,DC=domain(local)'
Move-ADobject 'CN=object_name,OU=OU_name,DC=domain,DC=domain(local)' -TargetPath 'OU=new_ou,DC=domain,DC=domain(local)'
Remove-ADOrganizationalUnit -Identity "OU=OU_name,DC=domain,DC=domain(local)" -Recursive -Confirm:$false

Above demonstrates the template for a powershell script that can add a new OU, delete an old OU, and move objects to and from.


<img width="947" height="202" alt="Screenshot 2026-02-27 234353" src="https://github.com/user-attachments/assets/03094173-54f0-4fab-9bec-b1d5c0d89514" />

### Event Log

