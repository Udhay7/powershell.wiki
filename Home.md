Welcome to the powershell wiki!
##########################

### Load all functions ###

##########################

function

 CreateNewADGroup

 {

        

if ($ADGroupExists -eq 0){

               

$ADMPath = $ServerDomain.replace('.',',DC=')

               

New-ADGroup -Server $ServerDomain -Name "ADM_LocalAdmin_$ServerName" -SamAccountName "ADM_LocalAdmin_$ServerName" -GroupCategory Security -GroupScope Global -DisplayName "ADM_LocalAdmin_$ServerName" -Path "OU=ADM,OU=Groups,OU=Department,DC=$ADMPath" -Description "ADM_LocalAdmin_$ServerName"

        }

}

function

 CheckforExistingADGroup

 {

        

try{

               

Get-ADGroup -Identity "ADM_LocalAdmin_$ServerName" -server $ServerDomain -ea stop | out-null

        }

        

Catch{

               

$ADGroupExists = 0

        }

}

Function

 CheckForLoadedModules

 {

        

Write-Host "Checking The following Required Modules are loaded: ActiveDirectory and SCVMM" -ForegroundColor Cyan

         

CD "C:\Scripts"

         

$SCVMM = Get-Module | Where-Object {$_.Name -eq 'VirtualMachineManager'}

        

if ($SCVMM -eq $null) {

        

Write-Host "Loading Virtual Machine Manager Module" -ForegroundColor Cyan

         

Import-module *VirtualMachineManager | out-null

         

Get-SCVMMServer CBR50VMM01M | out-null }

        

Write-Host "All modules Loaded `n" -ForegroundColor Cyan

 }

##################

### Run Script ###

##################

 CheckForLoadedModules

 #####################################

### Pat - Put your Variables here ###

#####################################

[

string]$Servername = "hayden-test8"

 [

string]$Cluster = "CBR20INFCLSTR.casa.local"

 [

string]$description = "hayden test"

 [

int]$StaticRam = 8192 ### Value in MB

 [

int]$CPUCount = 4 ### CPU count

 [

string]$environment = "d" ### can be lowercase P or T or D - Sets the domain it adds the machine to and the vlan

 [

string]$OScode = "rhel" ### can be lowercase win or rhel - used to set the template disk

################################

### End of User configuarion ###

################################

　

### create or gather other information

$jobID

 = [System.Guid]::NewGuid().ToString()

 $templateName

 = "Temporary Template $jobID"

 $logicalnet

 = (Get-SCLogicalNetwork "VMNetwork")

 $macPool

    = (Get-SCMACAddressPool "Default MAC address pool")

 switch

 ($environment){

     

"d" {$ServerDomain = "dev.casa.local"}

     

"t" {$ServerDomain = "test.casa.local"}

     

"p" {$ServerDomain = "casa.local"}

}

CheckforExistingADGroup

CreateNewADGroup

 ### Create the Hardware Template in SCVMM

if

 ($OScode -like "win"){

     

$OperatingSystem = (Get-SCOperatingSystem | where {$_.name -eq "Windows Server 2016 Standard"})

     

### Creates Temporary Hardware Profile

      

$HardwareProfile = New-SCHardwareProfile -VMMServer CBR50VMM01M -Name "TempHWProfile$jobID" -CPUCount $CPUCount -MemoryMB $StaticRam -DynamicMemoryEnabled $false -HighlyAvailable $true  -Generation 2 -JobGroup $jobID -SecureBootEnabled $false

 }

if

 ($OScode -like "rhel"){

     

### Get OS settings from SCVMM

      

$OperatingSystem = (Get-SCOperatingSystem | where {$_.name -eq "Red Hat Enterprise Linux 7 (64 bit)"})

     

### Creates Temporary Hardware Profile

      

$HardwareProfile = New-SCHardwareProfile -VMMServer CBR50VMM01M -Name "TempHWProfile$jobID" -CPUCount $CPUCount -MemoryMB $StaticRam -DynamicMemoryEnabled $false -HighlyAvailable $true  -Generation 2 -JobGroup $jobID -SecureBootEnabled $false

 }

### Add SCSI adapters to Hardware Profile ###

New-SCVirtualScsiAdapter

 -HardwareProfile $HardwareProfile | Out-Null

 New-SCVirtualScsiAdapter

 -HardwareProfile $HardwareProfile | Out-Null

    

