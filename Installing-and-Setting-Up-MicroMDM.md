This page describes the steps needed to get a test instance of micromdm up and running.

### Setup Overview
1. Download and install the micromdm binaries.
2. Download, install and start ngrok.
3. Configure mdmctl, the micromdm command line tool.
4. Start the micromdm server.
5. Get and apply a Push Certificate.
6. Get and apply a DEP Token.

### Configuration Overview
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
5. Start ngrok in its own Terminal Window  
   `ngrok http 8080`  
   We use "8080" for our test setup because we will be starting our test micromdm instance without tls.
6. Open the ngrok Web Interface on the client running ngrok at this url:  
   [http://127.0.0.1:4040](http://127.0.0.1:4040)

## 3. Configure mdmctl
The mdmctl tool acts as a command line interface to micromdm.  We will use it to set up and configure your micromdm instance.  For help using the mdmctl tool mdmctl with the "-h" option.

1. Configure mdmctl to connect to your micromdm instance through the ngrok tunnel.  
   `mdmctl config set -api-token SUPER_SECRET_TOKEN -name UNIQUE_NAME -server-url NGROK_URL`  
   `SUPER_SECRET_TOKEN` is a strong password that will be used to send all interface calls to your micromdm server instance.  
   `UNIQUE_NAME` is any name to identify your server in the mdmctl config.  
   `NGROK_URL` is the url presented when starting ngrok.
2. Set the newly configured server item as active in mdmctl.  
   `mdmctl config switch -name UNIQUE_NAME`  
   Use the `UNIQUE_NAME` value that you entered in the previous command.

## 4. Start the micromdm Server
1. Create a folder to serve as a file repo location  
   `mkdir -p /Users/USERNAME/Documents/micromdm/filerepo`

   `USERNAME` is your local account username  
   The repo can go anywhere else as well (ex. /opt/micromdm/filerepo)
2. Start micromdm in its own Terminal Window  
   `sudo micromdm serve -server-url=NGROK_URL -api-key SUPER_SECRET_TOKEN -filerepo /Users/USERNAME/Documents/micromdm/filerepo -tls=false`

   `SUPER_SECRET_TOKEN` is the same value that you used when configuring mdmctl.  
   `NGROK_URL` is the same url that you used when configuring mdmctl.