You can assign a device to your new micromdm server the same way that you assign to any other MDM in the DEP (Apple School Manager) portal.

Testing will be much easier if you use a VM.  The micromdm contributors have included a very nice tutorial on setting up a test device VM [HERE](https://micromdm.io/blog/troubleshoot-dep/).

The most important thing to note when setting up a test VM for DEP is that the serial for the VM must be set to match a serial from a DEP eligible device.

Once you assign a device, you can start it up, and watch the enrollment take place.

### You can view progress of the MDM enrollment in several ways:
1. All micromdm activity will be displayed in the Terminal window in which you ran the "micromdm serve" command.
2. You can view API call information in the Terminal window in which you started "ngrok".
3. You can view detailed API call information in the "ngrok Web Interface" on the client on which ngrok and micromdm are running.
4. After you set up [[SheetsMDM|Setting Up and Using SheetsMDM]] you can view detailed device response data on the "Device Responses" sheet.

***
To discover more of what you can do with micromdm after a device is enrolled, continue to [[Running MDM Commands]].
***