### Add DVD Drive ###

New-SCVirtualDVDDrive

 -HardwareProfile $HardwareProfile -Bus 1 -LUN 1 | Out-Null

  ### Creates a virtual NIC and assigns static mac address

switch

 ($environment){

     

"d" {$NIC = New-SCVirtualNetworkAdapter -HardwareProfile $HardwareProfile -LogicalNetwork $logicalnet -Synthetic -MACAddressType Static -VLANEnabled $true -VLANID 141 -IPv4AddressType Static}

     

"t" {$NIC = New-SCVirtualNetworkAdapter -HardwareProfile $HardwareProfile -LogicalNetwork $logicalnet -Synthetic -MACAddressType Static -VLANEnabled $true -VLANID 142 -IPv4AddressType Static}

     

"p" {$NIC = New-SCVirtualNetworkAdapter -HardwareProfile $HardwareProfile -LogicalNetwork $logicalnet -Synthetic -MACAddressType Static -VLANEnabled $true -VLANID 143 -IPv4AddressType Static}

} 

$MACPool

 = Get-SCMACAddressPool -Name "Default MAC address pool"

 Grant-SCMACAddress

 -MACAddressPool $MACPool -VirtualNetworkAdapter $NIC | Out-Null

  ### Get the right Static IP Pool ###

switch

 ($environment){

     

"d" {$pool=Get-SCStaticIPAddressPool|? {$_.VLanID -eq '141'}}

     

"t" {$pool=Get-SCStaticIPAddressPool|? {$_.VLanID -eq '142'}}

     

"p" {$pool=Get-SCStaticIPAddressPool|? {$_.VLanID -eq '143'}}

}

###Create Template for Deployment here with OS Profiles###

if

 ($OScode -like "rhel"){

     

$guestOSProfile = (Get-SCGuestOSProfile -Name RHEL-OS-Profile)

     

$VHD = Get-SCVirtualHardDisk -Name "linux-template_disk_1.vhdx"

      

$template = (New-SCVMTemplate -JobGroup $jobID -Name $templateName -HardwareProfile $HardwareProfile -GuestOSProfile $guestOSProfile -OperatingSystem $OperatingSystem -VirtualHardDisk $VHD)

}

if

 ($OScode -like "win"){

     

switch ($environment){

         

"d" {$guestOSProfile = (Get-SCGuestOSProfile -Name WIN-OS-DEV-BASE)}

         

"t" {$guestOSProfile = (Get-SCGuestOSProfile -Name WIN-OS-TEST-BASE)}

         

"p" {$guestOSProfile = (Get-SCGuestOSProfile -Name WIN-OS-PROD-BASE)}

    }

     

$VHD = Get-SCVirtualHardDisk -Name "WS2016_OS.vhdx"

      

$template = (New-SCVMTemplate -JobGroup $jobID -Name $templateName -HardwareProfile $HardwareProfile -GuestOSProfile $guestOSProfile -OperatingSystem $OperatingSystem -VirtualHardDisk $VHD)

}

### determine placement parameters

$SCVMMCluster

 = Get-SCVMHostcluster $Cluster

$HostWithHighestRating

 = Get-SCVMHostRating -VMHost $($SCVMMCluster.Nodes) -HardwareProfile $HardwareProfile -DiskSpaceGB 200 -VMName $ServerName | sort Rating -Desc | select -First 1

 $PreferedVMHost

 = Get-SCVMHost $HostWithHighestRating.VMHost

 $PathToVM

 = $HostWithHighestRating.PreferredStorage.Name

 

### Create VM from Template - NEW PROCESS

$virtualMachineConfiguration

 = New-SCVMConfiguration -VMTemplate $template -Name $Servername

 Set-SCVMConfiguration

 -VMConfiguration $virtualMachineConfiguration -VMHost $PreferedVMHost | Out-Null

Update-SCVMConfiguration

 -VMConfiguration $virtualMachineConfiguration | Out-Null

Set-SCVMConfiguration

 -VMConfiguration $virtualMachineConfiguration -VMLocation $PathToVM -PinVMLocation $true -ComputerName $Servername | Out-Null

 $AllNICConfigurations

 = Get-SCVirtualNetworkAdapterConfiguration -VMConfiguration $virtualMachineConfiguration

 Set-SCVirtualNetworkAdapterConfiguration

 -VirtualNetworkAdapterConfiguration $AllNICConfigurations -IPv4AddressPool $Pool -PinIPv4AddressPool $true -PinIPv6AddressPool $false -PinMACAddressPool $false | Out-Null

