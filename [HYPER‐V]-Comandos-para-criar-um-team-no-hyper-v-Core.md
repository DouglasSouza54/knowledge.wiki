get-netadapter
 
New-NetLbfoTeam -Name "Team1" -TeamMembers "NIC1","NIC2" -TeamingMode LACP 
New-VMSwitch -name vEthernet -NetAdapterName (EnterAdapterNameHere) -AllowManagementOs $true
------"caso de problema de resolução de nome" (New-VMSwitch -Name VLAN_ALL -NetAdapterName "TEAM1" -AllowManagementOS $true -ComputerName "xxx.xxx.xxx.xxx")
Get-VMNetworkAdapter -SwitchName switch-name -ManagementOS | Set-VMNetworkAdapterVlan -Access -VlanId VlanID
Set-VMSwitch -Name <vSwitchName> -EnableSoftwareRsc $false
Disable-NetAdapterRsc -Name
 
 
  ----------------------------------------------------------------
Comando para habilitar processador para subir Hyper v em vm
Dentro do HyperVisor:
set-vmprocessor -Vmname Cli_Fruki_AD01_HV -ExposeVirtualizationExtensions $True
 
 
------------------------------------------------------------
Erro WINMTR
Set-Item WSMan:\localhost\Client\TrustedHosts -Value '*'
 
--------------------------------------------------------
Windows Hyperv Core 2022 
Para funcionar script de get cluster do zabbix é necessário instalar a se guinte feature no Node.
Install-WindowsFeature "RSAT-Clustering-Powershell"
Get-ClusterSharedVolume
 
--------------------------------------------
Adicionar PURE -
#Comando via pure
mpiocpl -> Discovery Multi-Paths -> Marcar duas caixas e selecionar a pure
 
Desmarcar a caixa Elegivel

------------------------------------------------------------
New-NetLbfoTeam -Name "Team1" -TeamMembers "NIC1","NIC2" -TeamingMode LACP 
New-VMSwitch -name (EnterNameHere) -NetAdapterName (EnterAdapterNameHere) -AllowManagementOs $true
Get-VMNetworkAdapter -SwitchName switch-name -ManagementOS | Set-VMNetworkAdapterVlan -Access -VlanId VlanID
Set-VMSwitch -Name <vSwitchName> -EnableSoftwareRsc $false
Disable-NetAdapterRsc -Name