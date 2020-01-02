## Provision virtual machine

### Step 1, Open VirtualBox

Open VirtualBox, select the running windows-vm virtual machine, and click `Show`.

![VirtualBox](uploads/63b3eb9e52ab569838909e2045776acf/VirtualBox.png)

### Step 2, Open Shared (\\VBoxSrv) (Z:)

Open the Windows Explorer, select `This PC`, and open `Shared (\\VBoxSrv) (Z:)`. Don't worry about the red bar. This will be resolved by the next steps.

![Open_Shared_Drive_Z](uploads/a5c7f70f1cbbb9e2526b80e3db96e39b/Open_Shared_Drive_Z.png)

### Step 3, Run Provision.bat

Double-click `Provision.bat`. Please make sure you run the Windows Batch File, not the PowerShell Script. You do not have to run this as Administrator.

![Double-Click_Provision.bat](uploads/63241830e072980347cf248742f7e0f5/Double-Click_Provision.bat.png)

### Step 4, Run Provision.ps1 as Administrator

Choose `Yes` when prompted. This will run `Provision.ps1` as Administrator.

![Choose_Yes](uploads/37230cf8dcff7601d01bf402492ef4ef/Choose_Yes.png)

## Step 5, There is no Step 5

A Windows PowerShell window will appear and close when `Provision.ps1` has completed. When this window closes, the virtual machine has been provisioned.

![Provision.ps1_Output](uploads/e36c5023c467caa9d4de64088addc078/Provision.ps1_Output.png)

Continue on to [the next steps](https://gitlab.com/tvaughan/windows-vm#run-make-run-compile).