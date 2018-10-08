
$guestOSProfile = (Get-SCGuestOSProfile -Name 'WIN-OS-DEV-BASE')

$OU = 'OU=Servers,DC=dev,DC=casa,DC=local'

Set-SCGuestOSProfile -GuestOSProfile $GuestOSProfile -DomainJoinOrganizationalUnit $OU

$guestOSProfile = (Get-SCGuestOSProfile -Name 'WIN-OS-TEST-BASE')

$OU = 'OU=Servers,DC=test,DC=casa,DC=local'

Set-SCGuestOSProfile -GuestOSProfile $GuestOSProfile -DomainJoinOrganizationalUnit $OU

$guestOSProfile = (Get-SCGuestOSProfile -Name 'WIN-OS-PROD-BASE')

$OU = 'OU=Servers,DC=casa,DC=local'

Set-SCGuestOSProfile -GuestOSProfile $GuestOSProfile -DomainJoinOrganizationalUnit $OU