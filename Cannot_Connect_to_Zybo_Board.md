# Cannot Connect to Zybo Board in the Hardware Manager

If you are having trouble connecting the Zybo board in the Hardware Manager, please check the following steps below.

# 1. Duplicate Host Name Error
If you are seeing the following error, simply close the hardware manager and reopen again.
<p align = 'center'>
    <img src='images/local-server-already-open.png' width = 65%>
</p>

# 2. No Error, but target not shown
If you see the following screen below, there are a few things you should check in order. This is typically a problem with the computer, not Vivado. 
<p align = 'center'>
    <img src='images/no-targets-listed.png' width = 65%>
</p>

### Check Zybo Board Setup
Make sure that your Zybo board is on (red LED on) and the cables are connected to the right ports on the board. You need a data cable and power cable.

### Hard Restart Computer
This is typically the most common fix. First, click on open target and clear the recent targets list. Make sure your files are saved, and restart the computer by holding the physical power button on the computer for 10 seconds. *This is not the power button on the monitor itself. The computer box is behind the monitor*.

### Change USB port
Try another USB port on the computer. If the other USB port works, please let the lab staff know that the one you tried was faulty so that they can make sure to cover it up for future students. 