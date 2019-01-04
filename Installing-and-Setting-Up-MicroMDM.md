This page describes the steps needed to get a test instance of micromdm up and running.

### Test Setup Overview
1. Download and install the micromdm binaries.
2. Download, install and start ngrok.
3. Configure mdmctl, the micromdm command line tool.
4. Start the micromdm server.
5. Get and apply a Push Certificate.
6. Get and apply a DEP Token.

### Test Configuration Overview
1. Add a Bootstrap package.
2. Add Configuration Profiles.
3. Add a Auto Setup Admin Account User.
4. Add a Blueprint.
5. Add a DEP Profile.
6. Add a DEP AutoAssigner.

# Setup

## 1. Download and Install the micromdm Binaries
1. Download the latest zip from the micromdm GitHub repo [Here](https://github.com/micromdm/micromdm/releases)
2. Unzip the file.
3. Move the appropriate binaries to /usr/local/bin  
   `cp ~/Downloads/build/darwin/mdmctl /usr/local/bin`  
   `cp ~/Downloads/build/darwin/micromdm /usr/local/bin`

## 2. Download, Install and Start ngrok
The ngrok tool is used to create a secure tunnel to your test machine, so mdm clients can interact with your test server without having to set up all the DNS and Firewall rules.

1. Download the latest zip from ngrok using Step 1 [Here](https://ngrok.com/download)
2. Unzip the file as described on Step 2 of the ngrok download page.
3. Move the binary to /usr/local/bin  
   `cp ~/Downloads/ngrok /usr/local/bin`  
4. Create and connect an account using Step 3 on the ngrok download page. (without "./" at the beginning of the command)
5. Start ngrok  
   `ngrok http 8080`  
   We use "8080" because we will be starting our test micromdm instance without tls.