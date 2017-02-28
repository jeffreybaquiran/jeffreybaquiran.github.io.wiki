# Create bootable Windows PE with DISM

## Download Windows ADK for Windows 10
https://developer.microsoft.com/en-us/windows/hardware/windows-assessment-deployment-kit#winADK

## Create USB
` diskpart` <br>
   `list disk`
   `select disk <disk number>`
   `clean`
   `create partition primary`
   `format quick fs=fat32 label="Windows PE"`
   `assign letter="F"`
   `exit`

## Create DISM USB
MakeWinPEMedia /UFD C:\WinPE_amd64 F:
copype amd64 C:\WinPE_amd64

## Create DISM ISO
MakeWinPEMedia /ISO C:\winpe_amd64 c:\winpe_amd64\winpe.iso
