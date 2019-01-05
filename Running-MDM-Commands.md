After a device is enrolled, you can use micromdm to run MDM commands on the device.  Commands are invoked through the API, meaning they can be invoked using any method that can send HTTP requests.

The micromdm repo contains bash scripts that invoke commands using "curl". I will go over using these scripts below.

I have also developed a Google Apps Script that I am calling SheetsMDM.  It presents a GUI menu that can invoke MDM commands.  It can also be used to set up various automations that a Blueprint is not meant to handle, and it can provide some really great integrations!  I will describe the functions of SheetsMDM in the next section.

## Using the Provided Bash Scripts

### Setup
To use the provided bash scripts, you can clone them from the micromdm repo and run them in a Terminal window.  More details are provided [Here](https://github.com/micromdm/micromdm/tree/master/tools/api).
1. Install HomeBrew if you don't already have it  
   `/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`
2. Install "jq"  
   `brew install jq`
3. Clone the micromdm repo.  
   `mkdir -p ~/Documents/micromdm/github.com`  
   `git clone https://github.com/micromdm/micromdm.git ~/Documents/micromdm/github.com/micromdm`
4. Navigate to the micromdm repo directory  
   `cd ~/Documents/micromdm/github.com/micromdm`
5. Create an `env` file and define environment variables you will need to talk to the server. This env file will be sourced by the scripts. Save it to `~/Documents/micromdm/github.com/micromdm/env`.

   Contents of `env` file: (Enter the values that you used when starting micromdm)
```bash
# the value of the -api-key flag that MicroMDM was started with.
export API_TOKEN=supersecret
export SERVER_URL=https://mdm.acme.co
```

6. In your shell, set the environment variable `MICROMDM_ENV_PATH` to point to your env file. Do this every time you open a new shell to work with the scripts in this folder.  
   `export MICROMDM_ENV_PATH="$(pwd)/env"`

### Usage
You are now ready to run MDM Commands!
1. Get the UDID of an enrolled device using mdmctl  
   `mdmctl get devices`
2. Copy a UDID and use it in a command  
   `./tools/api/commands/restart_device UDID`

If everything is set up correctly, your device should now restart!

Check out the other scripts in the `./tools/api/commands` directory and test them out.  Micromdm supports more commands than there are scripts, but more scripts are being added all the time.

The scripts all conform to [Apple's MDM Protocol](https://developer.apple.com/business/documentation/MDM-Protocol-Reference.pdf). So a script can be developed for any command that Apple supports.  So feel free to [contribute](https://github.com/micromdm/micromdm/blob/master/CONTRIBUTING.md) to the micromdm repo and add more scripts!

***
To check out a Graphical interface that can be used to run MDM commands with micromdm, and more, please continue to the next section: [[Setting up and Using SheetsMDM]]
***