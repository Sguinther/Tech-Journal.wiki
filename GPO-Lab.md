CREATING OU VIA POWERSHELL,

- New-ADOrganizationalUnit -Name "name here"

Thats literally all that you need to do for that. 

To delete a protected ou, enter:

- Get-ADOrganizationalUnit -Identity 'OU=ou name' |
    Set-ADObject -ProtectedFromAccidentalDeletion:$false -PassThru |
    Remove-ADOrganizationalUnit -Confirm:$false


To move items to a new OU in GUI, simply find the device or user name and drag to the desired OU. 




