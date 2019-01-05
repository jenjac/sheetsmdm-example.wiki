After a device is enrolled, you can use micromdm to run MDM commands on the device.  Commands are invoked through the API, meaning they can be invoked using any method that can send HTTP requests.

The micromdm repo contains bash scripts that invoke commands using "curl". I will go over using these scripts below.

I have also developed a Google Apps Script that I am calling SheetsMDM.  It presents a GUI menu that can invoke MDM commands.  It can also be used to set up various automations that a Blueprint is not meant to handle, and it can provide some really great integrations!  I will describe the functions of SheetsMDM in the next section.

### Using the Provided Bash Scripts
To use the provided bash scripts, you can clone them from the micromdm repo and run them in a Terminal window.  More details are provided [Here](https://github.com/micromdm/micromdm/tree/master/tools/api)
1. Clone the micromdm repo  
   ``