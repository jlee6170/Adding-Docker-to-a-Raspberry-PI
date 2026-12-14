# Adding-Docker-to-a-Raspberry-PI
A step by step guide to adding Docker to a Raspberry PI using the APT method instead of the Docker install script so you can see what is configured on each line.

# The commands below follow Dockers instructions for installs on Debian based OS. This install will be done using the APT install so you can see what happen at each line VS the Docker install scrip that does the install and configuration from one line. Enter Commands in order and press enter after each line.

Ensuring the latest version of CA' and curl are installed and setting up signing key so APT can verify packages come from Docker.

 1. sudo apt install -y ca-certificates curl
    
 2. sudo install -m 0755 -d /etc/apt/keyrings
    
 3. sudo curl -FsSL https://download.docker.com/linux/debian/gpg -o /etc/apt/keyrings/docker.asc
    
 4. sudo chmod a+r /etc/apt/keyrings/docker.asc

Adding a repository 

 1. echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/debian $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | sudo tee /etc/apt/sources.list.d/docker.list

Install Docker service, plig-ins, dependencies, run docker service after install, enable docker to run on boot (start each time the device is turned on)

 1. sudo apt update

 2. sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

Set user in Docker to enter commands without sudo

  1. sudo usermod -aG docker $USER
     - adds you to the docker group so you can run commands without having to be in sudo mode. lets you operate with root level access
       
  2. Logout then back in to have the changes take effect or run the command <newgrp docker> to start a new shell where the group is active.
     
  3. docker run hello-world
     - Test the docker install. should return a message "Hello from Docker", if "permission denied" is seen then the group changes have not taken effect yet.
   
Checking the Docker Version

  1. docker --version
      - should be 27 or higher, 26 or lower is the Docker.io package from Raspberry PI OS.
  2. docker compose version
      -
Setting Log Rotatation
 - limits container output logs to 10Mb so the Micro SD does not fill-up if you run it full time

 1. sudo nano /etc/docker/daemon.json
     - Creates a json file
 2.   {
   "log-driver": "json-file",
   "log-opts": {
     "max-size": "10m",
     "max-file": "3"
   }
 }
 
 3. Hit Shift + o to save the file then hit enter.
    
 4. Hit Shift + x to exit.
    
 5. sudo systemctl restart docker
   - Restarts the docker service

Updating Docker

 1. sudo apt update && sudo apt full-upgrade
 


