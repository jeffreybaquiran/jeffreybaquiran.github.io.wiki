# Create bootable Windows PE with DISM

## Download Windows ADK for Windows 10
https://developer.microsoft.com/en-us/windows/hardware/windows-assessment-deployment-kit#winADK

## Create USB
` diskpart` <br>
   `list disk` <- Get disk number <br><br><br>
   `select disk <disk number>` <br>
   `clean` <br>
   `create partition primary` <br>
   `format quick fs=fat32 label="Windows PE"` <br>
   `assign letter="F"` <br>
   `exit` <br>

## Create DISM USB
MakeWinPEMedia /UFD C:\WinPE_amd64 F:
copype amd64 C:\WinPE_amd64

## Create DISM ISO
MakeWinPEMedia /ISO C:\winpe_amd64 c:\winpe_amd64\winpe.iso
