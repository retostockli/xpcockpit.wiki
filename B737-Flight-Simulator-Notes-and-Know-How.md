# Github

Code located on Github at [https://github.com/retostockli/xpcockpit](https://github.com/retostockli/xpcockpit)

### Branches:
1. master: safe version for distribution
1. B737: running and testing version in Cockpit 
1. WXR: a test branch for user X trying to work on the WXR display

### Commands
* Get Code: 
`git clone git@github.com:retostockli/xpcockpit.git`
* Pull new code: 
`git pull origin BRANCHNAME`
* Switch branch: 
`git checkout BRANCHNAME`
* Check which branch you are: 
`git branch`
* Commit changes: 
`git commit –a –m “COMMIT COMMENT”`
* Push changes: 
`git push origin BRANCHNAME`
* Merge changes of branch B737 to branch master

`git checkout master`

`git pull origin master`

`git merge B737`

`git push origin master`

In order to push changes to the git repo on github you have to be a collaborator of the project and deposit your ssh public key in github as well.

# Displays

## How are the Screens set up

All screens are running at 1920x1080
The two Electronic Flight Bag (EFB) screens are mirrored

### GTX 4080

In NVIDIA-SETTINGS Displays need to be ordered from left to right like this:
* 3 JNI (EFBs) on HDMI-0 (DPY-0)
* 2 Optoma left on DP-3 (DPY-5)
* 4 Optoma center on DP-5 (DPY-7)
* 1 Optoma right on DP-1 (DPY-2)

### RTX 6000

In NVIDIA-SETTINGS Displays need to be ordered from left to right like this:
* 3 JNI (EFBs) on DP-0 (DPY-0)
* 2 Optoma left on DP-5 (DPY-5)
* 4 Optoma center on DP-3 (DPY-7)
* 1 Optoma right on DP-1 (DPY-2)

# Sound

* Sound Output via USB System Sound card
* MIC/Headset/Speaker via Creative Soundcard

# Operation

### Keyboard Shortcuts

F6: Minimize all windows, so e.g. Firefox, XPilot or a Terminal can be used
P: Pause X-Plane (only works when in a X-Plane window)
Ctrl-Alt-F1: Switch to Text only Linux
Ctrl-Alt-F7: Switch to X11 again

### X-Plane

To utilize the EFB or point and click on instruments, activate "Full Screen Simulator" on Monitor 0 (Settings --> Graphics). Disable this again for better FPS when not using the mouse on instruments.
