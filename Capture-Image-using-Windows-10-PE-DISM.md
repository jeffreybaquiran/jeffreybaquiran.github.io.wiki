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

## Capture Image
1. Boot to Windows PE
2. Set the power scheme to High performance
`powercfg /s 8c5e7fda-e8bf-4a96-9a85-a6e23a8c635c`
3. Dism /Capture-Image /ImageFile:"D:\jef.wim" /CaptureDir:C:\ /Name:jef

## Apply Image
1. Format the HDD <br>
2. Download the diskpart script<br> [BIOS](https://raw.githubusercontent.com/jeffreybaquiran/jeffreybaquiran.github.io/master/Windows10/CreatePartitions-BIOS.txt)
[UEFI](https://raw.githubusercontent.com/jeffreybaquiran/jeffreybaquiran.github.io/master/Windows10/CreatePartitions-UEFI.txt)
<br>
diskPart /s F:\CreatePartitions-BIOS.txt <br>
diskpart /s D:\CreatePartitions-UEFI.txt <br>

2. Set the power scheme to High performance <br>
`powercfg /s 8c5e7fda-e8bf-4a96-9a85-a6e23a8c635c` <br>
3. Apply the image <br>

dism /Apply-Image /ImageFile:D:\jef.wim /Index:1 /ApplyDir:W:\ <br>

Configure the system partition by using the BCDBoot tool. <br>
`W:\Windows\System32\bcdboot W:\Windows /s S:` <br>

Copy the Windows Recovery Environment (RE) tools into the recovery tools partition. <br>
`md R:\Recovery\WindowsRE`<br>
`copy C:\Windows\System32\Recovery\winre.wim R:\Recovery\WindowsRE\winre.wim`

Register the location of the WindowsRE tools by using REAgentC
`W:\Windows\System32\reagentc /setreimage /path R:\Recovery\WindowsRE /target W:\Windows`

For BIOS computers only
`bcdboot C:\Windows`
