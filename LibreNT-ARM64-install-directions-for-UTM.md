These directions are for installing LibreNT ARM64 in UTM.

## Notes
- LibreNT ARM64 version used on 10-25-2026.
- UTM 4.6.4 used for virtualization software.
- Apple M1 CPU used on host computer.
- Mac OS 12.3 used on host computer.

## Download UTM
1) Go to https://getutm.app/.
2) Click on the download button.
3) Open the downloaded dmg file by double-clicking on it.
4) In the window that opens you should see the UTM application. Simply drag it into the Applications folder to install it.

## Download LibreNT for ARM64
1) Go to https://libernt.com/download/.
2) Go to the ARM64 section and download the installer ISO by clicking on the "Installer ISO" box.

<img width="700" height="396" alt="download area" src="https://github.com/user-attachments/assets/8c9772d7-85f0-4422-83e7-69e4a95f58f3" />

3) Double-click on the zip file that downloads to expand the iso file.

## Setup UTM VM
1) Open UTM.
2) In the Window that appears click on the "Create a New Virtual Machine" button.

<img width="734" height="543" alt="image" src="https://github.com/user-attachments/assets/f63ad2ab-b6b0-4d20-87b2-90092cd7bfbc" />
















3) In the next window that appears you have the option to emulate or virtualize.
<img width="288" height="328" alt="image" src="https://github.com/user-attachments/assets/1272c644-242b-4afb-abe4-6a8ce6c49714" />
























If you are using Apple Silicon (M1, M2, M3, M4, M5, M6, …), then you would want to select the "Virtualize" button.
If you are using a x86_64 Mac then you would have to select the "Emulate" button.

4) The next window will be able to select an operating system. I suggest you push the "Other" button.

5) In the next window to show up you want to have this setup:<br>
Boot Device: CD/DVD Image<br>
Boot ISO Image: bootcd.iso

6) Push the "Continue" button.

7) In the window called Hardware set these values:<br>
Memory: 4096 MiB<br>
CPU Cores: 4

Note: These values will depend on your usage. 

8) Push the "Continue" button.

9) In the Storage window enter the size for the virtual hard drive.
Note: The virtual hard drive image file will not take up the specified size on your host computer. This is the maximum it will take up. The initial virtual hard drive is less than 1 MB size and grows as files are added to the it.

10) Push the "Continue" button.

11) The "Shared Directory" window is where you can make the host computer's files available to the guest. This is not required but may be useful accessing your files.

12) Push the "Continue" button.

13) The "Summary" window will display all the parameters of your VM. Push the "Save" button.

14) You should now see the main window with listed VMs on the left. Right click on the one you just made and select "Edit".

15) In the new window that appears select the "VirtIO Drive".

<img width="700" height="403" alt="image" src="https://github.com/user-attachments/assets/bf1bb52c-5d7b-490f-943a-cc2bf1191581" />













16) Change "Interface" from "VirtIO" to "NVMe".

17) Push the "Save" button. This will close the window.

18) In the main window start your LibreNT VM by pushing the round circle button with the triangle in it.

19) You should be seeing a new window show up with LibreNT booting next. 
<img width="700" height="576" alt="image" src="https://github.com/user-attachments/assets/362cc59e-b87d-4378-bf97-94901fb84e57" />


20) In the LibreNT Setup window push the "Next".

21) In the "Where do you want to install LibreNT?" window you should see an option called "Drive 0 Unallocated Space". 
Note: If you don't see this option my may have forgotten to do step 16. Simply go back to steps 14 to 17 to fix this issue.

22) Push the "Next" button.

23) Push the "OK" button on the dialog that displays.

24) In the "Name your computer and create your account" window enter your information and push the "Next" button.

25) In the "Ready to Install" window check the checkbox and then push the "Install" button. 
Note: This step will install all the files needed to boot LibreNT from the virtual hard drive.

26) To prevent the installer ISO file booting up in the VM again click on the "Drive Image Options" button at the top of the window.
<img width="700" height="576" alt="image" src="https://github.com/user-attachments/assets/a6cd480b-963e-433d-be26-325658508cb8" />

27) Select "CD/DVD (ISO) Image (USB): bootcd.iso" → Eject.

28) Click on the "Restart" button in the installer window.

29) Once LibreNT is done restarting a new window will appear asking you to select which components to install. Push the "Next" button.

30) The next window will show components being installed. Once that is done you be asked to install device drivers for new hardware. Push the "Next" button. 
Note: LibreNT at the top of this writing does not support all devices this virtualization software provides. It is normal to see installations fail.

LibreNT should be ready to use now.

## Limitations
- LibreNT does not seem to support video resolution switching or 3D acceleration at this time.

## Links
- [Clang 23](https://github.com/mstorsjo/llvm-mingw/releases/download/20261020/llvm-mingw-20261020-ucrt-aarch64.zip) 