Update-SCVMConfiguration

 -VMConfiguration $virtualMachineConfiguration | Out-Null

New-SCVirtualMachine

 -Name $Servername -VMConfiguration $virtualMachineConfiguration -Description $description -JobGroup $jobID -StartVM | Out-Null

 　

if

 ($OScode -like "win"){

     

### Add D Drive disk

      

$VHD = Get-SCVirtualHardDisk -Name "WS2016_Data.vhdx"

      

New-SCVirtualDiskDrive -VM $vm -Bus 1 -LUN 0 -VirtualHardDisk $VHD

}

if

 ($OScode -like "rhel"){

     

$vmid = (Get-SCVirtualMachine -Name $Servername).vmid

     

if ($PreferedVMHost -like "CBR20*"){

         

if ($servername -notlike "*D"){

             

Get-ClusterGroup -Cluster CBR20INFCLSTR.casa.local -VMId $vmID | Set-ClusterOwnerNode -Owners CBR20INF01P

             (

Get-ClusterGroup -Cluster CBR20INFCLSTR.casa.local -VMId $vmID).AutoFailbackType=1

              

Set-SCVirtualMachine -VM $servername -ClusterPreferredOwner CBR20INF01P.casa.local | Out-Null

         }

else{

             

Get-ClusterGroup -Cluster CBR20INFCLSTR.casa.local -VMId $vmID | Set-ClusterOwnerNode -Owners CBR20INF02P

             (

Get-ClusterGroup -Cluster CBR20INFCLSTR.casa.local -VMId $vmID).AutoFailbackType=1

              

Set-SCVirtualMachine -VM $servername -ClusterPreferredOwner CBR20INF02P.casa.local | Out-Null

         }

    }

     

if ($PreferedVMHost -like "CBR10*"){

         

Get-ClusterGroup -Cluster CBR10INFCLSTR.casa.local -VMId $vmID | Set-ClusterOwnerNode -Owners CBR10INF01P

         (

Get-ClusterGroup -Cluster CBR10INFCLSTR.casa.local -VMId $vmID).AutoFailbackType=1

          

Set-SCVirtualMachine -VM $vmname -ClusterPreferredOwner CBR10INF01P.casa.local | Out-Null

     }

     

### Run Dynamic Optimisation to move the Virtual Machines around ###

      

### Woden ###

      

$hostCluster = Get-SCVMHostCluster -ID "7f62f043-fe46-4ef9-acb2-5904840c045e"

      

Start-SCDynamicOptimization -VMHostCluster $hostCluster | Out-Null

      

### Dickson ###

      

$hostCluster = Get-SCVMHostCluster -ID "a9a978cb-385c-4659-92d6-66377bbebf31"

      

Start-SCDynamicOptimization -VMHostCluster $hostCluster | Out-Null

 }

### Set BACKUP TAG ###

if

 ($PreferedVMHost -like "CBR20*"){

     

switch ($environment){

         

"d" {Set-SCVirtualMachine -vm $servername -Tag "DKNDEVNAA" | out-null}

         

"t" {Set-SCVirtualMachine -vm $servername -Tag "DKNTSTNAA" | out-null}

         

"p" {Set-SCVirtualMachine -vm $servername -Tag "DKNPRDNAA" | out-null}

    }

}

if

 ($PreferedVMHost -like "CBR10*"){

     

switch ($environment){

         

"d" {Set-SCVirtualMachine -vm $servername -Tag "WDNDEVNAA" | out-null}

         

"t" {Set-SCVirtualMachine -vm $servername -Tag "WDNTSTNAA" | out-null}

         

"p" {Set-SCVirtualMachine -vm $servername -Tag "WDNPRDNAA" | out-null}

    }

}

　

### Deletes Temporary HWProfile just to clean up SCVMM ###

$HardwareProfile

 = Get-SCHardwareProfile -all | Where{$_.Name -eq "TempHWProfile$jobID"}

 $HardwareProfile

 | Remove-SCHardwareProfile | out-null

  $returnip

 = Get-SCIPAddress | Where {$_.description -eq $servername}

 $returnip

 = $returnip.Address

 

### Pat - $returnip will have your ip address to return to Cloudforms / Tower for stage 2 :) 

  
